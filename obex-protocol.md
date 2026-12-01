# OBEX 协议详解(包结构 · Header 编码 · BlueZ 实现对照)

> 场景:OBEX(Object Exchange Protocol)是 IrDA 定义的对象交换协议,蓝牙的
> OPP / FTP / PBAP / MAP 全部基于它。本机 = BlueZ 主机(obexd),远端 = 手机等对端。
>
> 路径约定:
> - `gobex/...` = bluez 仓库的 OBEX 帧编解码库(`../bluez/gobex/`,obexd 底层就是它)
> - `obexd/...` = `../bluez/obexd/`(OBEX 服务守护进程)
>
> 传输层:OBEX 与传输无关——原生跑在 IrDA TinyTP 上,蓝牙里跑在 RFCOMM(OPP/FTP)
> 或 L2CAP(GOEP 2.x,PBAP 1.2 / MAP 1.1 起),BlueZ 调试时还可以跑 TCP(obexd `--tcp`)。

## 目录

- [0. 关键结论(先读)](#0-关键结论先读)
- [1. 基础模型:一问一答,无流水线](#1-基础模型一问一答无流水线)
- [2. Request 包(Opcode / Final bit / TotalLen)](#2-request-包opcode--final-bit--totallen)
- [3. Response 包(rspcode)](#3-response-包rspcode)
- [4. Payload 的格式:OBEX Header 序列(重点)](#4-payload-的格式obex-header-序列重点)
- [5. 完整报文实例(逐字节拆解)](#5-完整报文实例逐字节拆解)
- [6. 与 BlueZ 实现的对照](#6-与-bluez-实现的对照)
- [7. 抓包与调试](#7-抓包与调试)
- [8. obexd 架构:多 profile 并行支持的机制](#8-obexd-架构多-profile-并行支持的机制)
- [9. CONNECT 流程与 Application Parameters 解析](#9-connect-流程与-application-parameters-解析)
- [10. obexd 客户端架构(obexd/client)](#10-obexd-客户端架构obexdclient)
- [11. PBAP 1.2:PbapSupportedFeatures 专题](#11-pbap-12pbapsupportedfeatures-专题)

## 0. 关键结论(先读)

1. **OBEX 是严格一问一答协议**:Client 发 Request,Server 必须回 Response;
   一个 Request 未收到 Response 之前不能发下一个 Request(无流水线)。
2. **Request 和 Response 的包头统一 3 字节**:`1B Opcode/rspcode + 2B TotalLen(大端)`,
   TotalLen = 整个包的总长度(**含这 3 字节自己**)。
3. **Payload 是 0~N 个 Header 的串联**,Header 之间**没有分隔符**,靠每个 Header 自带
   的长度字段跳到下一个;解析器遇到不认识的 Header ID 直接跳过,不中断传输。
4. **Header 的编码由 HI 高 2 bit 决定,共 4 种**(见第 4 节);其中字符串/字节串的
   2 字节长度 = **整个 Header 的总字节数(值 + 3)**,gobex-header.c:127 可证。
5. **Body(0x48)/ EndOfBody(0x49)也是带 2 字节长度的普通字节串**,不是无长度的特殊格式;
   "必须放在 Payload 最后"是使用规则,不是格式特例。
6. CONNECT Response 若下发 **Connection ID(0xCB)**,之后 Client 的**每个 Request 都必须带**同一 CID。
7. **SETPATH 的 payload 不是纯 Header**:前面有 2 个固定字节(Flags + Constants)。
8. **ABORT(0xFF)是 3 字节空包**,无 payload,也不期待 Response。
9. BlueZ 里 **bluetoothd 不解析 OBEX**:obexd 通过 org.bluez.Profile1 注册
   OPP/FTP/PBAP/MAP 服务,bluetoothd 只把 RFCOMM/L2CAP fd 转给 obexd,真正的
   编解码全在 obexd(底层 gobex 库)。

## 1. 基础模型:一问一答,无流水线

- **Client / Server**:Client 发 Request,Server 必须回 Response;**一一对应,不能流水线**。
  这是 OBEX 最简单的流量控制:发送方每发一个包就要停下来等对方的回应。
- **方向语义**:
  - PUT = Client 向 Server **上传**对象(手机 → 车载,推名片/照片)
  - GET = Client 从 Server **下载**对象(PBAP 拉电话本)
- **一问一答的直接推论(重要)**:
  - **PUT 分片**:Client 每发一片 0x02,都要等 Server 回 0x90 Continue 才能发下一片;
  - **GET 分片**:Server 不能主动"流式推",Client 每收到一片 0x90+Body 后,
    必须**再发一个新的 GET 请求**去要下一片——GET 是 Client 驱动的。
  - 两种流都是"一轮一问一答",只是问/答的方向不同。

## 2. Request 包(Opcode / Final bit / TotalLen)

```
[1B Opcode(cpcode)] + [2B TotalLen BE] + [Payload]
                          ↑ 大端,整个包总长度(含 3 字节头),上限 65535,
                            实际用 CONNECT 的 MaxPktLen 协商一个更小的值
```

### 2.1 Final bit

Opcode 的**最高位是 Final bit**(gobex.c:30 `#define FINAL_BIT 0x80`):

- `1` = 这是本操作的**最后一个 OBEX 包**
- `0` = 后面还有分片包(大文件 PUT/GET 才用到)

gobex 内部存的是**低 7 位基准码**,上线时再 `| 0x80`(gobex-packet.h:20-27),
所以看源码时 `G_OBEX_OP_PUT = 0x02` 而抓包看到的是 0x82,这是同一回事。

### 2.2 常用 Opcode

| Opcode | 名称 | 说明 |
| --- | --- | --- |
| `0x80` | CONNECT | 建立 OBEX 会话,**最高位 Final=1**,CONNECT 永远单包 |
| `0x81` | DISCONNECT | 关闭 OBEX 会话,Final=1 |
| `0x02` | PUT(非 Final) | 上传对象,不是最后一片 |
| `0x82` | PUT(Final) | 上传对象最后一片 |
| `0x03` | GET(非 Final) | 下载对象,不是最后一片 |
| `0x83` | GET(Final) | 下载对象最后一片 |
| `0x85` | SETPATH | 切换服务端目录 |
| `0x86` | ACTION | OBEX 1.5 新增(对已传输对象的动作) |
| `0x87` | SESSION | OBEX 1.5 新增(多会话) |
| `0xFF` | ABORT | 中断当前传输,**3 字节空包,无 payload,不期待 Response** |

### 2.3 各 Opcode 的 Payload 形态

| Opcode | Payload 结构 |
| --- | --- |
| CONNECT | **1B Version + 1B Flags + 2B MaxPktLen BE**(固定 4 字节协商头)+ 可选 Headers(Target 等) |
| SETPATH | **1B Flags + 1B Constants**(固定 2 字节)+ 可选 Headers(Name) |
| PUT / GET / DISCONNECT | 0~N 个 Header 直接串联 |
| ABORT | 空 |

- CONNECT 的 4 字节固定头在 gobex.c:114 `struct connect_data { version; flags; mtu; }`
  - Version:OBEX 版本,`0x10` = v1.0
  - Flags:保留,填 0x00
  - MaxPktLen:**本方支持的最大 OBEX 包长**(含 3 字节包头)
- SETPATH 的 2 字节固定头在 gobex.c:120 `struct setpath_data { flags; constants; }`
  - Flags:bit0 = 先退一级(相当于 `../`),bit1 = 目录不存在时**不要**创建
  - Constants:保留,填 0
  - 不带 Name Header = 回到根目录
- ABORT:gobex.c:813 `g_obex_packet_new(G_OBEX_OP_ABORT, TRUE, G_OBEX_HDR_INVALID)`
  —— 无 Header、Final=TRUE,线上就是 `FF 00 03`。

> **重点:Opcode 不属于 Header!**
> Header 是 `HI + 长度 + value` 那种结构;Opcode 是整个 OBEX 请求包的**类型标记**,
> 放在包头的固定位置。

## 3. Response 包(rspcode)

Response 包第 1 字节**不是 Opcode,是 Response Code**(Wireshark 显示为 rspcode):

```
[1B rspcode] + [2B TotalLen BE] + [Payload]
```

- rspcode 同样有 Final bit(gobex-packet.h 里存的是低 7 位基准码,线上 `| 0x80`);
  正常流程里 Server 都用 Final=1 的形态(0x90 / 0xA0)。
- **Response Payload 规则**:
  - CONNECT Response:**1B Version + 1B Flags + 2B MaxPktLen**(同请求的 4 字节协商头)+
    Headers(Who、Connection ID 等);
  - 其余 Response:0~N 个 Header 直接串联。

### 3.1 常用 Response Code

| rspcode | 名称 | 说明 |
| --- | --- | --- |
| `0x90` | Continue | 成功收到,还有后续(0x10 为非 Final 形态,极少用) |
| `0xA0` | Success | 操作完成 |
| `0xA1` | Created | 对象已创建(FTP 建文件场景) |
| `0xC0` | Bad Request | 请求格式/语义错误 |
| `0xC1` | Unauthorized | 未认证 |
| `0xC3` | Forbidden | 拒绝访问 |
| `0xC4` | Not Found | 对象不存在 |
| `0xC6` | Not Acceptable | 不接受(Type 不匹配等) |
| `0xD0` | Internal Server Error | 服务端内部错误 |
| `0xD1` | Not Implemented | 未实现 |
| `0xD3` | Service Unavailable | 服务不可用 |
| `0xE0` | Database Full | 空间不足 |
| `0xE1` | Database Locked | 被锁定 |

完整列表在 gobex-packet.h:30-67(整套 HTTP 风格状态码)。

### 3.2 PUT / GET 的典型一问一答

```
PUT(Client 推,Server 逐片确认):
  Client ── 0x02 + Body ──────▶ Server
  Client ◀────── 0x90 ────────── Server
  ...  (重复,直到最后一片)
  Client ── 0x82 + EndOfBody ─▶ Server
  Client ◀────── 0xA0 ────────── Server

GET(Client 拉,每片一次新请求):
  Client ── 0x83 ──────────────▶ Server
  Client ◀── 0x90 + Body ─────── Server
  Client ── 0x83 ──────────────▶ Server   ← 再要下一片
  ...  (重复)
  Client ◀── 0xA0 + EndOfBody ── Server   ← 最后一片
```

> 区分记忆:
> ✅ Client Request:**Opcode(cpcode)**,动作:CONNECT / PUT / GET
> ✅ Server Response:**Response Code(rspcode)**,结果:Continue / Success / Error
> ✅ 0x90 在 PUT 里是"收到,继续发",在 GET 里是"数据在此,自己再要"。

## 4. Payload 的格式:OBEX Header 序列(重点)

**Payload 就是 0 个或多个 Header 的串联**。每个 Header 独立编码,Header 之间无分隔符,
靠每个 Header 自带的长度字段跳转到下一个 Header。

### 4.1 通用结构

```
[1B HI(Header ID)] + [按 HI 高 2bit 决定的编码携带值]
```

**HI 最高 2 bit 决定 value 的编码类型**,低 6 bit 是 header 编号。
gobex-header.c:21-24 的定义:

| HI bit7-6 | 名称 | 线上格式 | Header 总长 | gobex 常量 |
| --- | --- | --- | --- | --- |
| `00` | Unicode 字符串 | HI + 2B Len + UTF-16BE 值(**含 2B null 结尾**) | 3 + 值 | `G_OBEX_HDR_ENC_UNICODE` |
| `01` | 字节串 | HI + 2B Len + 原始字节 | 3 + 值 | `G_OBEX_HDR_ENC_BYTES` |
| `10` | 1 字节量 | HI + 1B 值 | 2 | `G_OBEX_HDR_ENC_UINT8` |
| `11` | 4 字节量 | HI + 4B 大端值 | 5 | `G_OBEX_HDR_ENC_UINT32` |

**2B Len 的语义 = 整个 Header 的总字节数(值 + 3)**:
- 编码侧:gobex-header.c:126-127 `u16 = g_htons(utf16_len + 3)` / :133 `g_htons(header->hlen)`
- 解码侧:gobex-header.c:243 校验 `hdr_len < 3` 为错(BYTES 最小 3 = HI + 2B Len + 空值);
  UNICODE 最小 5(空串 = 2B null 结尾),:200 行
- Unicode 值含 2B null 结尾,所以解码时字符串内容 = `hdr_len - 5`(gobex-header.c:210)

整条链路上**全部网络字节序(大端)**。

### 4.2 标准 Header 一览

> 规则前置:
> 1. 所有 Header 都是**可选**的;解析器遇到不认识的 HI 直接跳过,不中断传输
> 2. HI 高 2bit 只是编码方式,不代表数值大小,别把 0xCB 当成 0x4B
> 3. `0x30~0x3F` 规范保留给用户/厂商自定义 Header

| HI | 名称 | 编码 | 含义 | 常见出现位置 |
| --- | --- | --- | --- | --- |
| `0x01` | Name | 00 Unicode | 对象文件名/路径名 | PUT 首包;GET;SETPATH |
| `0x05` | Description | 00 Unicode | 对象文本描述 | PUT/GET |
| `0x15` | DestName | 00 Unicode | 目标名(移动/拷贝用) | OBEX 1.5 |
| `0x42` | Type | 01 字节串 | MIME 类型 ASCII,如 `text/x-vcard`、`image/jpeg` | PUT 首包;GET 请求 |
| `0x44` | Time | 01 字节串 | ISO 8601 时间字符串(本地时区) | PUT/GET 元信息 |
| `0x46` | Target | 01 字节串 | Client 声明要连的**服务 UUID**(OPP/PBAP/FTP) | **CONNECT Request 专用** |
| `0x47` | HTTP | 01 字节串 | HTTP 头文本 | OBEX over HTTP |
| `0x48` | Body | 01 字节串 | 对象数据分片(**非最后一片**) | PUT Request;GET Response;放最后 |
| `0x49` | End of Body | 01 字节串 | 对象**最后一片**数据 | PUT Request;GET Response;放最后 |
| `0x4A` | Who | 01 字节串 | Server 声明自身服务 UUID(校验 Target) | **CONNECT Response 专用** |
| `0x4C` | App Parameters | 01 字节串 | 上层 Profile 自定义 TLV(PBAP/MAP 大量使用) | PUT/GET Request/Response;CONNECT |
| `0x4D` | Auth Challenge | 01 字节串 | 认证挑战(Digest) | CONNECT |
| `0x4E` | Auth Response | 01 字节串 | 认证应答 | CONNECT |
| `0x50` | WAN UUID | 01 字节串 | 广域网 UUID | OBEX 1.5 |
| `0x51` | Object Class | 01 字节串 | 对象类别标识 | OBEX 1.5 |
| `0x52` | Session Parameters | 01 字节串 | 会话参数 | OBEX 1.5 |
| `0x93` | Session Sequence Number | 10 1B 量 | 会话序号 | OBEX 1.5 |
| `0x94` | Action ID | 10 1B 量 | ACTION 操作类型 | OBEX 1.5 |
| `0x97` | SRM | 10 1B 量 | Single Response Mode 开关 | OBEX 1.5 |
| `0x98` | SRMP | 10 1B 量 | SRM 参数 | OBEX 1.5 |
| `0xC0` | Count | 11 4B 量 | 操作涉及的对象数量 | 规范定义,实际 profile 很少用 |
| `0xC3` | Length | 11 4B 量 | **对象总字节大小** | PUT 首包;GET 请求/响应 |
| `0xC4` | Time | 11 4B 量 | UTC 4 字节时间戳(兼容旧版) | PUT/GET,旧设备 |
| `0xCB` | Connection ID | 11 4B 量 | **会话 ID**;CONNECT Response 下发,后续**所有 Request 必带** | CONNECT Response;PUT/GET/SETPATH/DISCONNECT Request |
| `0xCF` | Creator ID | 11 4B 量 | 对象创建者标识 | PUT/GET |
| `0xD6` | Permissions | 11 4B 量 | 权限位 | OBEX 1.5 |
| `0xD9` | Object Properties | 11 4B 量 | 对象属性 | OBEX 1.5 |

(gobex 侧完整定义在 gobex-header.h:20-44)

### 4.3 易错点

- **Body / EndOfBody 是带 2B 长度的**:抓包常看到 `48 00 1A ...`,其中 `00 1A` 就是
  "Header 总长 26 字节(3 + 23 字节数据)"。它们没有"无长度"的特殊格式,
  唯一特殊的是**使用规则:必须是 Payload 的最后一个 Header**,后面不能再跟别的。
- **编码 10 是"HI + 1 字节值",11 才是 4 字节整数**:别把 0xCB/0xC0/0xC3/0xC4 记成
  "1 字节量",它们高 2bit 都是 `11`(0xC0 & 0xC0 = 0xC0 → UINT32)。
- **编码 00 是 Unicode 字符串,不是整数**:0x01 Name、0x05 Description 都带
  2 字节长度前缀,内容是 UTF-16BE。
- **Object Class 是 0x51**(OBEX 1.5),不是 0x4F。
- **SETPATH 有 2 个固定字节**(Flags + Constants)在 Header 之前,不是纯 Header 序列。

## 5. 完整报文实例(逐字节拆解)

### 5.1 CONNECT(FTP 客户端 → 服务端)

```
80 00 1A  10 00 40 00  46 00 13 F9 EC 7B C4 95 3C 11 D2 98 4E 52 54 00 DC 9E 09
└─┬┘ └┬┘   └───┬───┘  └────┬────┘ └───────────────┬───────────────┘
Opcode TotalLen  协商头      Target Header        FTP 服务 UUID(16B)
0x80    = 26     Ver=0x10   46=字节串编码          F9EC7BC4-953C-11D2-
                 Flags=0    Len=0x0013=19          984E-525400DC9E09
                 MaxPktLen  = 1+2+16 ✓
                 = 0x4000
```

- TotalLen 0x001A = 26 = 3(包头)+ 4(协商头)+ 19(Target Header)✓
- Target 的 2B Len = 0x0013 = 19 = **整个 Header 总长**(1 HI + 2 Len + 16 UUID)✓

### 5.2 CONNECT Response(服务端 → 客户端)

```
A0 00 1F  10 00 40 00  4A 00 13 <16B 服务端UUID>  CB 00 00 00 01
└─┬┘ └┬┘   └───┬───┘  └────┬────┘               └─────┬─────┘
rspcode TotalLen  协商头    Who Header                Connection ID
0xA0 OK = 31      (同上)    Len=0x0013=19             4B 量,值=1
```

- TotalLen 0x001F = 31 = 3 + 4 + 19 + 5 ✓
- **CID = 1 下发后,Client 之后的每个 Request 都必须带 `CB 00 00 00 01`**。

### 5.3 SETPATH(切到根目录,带 CID)

```
85 00 0A  02 00  CB 00 00 00 01
└─┬┘ └┬┘   └┬┘└┘  └─────┬─────┘
Opcode TotalLen Flags Constants   CID
0x85    = 10    =0x02  =0         4B 量,值=1
              (目录不存在
               时不创建)
```

- 固定 2 字节(Flags + Constants)在 Header 之前;不带 Name Header = 回根目录
- TotalLen 0x000A = 10 = 3 + 2 + 5 ✓

### 5.4 PUT(单包上传 100 字节 vCard)

```
82 00 92
  01 00 0F  00 70 00 62 00 2E 00 76 00 63 00 66 00 00    ← Name "pb.vcf"
  CB 00 00 00 01                                         ← CID(4B 量)
  42 00 0F  74 65 78 74 2F 78 2D 76 43 61 72 64           ← Type "text/x-vcard"
  C3 00 00 00 64                                         ← Length=100(4B 量)
  48 00 67  <100B 数据>                                   ← Body(最后一片)
```

- Name:Unicode 编码,2B Len = 0x000F = 15 = 3 + ("pb.vcf" 5 字符 × 2B + 2B null 结尾)✓
- Type:字节串编码,2B Len = 0x000F = 15 = 3 + 12 ✓(ASCII,无 null 结尾)
- Length:0xC3 = 4B 量,值 0x64 = 100 = 对象总字节数
- Body:2B Len = 0x0067 = 103 = 3 + 100 ✓ —— **Body 是带长度的**;
  因为 Final=1(0x82)且最后一片,规范上本应使用 EndOfBody(0x49),
  小对象单包时不少实现直接用 Body,对端都兼容
- 服务端回应:`A0 00 08  CB 00 00 00 01`(OK + 回显 CID)

### 5.5 GET(分片下载)

```
Client: 83 00 17  CB 00 00 00 01  42 00 0F 74 65 78 74 2F 78 2D 76 43 61 72 64
                         └── CID ──┘  └───────── Type "text/x-vcard" ─────────┘
Server: 90 00 25  CB 00 00 00 01  48 00 1A <26B 数据>    ← 0x90 Continue + Body 片
Server: 90 00 25  CB 00 00 00 01  48 00 1A <26B 数据>    ← Client 再发 GET,再来一片
   ...
Server: A0 00 0B  CB 00 00 00 01  49 00 03               ← 最后:0xA0 + 空 EndOfBody
```

- `48 00 1A`:Body Header 总长 0x001A = 26 = 3 + 23 字节数据 ✓(再次证明 Body 带长度)
- `49 00 03`:EndOfBody **空值**也要带长度字段,0x0003 = 3 ✓
- GET 的每一片都是 Client 发一次新 GET 换来的,Server 不会主动连续推

### 5.6 ABORT / DISCONNECT

```
FF 00 03                          ← ABORT:3 字节空包,无 payload,无 Response
81 00 08  CB 00 00 00 01          ← DISCONNECT:带 CID,Server 回 0xA0
```

## 6. 与 BlueZ 实现的对照

```
手机 ⇄ 蓝牙 RFCOMM(OPP/FTP) 或 L2CAP GOEP(PBAP/MAP)
        │ fd
bluetoothd(src/profile.c)                 ← 只转 fd,不解析 OBEX
        │ org.bluez.Profile1.NewConnection
obexd(plugins/bluetooth.c:235 注册 Profile1)
   ├─ 服务端:obexd/src/* + obexd/plugins/*(pbap.c / map.c / ftp.c / opp.c / filesystem.c)
   │          D-Bus:org.bluez.obex.AgentManager1(认证代理,对象路径 /org/bluez/obex)
   ├─ 客户端:obexd/client/*(对外 D-Bus:Client1 / Session1 / Transfer1,供 obexctl 等使用)
   └─ 帧编解码:gobex/(gobex.c · gobex-packet.c · gobex-header.c · gobex-apparam.c)
```

| 协议概念 | gobex 源码位置 |
| --- | --- |
| Opcode / rspcode 常量(低 7 位基准码) | gobex-packet.h:20-67 |
| Final bit 0x80 | gobex.c:30 |
| CONNECT 固定协商头(version/flags/mtu) | gobex.c:114 `struct connect_data` |
| SETPATH 固定头(flags/constants) | gobex.c:120 `struct setpath_data` |
| ABORT 空包构造 | gobex.c:813 |
| Header 4 种编码位 | gobex-header.c:21-24 |
| 2B Len = 值 + 3 | gobex-header.c:126-127(encode)、:243(校验) |
| Header ID 全集 | gobex-header.h:20-44 |
| PBAP/MAP 的 App Parameters TLV | gobex-apparam.c(obexd/plugins/pbap.c 使用) |

- **bluetoothd 只转 fd**:与 HFP 文档(hfp-sco-setup.md)里"bluetoothd 不参与数据面"
  是同一个模式——obexd 以 `org.bluez.Profile1` 注册 OPP/FTP/PBAP/MAP 的
  profile(obexd/plugins/bluetooth.c:235),bluetoothd 收到入向连接后回调
  `Profile1.NewConnection` 把 socket fd 交给 obexd,OBEX 的编解码从此与
  bluetoothd 无关。
- **客户端侧**:`obexctl` 命令行工具、org.bluez.obex.Client1 D-Bus API
  (obexd/client/manager.c:38)都是走 gobex 库做帧编解码。

## 7. 抓包与调试

- **Wireshark / btmon**:过滤 `obex`,逐包显示 cpcode/rspcode 与每条 Header
  (名称、HI、长度、值)。抓蓝牙包用 `btmon -w dump.pcap`,再用 Wireshark 打开。
- **对端调试**:手机端 OPP 推送一个文件,在本机
  `btmon` 即可看到完整的 CONNECT → SETPATH → PUT 序列,对照第 5 节逐字节验证。
- **obexd 日志**:`obexd -d -n`(前台 + 调试输出);gobex 的 header 编解码日志在
  gobex-header.c:114 的 `g_obex_debug(G_OBEX_DEBUG_HEADER, "header 0x%02x", ...)`。
- **测试用 obexctl**:
  ```
  obexctl                                   # 交互式 shell:list / connect <MAC>
  # 或直接:
  obexctl --agent                         # 起认证代理
  obexctl connect <MAC>                   # 建 Session,再 push / pull / get
  ```
- **常见抓包疑问对照**:
  - 看到 `48 00 1A` → 是 Body Header + 2B Len(0x1A=26),不是两个 Header
  - 看到 `CB 00 00 00 01` → CID=1,4B 量编码
  - 每个 GET 之后紧跟一条 0x90 → 一问一答的正常现象,不是重传

## 8. obexd 架构:多 profile 并行支持的机制

### 8.1 一句话模型

单进程 + GLib 单线程 main loop;**一条传输层连接(一条 RFCOMM / L2CAP GOEP / UNIX
socket)= 一个独立的 `obex_session`**。所谓"并行支持多 profile",就是 N 个 session 的
状态机在事件循环里交错推进——没有线程、没有锁,所有状态都是 per-session 的。

### 8.2 profile 怎么挂上去:一个 profile = 一个插件 + 一张操作表

- 每个 profile 一个源文件,末尾 `OBEX_PLUGIN_DEFINE(pbap, pbap_init, pbap_exit)`
  (obexd/plugins/pbap.c:1033),`pbap_init` 里调 `obex_service_driver_register(&pbap)`
  (API 声明在 obexd/src/manager.c:35)。
- `struct obex_service_driver`(obexd/src/service.h:13)是操作表:`name`、`target`
  (16 字节 OBEX Target UUID,用于路由)、`connect/get/put/setpath/disconnect/reset`
  一组回调。
- PBAP 还额外注册 3 个 mime 驱动(`mime_pull` / `mime_list` / `mime_vcard`),这是
  **第二层分发**:同一条 PBAP 连接内,再按请求的 Type 头(x-bt/phonebook、
  x-bt/vcard-listing、x-bt/vcard)选不同的对象读取逻辑。

### 8.3 连接怎么进来:每条连接一个 session

1. 蓝牙侧:obexd/plugins/bluetooth.c 把各 profile 的 UUID + RFCOMM/L2CAP 通道注册给
   bluetoothd 的 ProfileManager1(bluetooth.c:265-270);对端连接请求到达时 bluetoothd
   只做一件事——把 socket fd 转给 obexd(见第 6 节)。
2. accept 回调(obexd/src/server.c:114)→ `obex_session_start()`(obexd/src/obex.c:964):
   - `g_new0` 一个 `obex_session`,分配递增的 `os->id`(obex.c:974-975);
   - `os->service` 先用 `obex_service_driver_find(server->drivers, NULL, 0, NULL, 0)`
     取第一个驱动**占位**(obex.c:977);
   - `g_obex_new()` 建 GObex 实例(obex.c:984),并给**这个** GObex 注册请求处理函数:
     CONNECT→`cmd_connect`、DISCONNECT→`cmd_disconnect`、PUT→`cmd_put`、
     GET→`cmd_get`、SETPATH→`cmd_setpath` 等(obex.c:990-996)。
3. 关键点:每条连接注册的是**同一个 `cmd_connect` 函数**,但 user_data 是各自 session
   的 `os`——状态隔离靠"每连接一份数据",不是代码复制。

### 8.4 请求怎么路由:CONNECT 时按 Target 选 profile

- `parse_service()`(obex.c:232)取 CONNECT 包的 Who/Target 头,
  `obex_service_driver_find()` 在 `server->drivers` 列表里按 UUID 匹配 →
  `os->service` 从占位值锁定到具体 profile;
- `os->service->connect()` 建立 per-session 数据(`pbap_session` / `mas_session` 等),
  存进 `os->service_data`;
- 之后这条连接上的 GET/PUT/SETPATH 全部走
  `os->service->get/put/setpath(os, os->service_data)`,profile 内部再从 service_data
  取自己的 session 数据。

### 8.5 并发模型要点

- OBEX 本身半双工(第 1 节):一条连接同一时刻只处理一个请求,同 session 内天然无竞争;
- 跨 session 的共享只有全局注册表:`manager_register_session()` 把 session 挂到
  D-Bus 对象路径 `/org/bluez/obex/server/sessionN`(客户端侧是
  `/org/bluez/obex/client/sessionN`);
- 长 IO(大文件 PUT/GET 流式读写)不阻塞 main loop:挂 `obex_object_set_io_watch()`
  等 fd 可读写,处理完再回到事件循环。

## 9. CONNECT 流程与 Application Parameters 解析

### 9.1 cmd_connect 完整流程(obex.c:276)

```
print_event(G_OBEX_OP_CONNECT)
  │
  ▼
parse_service(os, req)          → os->service = 匹配的 profile 驱动
  │
  ▼
os->service == NULL ||
os->service->connect == NULL ?  ── 是 ──► 回 -EPERM,结束
  │ 否
  ▼
parse_apparam(os, req)          → os->apparam / os->apparam_len
  │
  ▼
os->service_data = os->service->connect(os, &err)
  │                └─ PBAP: pbap_connect()(obexd/plugins/pbap.c:473)
  │                     obex_get_apparam(os,&buffer) 读的就是 os->apparam
  │                     decode → get_uint32(0x10) → pbap->supported_features
  │                     service_data = 这个 pbap_session
  ▼
err < 0 ? ── 是 ──► os_set_response(os, err),结束
  │
  ▼
os->cmd = G_OBEX_OP_CONNECT
  │
  ▼
构造成功响应 rsp;若 service->target 非空(PBAP 有 PBAP_TARGET)
则加 WHO 头 → g_obex_send() 发出
  │
  ▼
响应发完 → os_reset_session()(obex.c:426)── free(os->apparam)
```

> 顺序要点:`parse_apparam` 放在 service 检查**之后**、`service->connect()` **之前**——
> 只有确定了 target 才知道按哪个 profile 的语义去解 apparam,它是"连接被 profile
> 认领后、建 session 数据前"的入参解析。

### 9.2 apparam 存哪里、活多久

- `parse_apparam()`(obex.c:257):`g_obex_header_get_bytes()` 拿到的指针指向
  **GObexPacket 内部的 buffer**(包处理完就释放),所以必须 `util_memdup()` 拷贝一份,
  存进 session:`os->apparam` + `os->apparam_len`。
- 语义:**os->apparam 永远等于"当前请求"的 Application Parameters**——CONNECT/GET/
  SETPATH 每次调用都会覆盖(因此覆盖前要 `free()` 旧值,否则每个请求泄漏一份)。
- 生命周期:本次请求的响应发出后,由 `os_reset_session()`(obex.c:426,`reset:` 标签)
  统一 `free()`;disconnect 时 `obex_session_destroy` → `os_reset_session`
  (obex.c:948)再清一次。
- 读取 API:`obex_get_apparam()`(obex.c:1071 / obex.h:34),只返回指针不拷贝。
- **推论(易踩坑)**:apparam 是"请求级"临时数据,插件回调里必须**当场解析完**——
  比如 `pbap_connect` 只把解析出的 `supported_features` 存进 `pbap_session`,
  不保留 apparam buffer 的指针(存了就是 dangling pointer)。

### 9.3 历史:为什么 cmd_connect 原来不解析 apparam

- `parse_apparam()` 是 2010 年 gobex 移植时引入的(commit `39a5f727d`),从诞生起只挂在
  `cmd_get`(obex.c:644)和 `cmd_setpath`(obex.c:833)。
- 当时的 profile(OPP / FTP / BIP / PBAP 1.1)在 CONNECT 请求里只带 Target/Who 做路由,
  apparam 是"操作级"参数(电话本过滤、排序、偏移等),只出现在 GET/SETPATH/PUT。
- PBAP 1.2(2011 年规范)/ MAP 1.2 才规定 CONNECT 请求要带 SupportedFeatures;BlueZ 的
  **客户端** 2014 年补上了发送(commit `5bf03cc40`),但**服务端**解析长期缺失——
  `mas_connect`(obexd/plugins/mas.c:115)至今也不解析 CONNECT 请求里的
  `MapSupportedFeatures`(MAS 的 `get_params()` mas.c:69 只在 GET/PUT 时读 apparam)。
  对 PSE 来说这是纯信息性参数,不解析也不影响基本功能,所以缺口一直没被发现。

## 10. obexd 客户端架构(obexd/client)

### 10.1 session 粒度:每(设备 + service)一个,带复用

- 入口:`org.bluez.obex.Client1.CreateSession` → `create_session()`
  (obexd/client/manager.c:161)。
- `obc_session_create()`(obexd/client/session.c:564)先调 `session_find()`
  (session.c:472)按 **destination + driver->service + source + owner** 查重:命中就
  复用已有 session,否则 `obc_transport_find("Bluetooth")` + `obc_driver_find(service)`
  按 Target UUID 选 profile 驱动(pbap/ftp/map/opp/sync)新建。
- 因此同一台手机同时拉电话本(PBAP)、读短信(MAP)、传文件(FTP)= **3 个并行 session**,
  各有独立 D-Bus 对象路径和 profile 接口(PhonebookAccess1 / MessageAccess1 /
  FileTransfer1)。

### 10.2 同 session 内请求排队(与 server 端的区别)

- server 端不需要队列:请求由对端发,OBEX 半双工天然保证一次一个包;
- client 端则相反:上层 D-Bus 调用(Select / Pull / Get)可能并发到达,而一条 OBEX
  连接一次只能飞一个请求——所以 `obc_session` 里有显式队列 `session->queue`
  (session.c:611):`obc_session_queue()`(session.c:853)把 `pending_request` 入队,
  connect 完成后 `process_queue`(session.c:888)逐条弹出来执行;PUT/GET 的 Transfer
  也是这个队里的项。

### 10.3 生命周期

- session 带 refcount 和 owner(创建它的 D-Bus 调用方);owner 断线 →
  `owner_disconnected` → shutdown,并清空队列(session.c:216)。

## 11. PBAP 1.2:PbapSupportedFeatures 专题

### 11.1 规范事实(请求/响应不对称,最容易记错)

| 位置 | 是否承载 0x10 | 条件 |
| --- | --- | --- |
| CONNECT **请求**(PCE → PSE) | ✅ 承载 | PCE 发现 PSE 的 SDP 记录有 PbapSupportedFeatures 属性(0x0317)→ 必须带("Mandatory if the PSE advertises a PbapSupportedFeatures attribute in its SDP record, else excluded",规范 p.48) |
| CONNECT **响应**(PSE → PCE) | ❌ 不回 | 无此要求;PCE 了解 PSE 能力靠 **SDP 0x0317**,不靠响应 |

- 0x10 格式:TLV tag = 0x10,4 字节(uint32)位图——Bit0 Download、Bit1 Browsing、
  Bit2 Database Identifier、Bit3 Folder Version Counters、Bit4 vCard Selecting、
  Bit5 Enhanced Missed Calls、Bit6 X-BT-UCI、Bit7 X-BT-UID、Bit8 Contact Referencing、
  Bit9 Default Contact Image Format,其余保留为 0(完整 tag 表见规范 Table 6.3)。
- **没有** ProfileVersion apparam tag:PBAP 版本走 SDP `ProfileDescriptorList`
  (≥ 0x0102 即 1.2),不通过 OBEX 层协商。
- 缺失时的默认假设:0x00000003(Download + Browsing,即按 PBAP 1.1 处理)。

### 11.2 代码对照(BlueZ 两端)

- **发送端**(BlueZ 当 PCE):`pbap_supported_features()`
  (obexd/client/pbap.c:1225):版本 < 0x0102 或 PSE 的 SDP 0x0317 属性缺失/为零 →
  不发;否则 `g_obex_apparam_set_uint32(NULL, 0x10, 全 10 个能力位)`
  (client/pbap.c:1252,tag 定义在 client/pbap.c:71)。实际挂包在 `transport_func`
  里的 `g_obex_connect(..., G_OBEX_HDR_APPARAM, ...)`(client/session.c:384-405)。
- **接收端**(BlueZ 当 PSE):`cmd_connect` → `parse_apparam`(obex.c:297)→
  `pbap_connect`(obexd/plugins/pbap.c:473)decode tag 0x10 → 存
  `pbap_session.supported_features`(pbap.c:74),缺失默认 0x03。
- **交叉印证**:BlueZ 的 PCE `connect_cb`(client/session.c:313)只检查 response code、
  完全不解析 CONNECT 响应的 apparam——再次印证响应侧没有 0x10 的依赖。
