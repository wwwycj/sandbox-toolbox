# STATUS

- 刚完成：wfpctl v0.1 已实现并在备用机全流程实测通过：dry-run 13/13 Add ok 零残留；permits-only 11 条在位、流量正常、退出自动清空；full 60s/180s（permit 环回+TUN+SkyCore+DHCPv4/v6+ICMPv6 RS/NS/NA，block-all-v4/v6 weight 0）在位 13 条：example.com=200、curl --interface 192.168.1.101 1.1.1.1 被拒、nslookup 192.168.1.1 超时、curl -6 失败、SMB 写入正常；被独立 SYSTEM 计划任务 taskkill 强杀后 ours=0，流量立即恢复。
- 卡在哪：WSL2 可见性探测未做（决定是否上 IPFORWARD）；仍是动态会话 fail-open 原型，无持久规则/回滚任务/守护；QUIC、重连中继、过夜/重启未测。
- 下一步：v0.2——WSL2 可见性探测 → 视结果补 IPFORWARD → QUIC 与重连中继核对 → 过夜/重启场景。
