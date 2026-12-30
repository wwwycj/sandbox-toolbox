# STATUS

- 刚完成（2026-12-30，备用机实测 + 主力机校验）：
  - **H2b-2 通过**：wfpctl v0.2 固定 GUID（filter `7c1a2b30-4d5e-4f60-9a71-000000000001..000c`，12 条 = 10 permit + 2 block）+ 子层/每条 filter 的 SDDL（SYSTEM/Administrators 全控 + 目标标准用户 SID `FWPM_ACTRL_READ 0x80`）+ 只读 `verify`（`FwpmSubLayerGetByKey0` / `FwpmFilterGetByKey0` 逐条比对）。真实标准用户四场景：授权用户 `VERIFY OK filters=12 expected=12` exit 0；另一标准用户 `sublayer-get rc=0x5` exit 40；授权用户删改（delete-filter / delete-sublayer / block-test）全部 `rc=0x5` 无写入；apply 退出后 `sublayer-get rc=0x80320007` exit 40；退出清理 `CLEANED mode=full filtersDeleted=12 engineClosed`。注：内核把子层 weight 改写为 `0x8002`，verify 只做信息展示不 gate。证据 `reports/m2/20261230-h2b2-acl-verify-evidence.md`。
  - **规则语义通过**（按 Claude v03 Q1-C 拆分：`permit-relay` = SkyCore AppId + `<relay-ip>` + TCP `<relay-port>` + 物理网卡 LUID，仅 V4；业务上游仍 `permit-tun` 仅按 TUN 接口放行不绑程序路径）：窗口内其他程序 → LAN 被阻；被放行 AppId → LAN 其他目的被阻；其他程序 → 中继绑物理网卡被阻；被放行 AppId → 中继绑物理网卡 OK；被放行 AppId → 中继 auto（自动选路经 TUN）OK；真实 SkyCore 既有到中继的 TCP 连接持续未断；退出后恢复。证据 `reports/m2/20261230-rule-semantics-evidence.md`。
  - **Gemini parallel_m1 包已在主力机（Windows / Python 3.13.16）实测**：6 个 Python 文件 `py_compile` 通过；`tests/run_self_tests.py` 15/15 OK；`validate_contract.py` 示例 site / release-lock 通过；`check_status_redaction.py` 对本脱敏后 STATUS.md 返回 `{"ok": true}`（exit 0），负向对照（真实公网 ip:port + 用户路径）正确拦截（exit 1）。检查器已收入 `scripts/check_status_redaction.py`。
- 卡在哪 / 未验：
  - 备用机环境连接器显示离线（主机网络可达），原计划 w35（SkyCore 是否依赖 UDP / 备用中继 / 自身 DNS）未执行；
  - v2.1 验收表 H2b「20/20 次」重复性目前只做了 1 轮四场景；
  - 真实 SkyCore 路径下「窗口内新发起中继连接」未单独强测（仅观察到既有 ESTABLISHED 持续）；
  - WSL2 容器出网归因 / 真实 WSL2 NAT 路径仍未验；mock 套装未与真实沙箱/WFP 联调，Windows 下 SO_LINGER RST、特权 53 端口绑定未验证。
- 下一步：
  - **公开 STATUS 推送流程**：推前必跑 `python scripts/check_status_redaction.py STATUS.md`，非 0 退出则停；正文只用 `<relay-ip>` / `<relay-port>` 占位。注意：公开仓历史旧 commit 仍保留真实中继 IP/端口（无删史工具），是否处理待用户决定。
  - 备用机恢复后补 w35 观测 + H2b 20 次重复；向 Claude 回传 H2b-2 / 规则语义结果，确认是否进 M2。
