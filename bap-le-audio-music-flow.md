# TMAP/BAP LE Audio 音乐流完整流程(connect → 建流 → 传输)

> 场景:手机(central/initiator)↔ TWS 耳机(peripheral/acceptor),TMAP 场景,
> 音乐流媒体 + 麦克风上行。音频框架 = PipeWire + WirePlumber,协议栈 = BlueZ。
>
> 路径约定:
> - `profiles/audio/...`、`src/shared/...`、`src/...` = bluez 仓库(本仓库)
> - 方向命名:本文"下行/听音乐" = 手机发、耳机收,对应**本地 source stream、
>   远端 Sink ASE**;"上行/mic" = 耳机发、手机收,对应**本地 sink stream、
>   远端 Source ASE**

## 目录

- [0. 关键结论(先读)](#0-关键结论先读)
- [1. 总体架构:TMAP 的定位](#1-总体架构tmap-的定位)
- [2. 配置](#2-配置)
- [3. connect 流程](#3-connect-流程)
- [4. BAP 会话建立](#4-bap-会话建立)
- [5. PACS 发现与 codec 决策](#5-pacs-发现与-codec-决策)
- [6. ASCS 配置流程与状态机](#6-ascs-配置流程与状态机)
- [7. QoS 配置细节](#7-qos-配置细节)
- [8. D-Bus 通信](#8-d-bus-通信)
- [9. 建流数量规则](#9-建流数量规则)
- [10. TWS 实例分析(4 sink + 2 source)](#10-tws-实例分析4-sink--2-source)
- [11. CSIP 支持情况](#11-csip-支持情况)
- [12. mic(上行)流建几条:专题](#12-mic上行流建几条专题)

## 0. 关键结论(先读)

1. **TMAP 插件只做身份**:读/注册 TMAS 服务(0x1855)的 Role characteristic
   (`profiles/audio/tmap.c:57,103`)。音乐流媒体由 **BAP** 完成,TMAP 的联动点只有
   一个:bap profile 声明 `after_services = VCS/TMAS/GMAS`,等 TMAS 等服务就绪后
   才启动 unicast 配置(`profiles/audio/bap.c:4404`)。
2. **codec 不是 bluetoothd 定的**:远端 PACS 的 capabilities 经
   `MediaEndpoint1.SelectProperties` 交给 sound server(PipeWire),PipeWire 选定
   config bytes + QoS 还回来,bluetoothd 原样塞进 ASCS Codec Config / QoS Config。
3. **数据面不经过 bluetoothd**:配置完成后,PipeWire 调
   `MediaTransport1.Acquire` 拿到 **ISO socket 的 fd**,直接收发 LC3 帧,CIS 调度
   由内核完成(`profiles/audio/transport.c:2008`)。
4. **建流数量由 PAC 声明决定,与 ASE 个数无关**:
   `bt_bap_select`(`src/shared/bap.c:6780`)按"Locations 位图 ÷ 声道数交集"切分
   流,**每个方向总预算 2 个声道**(BAP AC 级别)。声明的 ASE 数是能力上限,
   不建流的 ASE 一直 Idle。
5. **CAP(Common Audio Profile)在 BlueZ 里没有独立实现**:CAP 要求的流程就是
   BAP 状态机本身,谁做 initiator 由 `btd_service_is_initiator` 判断
   (`profiles/audio/bap.c:2347`);多设备协调靠 CSIP。

## 1. 总体架构:TMAP 的定位

TMAP 规定 LE Audio 功能组合,BlueZ 里 TMAP 插件只做 TMAS GATT 服务
(`profiles/audio/tmap.c:57`,`remote_uuid = TMAS_UUID(0x1855)`):

- **客户端侧**:`tmap_accept()`(tmap.c:103)→ `bt_tmap_attach()`
  (`src/shared/tmap.c:204`)注册 TMAS 通知、读 Role characteristic
  (`src/shared/tmap.c:139-158`,结果存 `role_value`)。
- **服务端侧**:`tmap_adapter_probe()`(tmap.c:148)→ `bt_tmap_add_db()` 在本地
  GATT DB 注册 TMAS 服务。
- Role 的**唯一用途**是暴露成 D-Bus 属性:`probe_tmap_role`(`profiles/audio/bap.c:462`)
  把 TMAS role 字符串(ct/cg/ums/umr…)列到每个 `pac_*` endpoint 的 Features 字典里
  (bap.c:489-543)。**role 不参与任何建流决策**。

组件分工:

```
sound server(PipeWire) ──D-Bus── bluetoothd ──GATT(ATT)── 耳机
  Media1.RegisterEndpoint   tmap.c  角色            TMAS/PACS/ASCS/BASS
  MediaEndpoint1(双向)      bap.c   建流状态机        ASCS ASE 状态机
  MediaTransport1.Acquire   media.c endpoint/PAC
                            transport.c ISO fd       ──ISO(CIS)──→ LC3 数据面
```

音乐流媒体是 BAP 的活:`bap_profile` 的 `remote_uuid = PACS_UUID(0x1850)`
(`profiles/audio/bap.c:4388`),`auto_connect = true`,且
`after_services` 等 VCS/TMAS/GMAS 全部就绪(`bap.c:4404`)。

## 2. 配置

| 配置 | 位置 | 作用 |
|---|---|---|
| `Experimental = true`(或 bluetoothd `-E`) | src/main.conf:125 | `.experimental = true` 的 profile(tmap/bap 都标了)不注册会被拒(`src/profile.c:838`) |
| `KernelExperimental = 6fbaf188-...`(ISO socket) | src/main.conf:133,142 | `bap_probe` 检查 `EXP_FEAT_ISO_SOCKET`,没有直接 `-ENOTSUP`(`profiles/audio/bap.c:4194`) |
| 内核 CONFIG_BT_ISO | 内核 | 提供 ISO socket,Acquire 返回的 fd 就是它 |

## 3. connect 流程

1. 设备 LE 连接 → GATT service discovery,发现的服务 UUID 列表交给
   `device_probe_profiles()`(`src/device.c:5930`)。
2. 按 `remote_uuid` 匹配 profile → 建 `btd_service` → `service_probe()`
   (`src/service.c:216`)→ profile 的 `device_probe`。
3. **tmap**:`tmap_probe()` 空操作;连接后 `tmap_accept()` 读 Role。
4. **bap**:`bap_probe()`(`profiles/audio/bap.c:4183`)创建 `bt_bap` 会话,注册三个回调:
   - `bap_ready`(bap.c:4061):PACS 读完置位
   - `pac_added`/`pac_removed`:远端 PAC 增删
   - `bap_state`(bap.c:3221):ASCS stream 状态机
   `bap_accept()`(bap.c:4231)→ `bt_bap_attach(client)` 挂 GATT client。
5. 启动:`bap_ready` 且 VCS/TMAS/GMAS `services_ready` 齐(`bap_services_ready`,
   bap.c:4073)→ `bap_ucast_start()`(bap.c:2429)。

## 4. BAP 会话建立

1. **创建会话对象**:`bt_bap_new(本地 GATT db, 远端 GATT db)`
   (`src/shared/bap.c:5045`),分配 `bt_bap` 结构:本地/远端两个 PAC 数据库
   (`bdb->sinks/sources`)、stream 队列、各类回调表(pac/ready/state)。
2. **挂上 GATT client**:`bt_bap_attach()`(`src/shared/bap.c:6154`):
   - clone GATT client,注册 idle 回调;
   - `bap_attach_att()`(6132)+ `bap_cp_attach()`(6047):**注册 ASCS Control Point
     的通知**——对端所有 ASE 状态变化都从这里进来,最终落到 `bap_state` 回调;
   - PACS 服务已在 db 里则立刻 `bt_gatt_client_read_value` 读 **Sink PAC /
     Source PAC / Locations / Context**(`read_sink_pac`、`read_source_pac`…),
     否则先 `gatt_db_foreach_service(PACS_UUID/ASCS_UUID)` 找服务再读。
3. **远端 ASE 解析**:`foreach_ascs_char`(`src/shared/bap.c:6063`)按
   characteristic UUID(ASE_SINK_UUID 0x2BC4 / ASE_SOURCE_UUID 0x2BC5)把每个 ASE
   解析进 `remote_eps`,**ASE 方向由 UUID 决定**。
4. 对端连我们(acceptor 角色)则走 `bap_attached()`(`profiles/audio/bap.c:3833`),
   同样注册 `bap_state`,作为 ASCS server 响应 Codec Config 等操作。
5. PACS 读完:`bap_pac_merge()`(`src/shared/bap.c:4319`)解析 PAC record →
   `bap_add_sink/bap_add_source` → 触发 `pac_added` 回调。

## 5. PACS 发现与 codec 决策

决策权在 **sound server**,bluetoothd 只做搬运:

1. 远端 PACS 的 PAC record 带:codec ID(LC3=0x06 或 vendor cid/vid)、
   codec specific capabilities LTV(采样率 0x01/帧时长 0x02/声道数 0x03/
   octets 0x04/blocks 0x05,`src/shared/bap-defs.h:36-43`)。本地 PAC 来自 app
   `RegisterEndpoint` 的 Capabilities(`endpoint_init_pac`,
   `profiles/audio/media.c:1361`,`bt_bap_add_vendor_pac_full` media.c:1416,
   ops 表 `pac_ops` 的 `.select = pac_select` media.c:1349)。
2. `bap_ucast_start`(bap.c:2429)→ `pac_register` 为每个远端 PAC 注册一个
   **MediaEndpoint1 对象** `/org/bluez/hciX/dev_XX/pac_sink0|pac_sourceN`
   (`ep_register`,bap.c:2077)→ `bap_select_all`(bap.c:2342)。
3. `pac_select`(bap.c:2290)对每个 (lpac, rpac) 配对调 `bt_bap_select`
   (`src/shared/bap.c:6780):算双方声道数交集(`bap_pac_ch_counts`,6745)、远端
   Locations、远端 ASE 数(`bap_count_eps`,6765),按声道分配,调
   `lpac->ops->select` = media.c 的 `pac_select`(media.c:1035)。
4. media.c 通过 D-Bus 调 **app 注册的 MediaEndpoint1 的 `SelectProperties`**
   (media.c:1135),参数是远端 PAC 的 capabilities/endpoint/locations/QoS
   (CIG/CIS 置 `BT_ISO_QOS_CIG_UNSET/CIS_UNSET` 表示待分配,media.c:1004)。
5. app 返回 `{Capabilities, Metadata, QoS}` → `pac_select_cb`(media.c:992)解析
   (`parse_select_properties` media.c:943)→ 回调 bap.c 的 `select_cb`(bap.c:2268):
   `setup_new` 存进 `bap_setup`。全部 PAC 选完 → `bap_select_complete`(bap.c:2245)
   → `bap_config`(bap.c:2231)。

## 6. ASCS 配置流程与状态机

BAP unicast 流程就是 ASCS 的 ASE 状态机(BAP 规范 Table 3.2),状态定义在
`src/shared/bap-defs.h:26`:

```
IDLE → CONFIG → QOS → ENABLING → STREAMING
                               ↘ DISABLING → QOS → RELEASING → IDLE
```

**Initiator(central,发 ASCS 操作的一方)按顺序发 Control Point op**:

| 步骤 | BlueZ 实现 | ASCS op | 状态迁移 |
|---|---|---|---|
| 1. 能力发现 | `bt_bap_attach` 读 PACS(shared/bap.c:6154) | — | — |
| 2. Codec Config | `setup_config`(bap.c:2133)→ `bt_bap_stream_config` → `bap_ucast_config`(shared/bap.c:2050):codec ID + LTV 配置 | Config Codec | IDLE→CONFIG |
| 3. QoS Config | `setup_qos`(bap.c:882)→ `bt_bap_stream_qos` → `bap_ucast_qos`(shared/bap.c:2103) | Config QoS | CONFIG→QOS |
| 4. Enable | `bt_bap_stream_enable` → `bap_ucast_enable`(shared/bap.c:2248) | Enable | QOS→ENABLING→STREAMING |
| 5. Disable / Release | `bap_ucast_disable` / `bap_ucast_release` | — | →DISABLING / →RELEASING→IDLE |

状态机串联者:`bap_state`(`profiles/audio/bap.c:3221`)——进 CONFIG 态 →
`bap_update_cigs`(bap.c:2927)分配 CIG/CIS;进 QOS 态 → `setup_create_io`
(bap.c:3202)建 ISO socket;CIS 连上 → STREAMING → Acquire 返回 fd。

**Acceptor(peripheral)** 走另一条路:`ascs_ase_cp_write`(shared/bap.c:4083)
收到对端 Control Point 写入,解析 op 后执行/拒绝(`ascs_ase_rsp_add`,974),
通过 ASE 通知把新状态推给对端。本机做 server 时固定注册 **4 个 ASE**
(2 sink + 2 source,`NUM_SINKS/NUM_SOURCE` shared/bap.c:36-38,`ascs_new` 4189)。

## 7. QoS 配置细节

1. 初始 select 时 `qos.ucast.cig_id/cis_id = BT_ISO_QOS_CIG_UNSET/CIS_UNSET`
   (media.c:1004),由 `bap_update_cigs` 统一分配。
2. `setup_qos`(bap.c:882)顺序:**先建 ISO socket**(defer,`setup_create_io`
   bap.c:3202),**再发 ASCS QoS Config**(`bap_ucast_qos` shared/bap.c:2103,
   PDU 填 cig/cis/interval/framing/phy/sdu/rtn/latency)。
3. ISO socket 侧把 QoS 映射成内核 `struct bt_iso_io_qos`:`bap_iso_qos`
   (bap.c:2537,interval/latency/sdu/phys/rtn)。
4. CIG 分配:`bap_update_cigs_cb`(bap.c:2905)枚举**所有 session** 的 setup 按
   `cig_id` 分组(全局 `sessions` 队列 bap.c:152,`update_cig_check_session`
   bap.c:2852 只过滤同 adapter);**已有 CIG 先处理**(内核知道哪些 id 被占),
   `CIG_UNSET` 的最后分配;每个 CIG 内先重建 ISO 预留 CIS id,再发 QoS,全部
   就绪后统一 Enable。QoS 相同的流共享同一条 CIG——**跨两条 ACL 的左右耳同步
   靠的就是同 CIG**。
5. D-Bus 可见:`bap_update_qos`(transport.c:2126)读 `bt_bap_stream_get_qos()`,
   通过 MediaTransport1 的 `QoS` 属性 PropertiesChanged 告知 app。
6. QoS 完全一致的上下行流可组 **bidirectional CIS** 共享 CIS id
   (`match_stream_qos`,bap.c:2549)。

## 8. D-Bus 通信

三种接口、两个方向:

**① `org.bluez.Media1`(app → bluetoothd)**:`RegisterEndpoint(uuid=0x2BC9/0x2BCB
等 PAC UUID, Capabilities=codec caps)`(media.c:1979)。app 公布编解码能力,
media.c 把它做成本地 PACS 的 vendor PAC。

**② `org.bluez.MediaEndpoint1`(双向,两种对象,别混淆)**:
- **app 注册的**(media.c 管理):bluetoothd 调它的 `SelectProperties`(要配置)/
  `SetConfiguration`(通知配置完成,doc/org.bluez.MediaEndpoint.rst:27)/
  `ClearConfiguration` / `Release` / `Reconfigure`(rst:163)。
- **bluetoothd 暴露的** `pac_sink0`/`pac_source0`(bap.c:2077 创建):sound server
  调它们来发起配置/清理。

**③ `org.bluez.MediaTransport1`(app → bluetoothd 拿数据)**,路径
`/org/bluez/hciX/dev_XX/fdN`(transport.c:3063 创建,ops 按 UUID 选
`BAP_UC_OPS(PAC_SOURCE/SINK_UUID)` transport.c:3017):
- 方法:`Acquire`(transport.c:876,doc/org.bluez.MediaTransport.rst:25)、
  `TryAcquire`、`Release`、`Select/Unselect`(广播用,transport.c:1903)。
- Acquire 流程:`acquire` → `media_transport_resume`(transport.c:865)→
  `transport_bap_resume`(transport.c:2192):stream 已 STREAMING 则 idle 回调完成,
  否则等 `bap_state_changed`。完成时 `bap_resume_complete`(transport.c:2008)用
  `g_dbus_send_reply` 把 **ISO socket 以 `DBUS_TYPE_UNIX_FD` 回给调用者**,同时给
  imtu/omtu;`transport_set_state`(transport.c:226)发 PropertiesChanged。
- 属性:`Device`/`UUID`/`Codec`/`Configuration`/`State`(idle→pending→active)/
  `Location`(transport.c:1368,属性表 1619/1634,区分左右声道)/
  `QoS`(transport.c:2126)/`Links`(可写,transport.c:1542 `set_links` →
  `bt_bap_stream_io_link`)/`Delay`/`Volume`。
- owner 退出:`media_owner_exit`(transport.c:721)触发 suspend/Release。
- 状态感知全靠 ObjectManager 的 InterfacesAdded/Removed + 各属性
  PropertiesChanged,没有专门的"streaming 事件"接口。

## 9. 建流数量规则

**每个方向(下行 / 上行)独立计算,总预算 2 个声道(BAP AC 级别)**。
核心算法 `bt_bap_select`(`src/shared/bap.c:6780`):

```
max_channels = 2(总预算,跨轮递减)
ch_counts    = 本地PAC ∩ 远端PAC 的声道数声明(LTV 0x03;缺失默认 mono 0x01)
locations    = 远端 PAC 的 Locations 位图(FL/FR/…)
num_ase      = 远端该方向 ASE 数(每条流占一个 ASE)

while (num_ase) {
    本轮从 locations 里连续取位,第 n 个声道要求 BIT(n)&ch_counts
    且 n < max_channels;
    取不到 → break;
    分配出一轮 = 调一次 app 的 SelectProperties = 一条流;
    locations -= 本轮声道;max_channels -= 本轮声道数;num_ase--;
}
```

决策表(单 PAC 配对,预算 2ch):

| 声道交集 | Locations | 结果 |
|---|---|---|
| 2ch(stereo) | 2 位(FL\|FR) | **1 条 2ch 流** |
| 2ch | 4 位 | 1 条 2ch(预算耗尽,后 2 位放弃) |
| 1ch(mono) | 1 位 | **1 条 1ch 流** |
| 1ch | 2 位 | **2 条 1ch 流**(FL、FR 各一条) |
| 1ch | 4 位 | 仍 2 条(第 3 轮预算为 0) |
| 无 location / 无声道声明 | — | fallback:1 条,allocation=0 |

其余约束:
- 初始配置**每方向只跑一个 (lpac, rpac) 配对**:`pac_select` 返回
  `select->reconfigure`(bap.c:2337);Reconfigure 时才遍历全部配对。
- **每方向只取一个 app endpoint**(bap.c:2336 注释)。
- 只有 initiator 建流:`btd_service_is_initiator` 检查(bap.c:2347);acceptor 侧
  流数由对端发来的 ASCS Codec Config 指向哪些 ASE 决定。
- 本地没有 app 注册的 PAC → 不建流。

一句话:**流数 = 把 Locations 位图按"每流 ≤ 声道交集、总预算 ≤ 2ch"逐轮切分的
次数(上限 = 远端 ASE 数);ASE 是能力容器,不建流的 ASE 保持 Idle。**

## 10. TWS 实例分析(4 sink + 2 source)

观察现象:声明 4 sink ASE + 2 source ASE,最终建 **2 条下行(sink)流 +
1 条上行(source)流**。

推演:
- 下行:Source/Sink PAC 声明 Locations = FL|FR、声道交集 = 1(mono,含"未声明
  0x03 LTV 默认 mono")→ 第 1 轮 FL(预算 2→1)、第 2 轮 FR(预算 1→0)→
  **2 条 1ch 流**,各占一个 sink ASE,另 2 个闲置。
- 上行:Source PAC 只声明 **1 个 mic 位置** → 1 条流,2 个 source ASE 用 1 个。

mic 建几条的决策表:

| Source PAC 声明 | 结果 |
|---|---|
| 1 个 mic 位置 | **1 条** |
| 2 个 mic 位置 + mono | **2 条**(两个 mic 各一条) |
| 2 个 mic 位置 + stereo | 1 条(两个 mic 装一条流里) |

拓扑语义(一条 ACL、无 CSIP、耳机内部透传):
- 2 条 sink 流 = 左右耳各一条(FL 流、FR 流各一条 CIS),连接的那只耳把其中一条
  透传给另一只——耳机声明 mono 是故意的:每流对应一只耳,单耳模式只启用一条;
- 1 条 source 流 = 只有主耳 mic 上行,另一个 source ASE 备用;
- CIG:QoS 一致时 3 条 CIS 在同一条 CIG;上下行 QoS 完全一致可组 bidirectional
  CIS 共享 CIS id(`match_stream_qos`,bap.c:2549);
- app 看到 3 个 MediaTransport1(Location = FL、FR、mic),PipeWire 按 Location
  分别喂左右声道。

想让 mic 建 2 条:Source PAC 声明 **2 个位置 + mono**。声明 2 个 source ASE
但只报 1 个 mic 位置,永远只会建 1 条。

## 11. CSIP 支持情况

BlueZ **支持 CSIP**:`profiles/audio/csip.c`,remote_uuid = CSIS 0x1846
(csip.c:307)。

- **client 侧**:连接后读 CSIS 服务的 SIRK/Rank/Size(`bt_csip_get_sirk`,
  csip.c:238),`btd_device_add_set`(csip.c:243)把同 set 的设备挂进 DeviceSet1
  对象(src/device.c);Rank 1 是主耳。
- **server 侧**:`csis_server_probe`(csip.c:382)给本机注册 CSIS 服务 + SIRK。
- 流链接:MediaTransport1 的 `Links` 属性可写(transport.c:1542 `set_links` →
  `bt_bap_stream_io_link`),变化时 `transport_bap_update_links_uc`
  (transport.c:2068)发 PropertiesChanged;app 靠 `Links` + `Desynchronized`
  知道哪些 CIS 必须成对同步。
- **没有 CSIP 也不影响 BAP 建流**:CSIS 只是可选 profile,不在 GATT 里就不 probe;
  单 ACL 场景下左右声道靠 PAC Locations 区分、同步靠同一条 CIG 的调度保证,
  CSIP 解决的是"两条 ACL 上两个独立设备的成对同步"问题。

## 12. mic(上行)流建几条:专题

规则就一条:

**mic 流数 = 耳机 Source PAC 声明的 mic 位置数 ÷ 每流装几个声道(上限 2ch/方向)**

耳机在 **Source PAC** 里报两样东西:

1. **Locations:有几个 mic 位置**(1 个还是 2 个);
2. **声道声明:mono 还是 stereo**(每流装 1 个还是 2 个声道)。

| Source PAC 声明 | 建几条 mic 流 | 用几个 source ASE |
|---|---|---|
| 1 个 mic 位置(任何声道声明) | **1 条** | 1 个(其余闲置) |
| 2 个 mic 位置 + mono | **2 条**(两个 mic 各一条) | 2 个 |
| 2 个 mic 位置 + stereo | 1 条(两个 mic 装一条流里) | 1 个 |

预算与下行**相互独立**:每个方向各自一次 `bt_bap_select`
(`src/shared/bap.c:6780`),各自 2ch 上限(默认 `max_channels = 2`,6798)。

实例:耳机声明 2 个 source ASE,但 Source PAC 只报 **1 个 mic 位置** → 手机只建
**1 条 mic 流**,只用 1 个 source ASE,另一个保持 Idle。**2 个 source ASE 是
"最多能同时开 2 条 mic 流"的能力声明,报了几个 mic 位置才是关键**——只报 1 个
位置,就算有 100 个 ASE 也只会建 1 条。

想让手机建 2 条 mic 流,耳机需要同时满足:
1. Source PAC 声明 **2 个位置**(如 FL、FR 各表示一只耳的 mic);
2. 声道声明为 **mono**(2 ÷ 1 = 2 条;报 stereo 则 2 个声道装进 1 条流,还是 1 条);
3. 本地 app 注册了 sink endpoint 且配对成功;
4. initiator 对两个 ASE 都发起配置(否则 ASE 一直 Idle)。

其余与下行相同的规则:初始配置每方向一个 PAC 配对、一个 app endpoint
(bap.c:2336-2337);acceptor 侧被动等对端对 ASE 发 Codec Config;
`bap_update_cigs` 把 mic 流和下行流一起收进同一条 CIG,QoS 一致时组
bidirectional CIS 与下行共享 CIS id(`match_stream_qos`,bap.c:2549)。

## 附:关键文件清单

| 文件 | 职责 |
|---|---|
| profiles/audio/tmap.c | TMAP profile:TMAS client attach/role、server DB 注册 |
| profiles/audio/bap.c | BAP profile:PACS/ASCS 会话、ep 注册、select/config/ISO 状态机、CIG 分配 |
| src/shared/bap.c / bap-defs.h / tmap.c | GATT 层实现(PACS/ASCS/BASS、TMAS)、ASCS op/状态/声道算法 |
| profiles/audio/media.c | Media1/MediaEndpoint1(app 侧)、本地 PAC、SelectProperties 转发 |
| profiles/audio/transport.c | MediaTransport1、Acquire/Release、ISO fd 传递、BAP ops 表 |
| profiles/audio/csip.c | CSIS client/server、SIRK、DeviceSet |
| src/device.c / src/service.c / src/profile.c | 连接 → UUID 匹配 → profile probe 分发 |
