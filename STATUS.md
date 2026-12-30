# STATUS

- 协作/效率改造（2026-12-30，按 C v05 建议、用户批准）：代号 D/C/G；C 容器改为 `/ref` 只读（原 workspace）+ `/work` 独立 clone + `/out` 交付，C 可直接改代码并交 patch（不再写原 workspace）；新增推送门禁 `scripts/precheck.ps1`（py_compile + 脱敏扫描 + 198.18.0.0/15 放行自测 + Gemini 自测）与 `.githooks/pre-push`，检查器放行 RFC 2544 基准段；新增 `CLAUDE.md`、`QUEUE.md`、`docs/task-template.md`；备用机启用 WinRM 直连执行（仅放行主力 IP，专用管理账户，凭据不进 workspace），OpenSSH Server 能力已装、sshd 待备用机重启后生效。
- 刚完成（2026-12-30，备用机实测 + 主力机校验）：
  - **T-001 WSL2/Docker 出网归因**（备用机）：容器出网走宿主 `com.docker.backend.exe → 127.0.0.1:26800`（宿主代理）；动态 WFP 按 `AppId+127.0.0.1+26800` 阻断后，容器外网探测从 301 变 500，退出恢复 301。**风险**：`permit-loopback`（IP_FLAGS IS_LOOPBACK，权重 12）会放行该 loopback 连接，整套 block-all 下容器可能仍经宿主代理出网；待 C 裁决收窄或加高权重 block。证据 `reports/m2/20261230-wsl2-docker-26800-attribution-evidence.md`。
  - **H2b-2 通过**：wfpctl v0.2 固定 GUID（filter `7c1a2b30-4d5e-4f60-9a71-000000000001..000c`，12 条 = 10 permit + 2 block）+ 子层/每条 filter 的 SDDL（SYSTEM/Administrators 全控 + 目标标准用户 SID `FWPM_ACTRL_READ 0x80`）+ 只读 `verify`（`FwpmSubLayerGetByKey0` / `FwpmFilterGetByKey0` 逐条比对）。真实标准用户四场景：授权用户 `VERIFY OK filters=12 expected=12` exit 0；另一标准用户 `sublayer-get rc=0x5` exit 40；授权用户删改（delete-filter / delete-sublayer / block-test）全部 `rc=0x5` 无写入；apply 退出后 `sublayer-get rc=0x80320007` exit 40；退出清理 `CLEANED mode=full filtersDeleted=12 engineClosed`。注：内核把子层 weight 改写为 `0x8002`，verify 只做信息展示不 gate。证据 `reports/m2/20261230-h2b2-acl-verify-evidence.md`。
  - **规则语义通过**（按 Claude v03 Q1-C 拆分：`permit-relay` = SkyCore AppId + `<relay-ip>` + TCP `<relay-port>` + 物理网卡 LUID，仅 V4；业务上游仍 `permit-tun` 仅按 TUN 接口放行不绑程序路径）：窗口内其他程序 → LAN 被阻；被放行 AppId → LAN 其他目的被阻；其他程序 → 中继绑物理网卡被阻；被放行 AppId → 中继绑物理网卡 OK；被放行 AppId → 中继 auto（自动选路经 TUN）OK；真实 SkyCore 既有到中继的 TCP 连接持续未断；退出后恢复。证据 `reports/m2/20261230-rule-semantics-evidence.md`。
  - **Gemini parallel_m1 包已在主力机（Windows / Python 3.13.16）实测**：6 个 Python 文件 `py_compile` 通过；`tests/run_self_tests.py` 15/15 OK；`validate_contract.py` 示例 site / release-lock 通过；`check_status_redaction.py` 对本脱敏后 STATUS.md 返回 `{"ok": true}`（exit 0），负向对照（真实公网 ip:port + 用户路径）正确拦截（exit 1）。检查器已收入 `scripts/check_status_redaction.py`。
- 卡在哪 / 未验：
  - 备用机已恢复在线；w35（SkyCore 是否依赖 UDP / 备用中继 / 自身 DNS）尚未执行——按 C v04 要求改用 `pktmon` 在 SkyCore 重连期间观测（单次 netstat 看不到远端）；
  - v2.1 验收表 H2b「20/20 次」重复性目前只做了 1 轮四场景；
  - 真实 SkyCore 路径下「窗口内新发起中继连接」未单独强测（仅观察到既有 ESTABLISHED 持续）；
  - WSL2 归因已做（Docker 经宿主 26800）；独立 WSL2 发行版 NAT 路径仍未验（WinRM 下 wsl -l -v 无可用发行版）；mock 套装未与真实沙箱/WFP 联调，Windows 下 SO_LINGER RST、特权 53 端口绑定未验证。
- 下一步：
  - **公开 STATUS 推送流程**：推前必跑 `python scripts/check_status_redaction.py STATUS.md`，非 0 退出则停；正文只用 `<relay-ip>` / `<relay-port>` 占位。注意：公开仓历史旧 commit 仍保留真实中继 IP/端口（无删史工具），是否处理待用户决定。
  - C v04 裁决：H2b 未通过、暂不进 M2；下一步顺序：WSL2 出网归因 → 定规则范围并改非动态（待用户拍板）→ 修 verify（flags / 多余重复规则 / configRevision；--allow-sid 必填且只收单用户 SID）→ H2b 20 轮（含 MISSING / MISMATCH / 撤读权限）→ H2a 20/20 带抓包；w35 并行补（pktmon）。
