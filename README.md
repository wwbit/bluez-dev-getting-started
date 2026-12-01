# BlueZ Development Getting Started Guide

Documents covering BlueZ development essentials:

| Document | What's Inside |
|----------|---------------|
| [BlueZ_Architecture_Guide.md](./BlueZ_Architecture_Guide.md) | BlueZ userspace architecture: layered design, D-Bus API, tool source index, Discovery call flow |
| [linux-kernel-bt-qca-full-flow.md](./linux-kernel-bt-qca-full-flow.md) | Kernel Bluetooth subsystem: QCA driver end-to-end — probe → power on → data path |
| [Git_Upstream_Guide.md](./Git_Upstream_Guide.md) | Git & upstream workflow: essential commands, 5 real-world examples, checkpatch, Gerrit & mailing list submissions |
| [yocto_qclinux_overview.md](./yocto_qclinux_overview.md) | Yocto/QCLinux build system: Recipe → Layer → KAS → BitBake, full pipeline explained |
| [BREDR_CONNECTION_FLOW.md](./BREDR_CONNECTION_FLOW.md) | BlueZ BR/EDR connection flow: ACL, L2CAP, SDP, HCI command sequence, full call chain |
| [dbus-framework.md](./dbus-framework.md) | BlueZ D-Bus framework: object hierarchy, interface registration, method dispatch, adapter/device API |
| [D-Bus_Learning_Guide.md](./D-Bus_Learning_Guide.md) | D-Bus from zero: message bus, object path, proxy, BlueZ D-Bus development |
| [hfp-sco-setup.md](./hfp-sco-setup.md) | HFP SCO setup end-to-end (userspace → kernel → chip): enhanced/legacy negotiation, kernel call chain |
| [HCI_Enhanced_Setup_Synchronous_Connection_parameters_description.md](./HCI_Enhanced_Setup_Synchronous_Connection_parameters_description.md) | HCI Enhanced Setup Synchronous Connection command parameter breakdown |
| [spa-bluetoothd-dbus.md](./spa-bluetoothd-dbus.md) | PipeWire SPA bluetoothd D-Bus integration |
| [obex-protocol.md](./obex-protocol.md) | OBEX protocol: request/response packets, Header encoding, byte-by-byte examples, gobex source cross-reference |
| [bap-le-audio-music-flow.md](./bap-le-audio-music-flow.md) | TMAP/BAP LE Audio music: connect → PACS/codec selection → ASCS/QoS config → stream count rules → D-Bus/ISO data path |
