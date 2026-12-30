# STATUS

- 刚完成：WSL2/Docker 可见性探测：宿主 ALE block 1.1.1.1 不挡容器（容器仍 301）；wfpctl 新增 forward-test（IPFORWARD_V4 dst block）也不挡容器且不误伤宿主；容器 --noproxy "*" 仍 301。已请示 Claude：数据不能归因，普通 WSL2 NAT 路径未覆盖，先不写 IPFORWARD 规则。
- 卡在哪：容器出网归因未定；真实 WSL2 NAT 路径未验证（SYSTEM 下 wsl.exe 不可用）；IPFORWARD 过滤器正向样本未验证。
- 下一步：Docker→26800 隔离测试；交互式计划任务以登录用户跑 WSL 三连测；视结果决定 IPFORWARD 或声明不支持 WSL2。
