# STATUS

- 刚完成：H2b 默认权限实测（备用机）：默认 ACL 下普通权限不能只读核验 WFP 规则、也不能改规则（真实标准用户 netsh wfp show filters → ERROR_ACCESS_DENIED 5；受限 token 下 wfpctl list → FwpmFilterCreateEnumHandle0 rc=0x5，probe block-test → FwpmEngineOpen0 OK 但 FwpmTransactionBegin0 rc=0x5 无写入）。Claude 裁决（claude-v03.json）：H2b 未通过、M2 不开始；先做 H2b-2（固定 GUID + 子层/过滤器 sd 给目标 SID 授 FWPM_ACTRL_READ + verify GetByKey 逐条比对）并用真实标准用户复测；同时采纳 Gemini 意见把 permit-skycore 改窄为 SkyCore AppId + <relay-ip>:<relay-port> TCP + 物理网卡 LUID（仅 V4），业务上游仍只按 TUN 接口放行、不绑程序路径；中继地址来自显式配置，缺失即拒绝 apply。证据 reports/m2/20261230-h2b-standard-priv-evidence.md。
- 卡在哪：H2b-2 未实现/未复测；真实标准用户会话下 .NET exe 夹具问题（自建 CreateProcessAsUser 会话 0x8007045A）待解决；SkyCore 是否还依赖 UDP/备用中继未观察；WSL2 容器出网归因、真实 WSL2 NAT 路径仍未验。
- 下一步：① 改 wfpctl（固定 filter GUID、apply 传 sd/--allow-sid、verify 用 GetByKey 比对返回 40）；② 真实标准用户复测 H2b-2 四场景（授权用户通过/另一标准用户拒绝/授权用户删改拒绝/退出后 not found）；③ 按裁决改放行规则并复测：SkyCore 能连中继、其他进程直连中继被阻、SkyCore 连其他地址被阻、H2b 仍通过。
