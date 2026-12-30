# STATUS

- 刚完成：wfpctl v0（native/wfpctl/wfpctl.cs，csc 编译）落地并在备用机通过动态会话单点阻断实测——ALE_AUTH_CONNECT_V4 BLOCK 1.1.1.1（自建子层 weight 0x7FFF，事务提交）：阻断中 curl 1.1.1.1 被拒 exit=7、example.com 仍 200，`wfpctl list` 见 filterId=172459；45 秒后进程退出，动态会话自动撤销（ours=0），1.1.1.1 恢复 301。踩坑：FwpmEngineOpen0 的 authnService 必须用 RPC_C_AUTHN_WINNT(10)，传 0 返回 0x32。
- 卡在哪：完整放行规则尚未写（环回/LAN/TUN 接口 LUID、SkyCore AppId、DHCP/NDP、WSL/IPFORWARD 层）；无持久规则/回滚任务；未过夜。
- 下一步：wfpctl v0.1——只读采集 TUN LUID + SkyCore AppId + 路由 → 完整 ALE 规则（放行环回/LAN/TUN/SkyCore AppId→中继端口，其余阻断）→ 三端实测 + 卡 C 取证。
