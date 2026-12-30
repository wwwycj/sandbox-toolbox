# STATUS

- 刚完成：v0 实测通过后已向 Claude 请示 v0.1 规则设计并拿到评审：框架可行，上线前必改三处——FWP_UINT64 传指针（LUID 用 value.uint64=&luid）、TUN LUID 运行时按别名/Meta Tunnel 解析不硬编码、删掉为 SMB 准备的 LAN 出站放行（入站 445 在 RECV_ACCEPT 层）；权重用 FWP_UINT8（PERMIT 12 / BLOCK 0）；v0.1 不加 IPFORWARD，先测 WSL2 可见性；DHCPv4/v6、ICMPv6 RS/NS/NA 用 IP_PROTOCOL + 本地/远端端口别名；测试顺序：带外 taskkill 兜底 → 盘点 → 干跑 → 只 PERMIT → WSL 探测 → 全量 60s/180s。
- 卡在哪：v0.1 尚未写代码（permit 环回/TUN/SkyCore + DHCP/NDP + block-all 还没实现）。
- 下一步：实现 wfpctl v0.1（动态会话 180s + T+200s 带外 taskkill 计划任务）并在备用机做干跑/只PERMIT/全量实测。
