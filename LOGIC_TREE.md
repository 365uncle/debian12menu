# 《脚本菜单层级与交互逻辑关系文档》

> **基准源码**：[debian12menu.sh](./debian12menu.sh)（`SCRIPT_VERSION="1.6.2"`）
> **快捷指令目标路径**：`SHORTCUT_PATH="/usr/local/bin/debian12"`
> **远程仓库地址**：`REPO_RAW_URL="https://raw.githubusercontent.com/365uncle/debian12menu/main/debian12menu.sh"`
> **文档原则**：100% 忠于源码原文，所有菜单项名称、编号、交互提示词、分支逻辑与核心执行命令均直接提取自当前脚本代码。

---

## 一、脚本启动入口与前置自举逻辑

脚本末尾（`debian12menu.sh` L2241-L2249）带 `source` 保护：仅当 `[[ -z "${BASH_SOURCE[0]:-}" || "${BASH_SOURCE[0]}" == "$0" ]]` 成立时（直接运行、`bash <(...)` 或管道运行）才调用 `main "$@"`；被 `source` 引入时不启动菜单。

`main "$@"` 按以下顺序执行 3 步：

### 1. 运行模式与命令行参数解析（`init_runtime_mode "$@"`，L63-L93）
- `--help` / `-h`：调用 `show_help` 打印帮助信息后 `exit 0`。
- `--version` / `-v`：打印 `debian12menu.sh v1.3.0` 后 `exit 0`。
- `--preview` / `-p`：强制设置 `PREVIEW_MODE=1`，打印：`【本地预览模式】已通过 --preview 参数启用纯菜单 UI 预览模式（仅模拟提示，不修改系统）。`
- 其他未知参数：打印 `提示：已忽略未知参数 '<参数>'（使用 --help 查看支持的参数）。` 并继续。
- **非 Linux 自动降级**：若未传 `--preview` 且 `uname -s` 结果不为 `Linux`，自动设 `PREVIEW_MODE=1`，打印：`【本地预览模式】检测到非 Linux 环境 (<os_name>)，已自动进入纯菜单 UI 预览模式。` 及 `所有各级菜单可正常交互跳转，点击具体功能仅打印模拟提示，不会修改本机系统。`

### 2. 快捷指令自动注册（`install_shortcut`，L589-L635）
- 若 `PREVIEW_MODE == 1` 或 `/usr/local/bin/debian12` 已存在且可执行（`-x`）：直接跳过返回。
- 若非 root（`EUID -ne 0`）：打印 `提示：当前非 root 用户，跳过自动注册快捷指令 /usr/local/bin/debian12。` 并继续进入菜单。
- **本地真实文件运行**（非 `/dev/fd/*` 且非 `/proc/*/fd/*`）：执行 `install -m 755 "$self_path" "/usr/local/bin/debian12"`；成功提示 `已自动注册快捷指令：后续在终端直接输入 debian12 即可呼出本菜单。`，失败提示 `警告：复制脚本至 /usr/local/bin/debian12 失败，不影响本次运行。`
- **远程进程替换运行**（如 `bash <(curl ...)`）：
  1. 若系统缺少 `curl`：打印 `检测到缺少 curl，正在自动补装以便注册快捷指令，请稍候...`，静默执行 `apt-get update -qq && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq curl`（失败则提示 `警告：自动补装 curl 失败，将尝试使用其他可用方式继续。`）。
  2. 调用 `download_script_to_temp`（`curl -fsSL` / 兜底 `wget -qO` + 校验非空、首行 `^#!/.*(bash|sh)`、`bash -n` 语法通过）后执行 `install -m 755 "$tmp_script" "/usr/local/bin/debian12"`；成功提示 `已从远程仓库自动注册快捷指令：后续直接输入 debian12 即可呼出本菜单。`，失败则提示跳过，不阻断进入主菜单。

### 3. 全局通用交互机制
- **安全读取输入（`read_menu_choice`，L31-L43）**：底层 `read -rp "$prompt" raw_input`，自动剔除 Windows `\r` 与首尾空白；遇 EOF 返回非 0（主菜单遇 EOF 执行 `exit 0`，子菜单遇 EOF 执行 `return 0`）。
- **预览模式拦截（`run_or_preview`，L96-L104）**：当 `PREVIEW_MODE == 1` 时，所有叶子功能不执行真实逻辑，仅打印 `【预览模式】模拟执行：<标签>（正式部署到 Debian 12 VPS 后将执行真实业务逻辑，当前不会修改本机系统）`。
- **暂停返回（`pause_and_continue`，L25-L28）**：输出空行并等待 `read -rp "按回车键继续..." _ || true`，之后重绘当前所在菜单。
- **远程脚本统一执行器（`run_remote_script`，L115-L156）**：`mktemp /tmp/debian12menu_remote.XXXXXX.sh` → 优先 `curl -fsSL "$url" -o "$tmp"` / 兜底 `wget -qO "$tmp" "$url"` → 非空校验 → `bash -n "$tmp"` 语法校验 → 独立子 Shell `( bash "$tmp" "$@" )` → `rm -f "$tmp"` 自动清理。

---

## 二、完整树状菜单层级与跳转关系

```text
脚本入口 main() -> init_runtime_mode() -> install_shortcut() -> main_menu()
│
├── 主菜单：Debian 12 VPS 运维管理菜单 (1.6.0)[ [预览模式]]
│   提示词：请输入选项 [0-5, 9]: 
│   无效输入：无效输入，请输入 0-5 或 9。  |  EOF：exit 0
│   │
│   ├── [输入 1] ──▶ 一级子菜单：1. 检测类 菜单 (menu_check)
│   │               提示词：请输入选项 [0-5]: 
│   │               无效输入：无效输入，请输入 0-5 之间的数字。  |  [输入 0 / EOF]：返回主菜单
│   │               ├── [输入 1] ──▶ 二级子菜单：1.1 IP质量、解锁 菜单 (check_ip_quality)
│   │               │                提示词：请输入选项 [0-2]: 
│   │               │                无效输入：无效输入，请输入 0-2 之间的数字。  |  [输入 0 / EOF]：返回检测类菜单
│   │               │                ├── [输入 1] ──▶ 1. IP质量体检脚本(IPv4、IPv6)  [执行后按回车返回本层]
│   │               │                └── [输入 2] ──▶ 2. iplense 检测 (IPv4)           [执行后按回车返回本层]
│   │               ├── [输入 2] ──▶ 2. 融合怪测试                   [执行后按回车返回检测类菜单]
│   │               ├── [输入 3] ──▶ 3. NQ 测试                      [执行后按回车返回检测类菜单]
│   │               ├── [输入 4] ──▶ 4. TQ 测试                      [执行后按回车返回检测类菜单]
│   │               └── [输入 5] ──▶ 5. 指定区域测速（默认北京）       [执行后按回车返回检测类菜单]
│   │
│   ├── [输入 2] ──▶ 一级子菜单：2. 配置类 菜单 (menu_config)
│   │               提示词：请输入选项 [0-5]: 
│   │               无效输入：无效输入，请输入 0-5 之间的数字。  |  [输入 0 / EOF]：返回主菜单
│   │               ├── [输入 1] ──▶ 1. 修改系统名称                     [执行后按回车返回配置类菜单]
│   │               ├── [输入 2] ──▶ 2. 安装常用依赖                     [执行后按回车返回配置类菜单]
│   │               ├── [输入 3] ──▶ 二级子菜单：2.3 SSH相关 菜单 (menu_config_ssh)
│   │               │                提示词：请输入选项 [0-4]: 
│   │               │                无效输入：无效输入，请输入 0-4 之间的数字。  |  [输入 0 / EOF]：返回配置类菜单（不额外暂停）
│   │               │                ├── [输入 1] ──▶ 1. 修改 SSH 端口                    [执行后按回车停留本层]
│   │               │                ├── [输入 2] ──▶ 2. 修改 SSH 登陆方式（密码/密钥）    [执行后按回车停留本层]
│   │               │                ├── [输入 3] ──▶ 3. 配置 SSH 登录白名单              [执行后按回车停留本层]
│   │               │                └── [输入 4] ──▶ 4. 查看 SSH配置                     [执行后按回车停留本层]
│   │               ├── [输入 4] ──▶ 4. 设定定时重启                     [执行后按回车返回配置类菜单]
│   │               └── [输入 5] ──▶ 5. 修改系统时区（CST, +8）          [执行后按回车返回配置类菜单]
│   │
│   ├── [输入 3] ──▶ 一级子菜单：3. 系统类 菜单 (menu_system)
│   │               提示词：请输入选项 [0-2]: 
│   │               无效输入：无效输入，请输入 0-2 之间的数字。  |  [输入 0 / EOF]：返回主菜单
│   │               ├── [输入 1] ──▶ 1. Debian 漏洞修补与系统升级               [执行后按回车返回系统类菜单]
│   │               └── [输入 2] ──▶ 2. 安装并配置 nftables 端口转发            [执行后按回车返回系统类菜单]
│   │
│   ├── [输入 4] ──▶ 一级子菜单：4. 常用软件类 菜单 (menu_software)
│   │               提示词：请输入选项 [0-7]: 
│   │               无效输入：无效输入，请输入 0-7 之间的数字。  |  [输入 0 / EOF]：返回主菜单
│   │               ├── [输入 1] ──▶ 1. Realm 转发                              [执行后按回车返回常用软件类菜单]
│   │               ├── [输入 2] ──▶ 2. Sing-box                                [执行后按回车返回常用软件类菜单]
│   │               ├── [输入 3] ──▶ 3. 3x-ui 安装                              [执行后按回车返回常用软件类菜单]
│   │               ├── [输入 4] ──▶ 4. 3x-ui 修改监听 IP                       [执行后按回车返回常用软件类菜单]
│   │               ├── [输入 5] ──▶ 5. IP 净化 - 中枢                          [执行后按回车返回常用软件类菜单]
│   │               ├── [输入 6] ──▶ 6. IP 净化 - 节点                          [执行后按回车返回常用软件类菜单]
│   │               └── [输入 7] ──▶ 二级子菜单：4.7 WireGuard 隧道配置助手 (software_wireguard)
│   │                                提示词：请输入选项 [0-6]: 
│   │                                无效输入：无效输入，请输入 0-6 之间的数字。  |  [输入 0 / EOF]：返回常用软件类菜单（不额外暂停）
│   │                                ├── [输入 1] ──▶ 1. 安装 WireGuard                                                              [执行后按回车返回本层]
│   │                                ├── [输入 2] ──▶ 2. 生成一对新的公钥/私钥                                                        [执行后按回车返回本层]
│   │                                ├── [输入 3] ──▶ 3. 交互式一键配置/更新                                                          [执行后按回车返回本层]
│   │                                ├── [输入 4] ──▶ 4. 启动 / 重载 / 设开机自启                                                     [执行后按回车返回本层]
│   │                                ├── [输入 5] ──▶ 5. 查看 WG配置(nano /etc/wireguard/wg0.conf)                                   [执行后按回车返回本层]
│   │                                └── [输入 6] ──▶ 6. 配置 nftables NAT 伪装 (客户端经中心节点可访问公网)                         [执行后按回车返回本层]
│   │
│   ├── [输入 5] ──▶ 一级子菜单：5. 快捷检查类 菜单 (menu_quick_check)
│   │               提示词：请输入选项 [0-1]: 
│   │               无效输入：无效输入，请输入 0 或 1。  |  [输入 0 / EOF]：返回主菜单
│   │               └── [输入 1] ──▶ 二级子菜单：5.1 tcpdump抓包 菜单 (quick_tcpdump_menu)
│   │                                提示词：请输入选项 [0-4]: 
│   │                                无效输入：无效输入，请输入 0-4 之间的数字。  |  [输入 0 / EOF]：返回快捷检查类菜单（不额外暂停）
│   │                                ├── [输入 1] ──▶ 1. 按端口抓包      [执行后按回车停留本层]
│   │                                ├── [输入 2] ──▶ 2. 按协议抓包      [执行后按回车停留本层]
│   │                                ├── [输入 3] ──▶ 3. 按源目地址抓包  [执行后按回车停留本层]
│   │                                └── [输入 4] ──▶ 4. 组合条件抓包    [执行后按回车停留本层]
│   │
│   ├── [输入 9] ──▶ 9. 更新本菜单脚本到最新版 (update_self)  [成功则 exec 重启自身；取消/失败/已是最新则按回车返回主菜单]
│   └── [输入 0] ──▶ 打印 "已退出 Debian 12 运维管理菜单。" 并 exit 0
```

---

## 三、全部最终功能节点交互与命令明细

### 【1. 检测类】

#### 节点 `1 -> 1 -> 1`：`1. IP质量体检脚本(IPv4、IPv6)`（`check_ip_quality_checkplace`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.1.1 IP质量体检脚本(IPv4、IPv6)" "https://Check.Place" -I`（内部下载至 `/tmp/debian12menu_remote.XXXXXX.sh` 校验后子 Shell 执行 `bash "$tmp" -I` 并清理）
- **执行结果反馈**：执行前打印 `[1.1.1] 正在运行 IP质量体检脚本(IPv4、IPv6)...`；下载/依赖/语法异常由 `run_remote_script` 输出红色报错；无快捷指令提醒；结束后调用 `pause_and_continue`（`按回车键继续...`）返回 `1.1 IP质量、解锁 菜单`。

#### 节点 `1 -> 1 -> 2`：`2. iplense 检测 (IPv4)`（`check_ip_quality_iplense`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.1.2 iplense 检测 (IPv4)" "https://iplense.cc/cli" -l zh -4`（子 Shell 执行 `bash "$tmp" -l zh -4` 并清理）
- **执行结果反馈**：执行前打印 `[1.1.2] 正在运行 iplense 检测 (IPv4)...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `1.1 IP质量、解锁 菜单`。

#### 节点 `1 -> 2`：`2. 融合怪测试`（`check_ecs`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.2 融合怪测试" "https://gitlab.com/spiritysdx/za/-/raw/main/ecs.sh"`（下载到 `/tmp` 临时文件子 Shell 执行并自动删除）
- **执行结果反馈**：执行前打印 `[1.2] 正在运行融合怪测试 (ecs.sh)...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `1. 检测类 菜单`。

#### 节点 `1 -> 3`：`3. NQ 测试`（`check_nq`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.3 NQ 测试" "https://run.NodeQuality.com"`
- **执行结果反馈**：执行前打印 `[1.3] 正在运行 NodeQuality (NQ) 测试...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `1. 检测类 菜单`。

#### 节点 `1 -> 4`：`4. TQ 测试`（`check_tq`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.4 TQ 测试" "https://raw.githubusercontent.com/ibsgss/TcpQuality/main/runTcpQuality.sh"`
- **执行结果反馈**：执行前打印 `[1.4] 正在运行 TcpQuality (TQ) 测试...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `1. 检测类 菜单`。

#### 节点 `1 -> 5`：`5. 指定区域测速（默认北京）`（`check_beijing_speed`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无额外交互输入。
- **核心执行动作/命令原文**：
  `run_remote_script "1.5 指定区域测速（默认北京）" "https://sq.yolo2.cc/run" -i`
- **执行结果反馈**：执行前打印 `[1.5] 正在运行指定区域测速（默认北京）...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `1. 检测类 菜单`。

---

### 【2. 配置类】

#### 节点 `2 -> 1`：`1. 修改系统名称`（`config_change_hostname`）
- **前置校验与用户交互**：
  1. 校验 root 权限（`require_root`）；先展示当前主机名：`[2.1] 当前系统名称 (Hostname): <当前主机名>`。
  2. 循环提示：`请输入新的系统名称 (仅限字母、数字、连字符 - 与点号 .，直接回车取消): `（直接回车或遇 EOF 打印 `已取消修改` 并返回；合法性校验仅允许 `a-zA-Z0-9.-`、无空格、无连续 `..`、不以 `-` 或 `.` 开头/结尾、总长 `<=253` 且每段 `<=63`）。
- **核心执行动作/命令原文**：
  - 优先执行 `hostnamectl set-hostname "$NEW_HOSTNAME"`（无 `hostnamectl` 时回退写 `/etc/hostname` 并执行 `hostname "$NEW_HOSTNAME"`）。
  - 先备份 `/etc/hosts.bak.<时间戳>`，再通过临时文件与 `awk` 同步更新 `/etc/hosts` 中的 `127.0.1.1` 行并自动去重其余重复 `127.0.1.1` 行（若不存在则追加，FQDN 自动附加短主机名），经状态码与非空校验通过后才写回，避免 `sudo` 报 `unable to resolve host`。
- **执行结果反馈**：成功打印 `系统名称已成功修改为: <NEW_HOSTNAME>（新开 SSH 会话或重新登录后命令行前缀即可生效）`；取消打印 `已取消修改`；结束后 `按回车键继续...` 返回 `2. 配置类 菜单`。

#### 节点 `2 -> 2`：`2. 安装常用依赖`（`config_install_deps`）
- **前置校验与用户交互**：校验 root 权限（`require_root`）；无交互输入。逐项对固定 12 个包（`curl wget bash sudo ca-certificates iperf3 tcpdump traceroute mtr-tiny nano tar cron`）执行 `dpkg-query -W -f='${Status}' "$pkg"` 严格判定 `install ok installed`，其中对 `curl`、`wget`、`bash` 额外追加 `command -v` 二进制存在校验，收集缺失项至 `missing_pkgs`。
- **核心执行动作/命令原文**：
  - 若 `missing_pkgs` 为空：不执行 `apt-get update`，直接返回。
  - 若存在缺失包：
    `apt-get update`
    `DEBIAN_FRONTEND=noninteractive apt-get install -y "${missing_pkgs[@]}"`
- **执行结果反馈**：检查阶段逐包打印 `[跳过] <pkg> 已安装，跳过` 或 `[缺失] <pkg> 未安装，加入待安装列表`；全部已装时打印 `所有常用依赖均已安装，跳过安装。`；安装后逐包复检并打印 `[OK] <pkg> 已安装`（`curl`/`wget`/`bash` 附带路径）、`[异常]` 或 `[失败]`；`apt-get` 失败时打印对应红色报错；结束后 `按回车键继续...` 返回 `2. 配置类 菜单`。

#### 节点 `2 -> 3 -> 1`：`1. 修改 SSH 端口`（`config_change_ssh_port`）
- **前置校验与用户交互**：
  1. 校验 root 权限、`command -v sshd` 及 `sshd -T 2>/dev/null | grep -i '^port ' | awk '{print $2}'` 读取当前生效端口。
  2. 提示：`请输入新的 SSH 端口号 [1-65535]（直接回车取消）: `（直接回车取消；校验 `^[1-9][0-9]*$` 且 `1..65535` 且不得与现有端口相同）。
  3. 端口占用预检：`ss -lnt 2>/dev/null | awk 'NR>1 {print $4}' | grep -qE "[:.]${new_port}\$"`（已被占用则报错中止，不修改任何配置）。
  4. 进入第一阶段前备份 `/etc/ssh/sshd_config` 与 `/etc/ssh/sshd_config.d` 并注册 `trap 'ssh_trap_rollback' INT TERM HUP`。
  5. 第二阶段提示：`新端口测试登录是否成功？[y/N]: `（遇 EOF 默认按 `N` 回滚）。
- **核心执行动作/命令原文**：
  - 第一阶段：清理主配置与 `.d/*.conf` 中旧 `Port` 并在全局区写入新旧全部 `Port` → `sshd -t` → `reload_or_restart_ssh_service`（优先 `systemctl reload ssh` / `sshd`，失败回退 `restart`）。
  - 第二阶段（输入 `y|Y`）：仅保留 `Port <new_port>` → `sshd -t` → `reload_or_restart_ssh_service` → 解除 `trap` 并清理备份目录。
  - 第二阶段（非 `y|Y` 或任一阶段校验/重载失败或中断信号）：`restore_ssh_configs "$backup_dir"` → `reload_or_restart_ssh_service` → 清理备份目录。
- **执行结果反馈**：第一阶段成功打印黄色醒目提示，要求不要关闭当前窗口并用新端口新开终端测试；收口成功打印 `SSH 端口修改完成！当前最终生效端口：` 及 `sshd -T | grep -i '^port '`；取消则打印 `已取消操作并回退至原端口。` 及原端口；结束后 `按回车键继续...` 停留返回 `2.3 SSH相关 菜单`。

#### 节点 `2 -> 3 -> 2`：`2. 修改 SSH 登陆方式（密码/密钥）`（`config_toggle_ssh_auth`）
- **前置校验与用户交互**：
  1. 校验 root 权限与 `sshd` 存在，打印当前 `sshd -T` 中的 `permitrootlogin`、`passwordauthentication`、`pubkeyauthentication`、`kbdinteractiveauthentication`。
  2. 列出子选项：`1. 切换为仅密钥登录（安全模式：先双开测试，确认后再关密码）`、`2. 仅开启密码登录（关闭密钥）`、`3. 同时开启密码 + 密钥登录`、`0. 返回上一级`，提示：`请输入选项 [0-3]: `（`0` 或 EOF 返回；其他值报无效输入）。
  3. **选 `1` 时**：若当前 `PermitRootLogin == yes`，提示将同步收紧为 `prohibit-password`（原为 `no` 则保持不放松）；并调用 `detect_ssh_authorized_keys` 追踪实际公钥（检查 `AuthenticationMethods` 预警 → 检查 `AuthorizedKeysCommand` / `TrustedUserCAKeys` → 展开 `AuthorizedKeysFile` 全部模板含 `%h`/`%u`/`%%` 与相对路径，特判 `none` → 追踪 `root`、`$SUDO_USER`、`logname`、`who am i` 及 `/etc/passwd` 本地可登录用户）：
     - 仅命中非核心用户时提示：`确认仍要继续关闭密码登录？输入 y/yes 继续，直接回车取消 [y/N]: `（不区分大小写）。
     - 未命中任何公钥时列出已查路径并提示：`确认强制继续请输入 y/yes，直接回车取消 [y/N]: `（不区分大小写）。
  4. **选 `2` 或 `3` 时**：若当前 `PermitRootLogin != yes`，提示：`是否一并将 PermitRootLogin 设为 yes 以允许 root 密码登录？[y/N]: `。
  5. 备份配置并注册 `trap 'ssh_trap_rollback' INT TERM HUP`。选 `1` 或 `2` 时进入两阶段流程，第二阶段提示：`新登录方式测试是否成功？[y/N]: `（遇 EOF 默认按 `N` 回滚）。
- **核心执行动作/命令原文**：
  - 选 `3`（单阶段）：`set_ssh_auth_options "yes" "yes"`（及可选 `set_ssh_root_login "yes"`）→ `sshd -t` → `reload_or_restart_ssh_service`。
  - 选 `1` / `2` 第一阶段：`set_ssh_auth_options "yes" "yes"`（若确认允许 root 密码登录则同步 `set_ssh_root_login "yes"`）→ `sshd -t` → `reload_or_restart_ssh_service`。
  - 选 `1` / `2` 第二阶段（`y|Y`）：按目标值执行 `set_ssh_auth_options`（及按需 `set_ssh_root_login`）→ `sshd -t` → `reload_or_restart_ssh_service`；非 `y|Y` 或失败/中断则完整还原配置并重载。
- **执行结果反馈**：第一阶段成功打印双开测试醒目提示；完成时打印 `设置成功！当前最终生效状态：` 或 `SSH 登录认证方式修改完成！当前最终生效状态：` 及 `sshd -T` 三项状态；取消时打印 `已取消操作并完全回退。` 及状态；结束后 `按回车键继续...` 停留返回 `2.3 SSH相关 菜单`。

#### 节点 `2 -> 3 -> 3`：`3. 配置 SSH 登录白名单`（`config_ssh_whitelist`）
- **前置校验与用户交互**：
  1. 校验 root 权限、`command -v sshd` 及 `/etc/ssh/sshd_config` 是否包含 `Include /etc/ssh/sshd_config.d/*.conf`（缺失则报错中止，防止白名单静默不生效）。
  2. 自动提取并展示当前连接来源 IP（`$SSH_CONNECTION` 第一列）与本机 `wg0` 接口 `/24` 参考网段；扫描 `/etc/ssh/` 下其他配置文件中已有的 `AllowUsers`/`DenyUsers`/`Match` 规则并提醒。
  3. 若 `/etc/ssh/sshd_config.d/99-whitelist.conf` 已存在，打印当前生效内容并提供：`1. 重新配置白名单`、`2. 追加白名单条目`（自动加载已有分类与规则合并去重）、`3. 清空/关闭白名单限制`、`0. 返回`，提示：`请输入选项 [0-3]: `。
  4. **循环录入白名单条目**：
     - 选择添加方式：`1. 一键添加WG网段、当前连接SSH地址`、`2. 添加单IP地址`、`3. 添加自定义网段`、`0. 取消返回`（已有暂存条目时动态显示 `0. 结束添加并预览保存`），提示：`请输入选项 [0-3]: `。
     - **方式 `1`（仅此项自动读取系统环境默认值 `DEFAULT_WG_CIDR` 与 `CURRENT_CLIENT_IP`）**：
       - 第一步：输入登录用户名（默认 `root`）→ 确认 WG 网段（检测到则回车默认 `${DEFAULT_WG_CIDR}`、输入 `s`/`-` 可跳过，未检测到则允许回车跳过）→ 可选备注 → 归入 `# 1. WG内网网段`。
       - 第二步：确认当前 SSH 连接单 IP（检测到则回车默认 `${CURRENT_CLIENT_IP}`、输入 `s`/`-` 可跳过，未检测到则允许回车跳过）→ 可选备注 → 归入 `# 2. 单IP地址`。
       - 询问 `是否继续添加其他白名单规则？(y/n): `。
     - **方式 `2`（纯手动单 IP，不读取任何默认值、必填）**：用户名（默认 `root`）→ `请输入允许的单个 IPv4/IPv6 地址（如 1.1.1.1）: ` → 可选备注 → 归入 `单IP地址` → `是否继续添加下一条白名单规则？(y/n): `。
     - **方式 `3`（纯手动自定义网段，不读取任何默认值、必填）**：用户名（默认 `root`）→ `请输入允许的 CIDR 网段（如 1.1.1.0/24）: ` → 可选备注 → 归入 `自定义网段` → `是否继续添加下一条白名单规则？(y/n): `。
  5. 汇总展示即将生成的 `/etc/ssh/sshd_config.d/99-whitelist.conf` 多行分段注释预览，若当前来源 IP 未显式出现在单 IP 条目中则额外预警。
  6. 备份原白名单并注册 `INT TERM HUP` 信号回滚钩子 `_ssh_wl_trap_rollback`，生效后提示 `请保持当前窗口不要关闭，立即新开终端窗口分别测试白名单内 IP 的登录连通性！` 并询问：`新窗口是否可登陆？(y/n): `。
- **核心执行动作/命令原文**：
  - 写入独立子配置文件：`install -m 644 "$tmp_wl" /etc/ssh/sshd_config.d/99-whitelist.conf`（首行注释后以 `Match all` 强制回到全局上下文，不修改主配置文件）。
  - 语法预检：`sshd -t`（失败则立即回滚/删除 `99-whitelist.conf`，绝不重载服务）。
  - 平滑重载：`reload_or_restart_ssh_service`（优先 `systemctl reload ssh`，保持当前会话不断开）。
  - 若 `新窗口是否可登陆？(y/n): ` 输入非 `y`/`Y`（含 `n`、直接回车、EOF 或中断信号）：立即删除/还原 `99-whitelist.conf` 并重新执行 `reload_or_restart_ssh_service`。
- **执行结果反馈**：确认 `y`/`Y` 打印 `SSH 登录白名单已确认保存并生效 (/etc/ssh/sshd_config.d/99-whitelist.conf)！`；未确认或中断则打印 `已自动撤销白名单恢复原状。`；结束后统一 `按回车键继续...` 停留返回 `2.3 SSH相关 菜单`。

#### 节点 `2 -> 3 -> 4`：`4. 查看 SSH配置`（`config_ssh_view_status`）
- **前置校验与用户交互**：校验 root 权限与 `command -v sshd`；无需复杂交互，直接读取并格式化展示。
- **核心执行动作/命令原文**：
  - 通过 `sshd -T` 提取实时生效的 `port`、`listenaddress`、`pubkeyauthentication`、`passwordauthentication`、`kbdinteractiveauthentication`、`permitrootlogin`。
  - 检查 `/etc/ssh/sshd_config.d/99-whitelist.conf` 及 `/etc/ssh/` 下其他 `.conf` 文件的 `AllowUsers` / `DenyUsers` 规则。
- **执行结果反馈**：分 3 块展示监听端口与地址、综合判定的登陆方式（仅密钥 / 仅密码 / 混合登录 + 实际参数值）、以及子配置 `Include` 启用状态与白名单完整内容（无配置时提示 `未配置 SSH IP 白名单（当前允许所有来源 IP 访问）`）；结束后 `按回车键继续...` 停留返回 `2.3 SSH相关 菜单`。

#### 节点 `2 -> 4`：`4. 设定定时重启`（`config_scheduled_reboot`）
- **前置校验与用户交互**：
  1. 校验 root 权限与 `/etc/crontab` 文件是否存在。
  2. 显示内部操作菜单：`1. 设置定时重启（每日 / 每周 / 每月）`、`2. 查看当前定时重启任务`、`3. 清除定时重启任务`、`0. 返回上一级`，提示：`请输入选项 [0-3]: `。
  3. **选 `1` 时**：
     - 显示周期选择：`1. 每日定时重启`、`2. 每周定时重启`、`3. 每月定时重启`、`0. 取消返回`，提示：`请输入周期选项 [0-3]: `。
     - 选周重启时提示：`请输入星期 [0-7]: `（校验 `^[0-7]$`，`7` 归一化为 `0` 周日）。
     - 选月重启时提示：`请输入每月几号重启 [1-31]: `（校验 `1~31` 纯数字，`>=29` 输出小月跳过提示）。
     - 时刻提示：`请输入北京时间重启时刻（HH:MM，例如 04:30）: `（校验 24 小时制 `00:00 ~ 23:59`）。
     - 参数全部通过后通过 `get_current_timezone` 检查时区；若非 `Asia/Shanghai`，提示全局影响并询问：`是否立即将系统时区切换为北京时间 (Asia/Shanghai)？默认回车切换，输入 n 保留当前时区 [Y/n]: `（空回车/`y`/`yes` 联动调用 `config_set_timezone`；其他输入保留当前系统时区）。
- **核心执行动作/命令原文**：
  - 选 `1`：先 `grep -vF "# debian12menu-auto-reboot" /etc/crontab` 清理旧记录，再追加 `<分> <时> <日> * <周> root <reboot路径> # debian12menu-auto-reboot` 覆写 `/etc/crontab`，并执行 `systemctl enable --now cron`。
  - 选 `2`：`grep -F "# debian12menu-auto-reboot" /etc/crontab` 并打印当前系统时间。
  - 选 `3`：`grep -vF "# debian12menu-auto-reboot" /etc/crontab` 过滤写回 `/etc/crontab`。
- **执行结果反馈**：设置成功打印 `已设置 <周期> <HH:MM>（<时区说明>）自动重启（旧标记任务已自动清理）。` 及完整 `写入规则：...`；查看/清除分别打印任务行、未设置提示或清除成功提示；结束后 `按回车键继续...` 返回 `2. 配置类 菜单`。

#### 节点 `2 -> 5`：`5. 修改系统时区（CST, +8）`（`config_set_timezone`）
- **前置校验与用户交互**：校验 root 权限；无交互输入。优先调用 `get_current_timezone` 读取 `/etc/localtime` 实际指向（无软链时回退 `timedatectl show -p Timezone --value` 仅作展示）；若 `/etc/localtime` 已指向 `Asia/Shanghai` 且 `/etc/timezone` 无冲突，直接提示跳过返回 `0`。
- **核心执行动作/命令原文**：
  - 若 `/usr/share/zoneinfo/Asia/Shanghai` 缺失：`apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install --reinstall -y tzdata`（并再次断言文件存在）。
  - 优先执行：`timedatectl set-timezone Asia/Shanghai`
  - 无 systemd 兜底：`ln -snf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime` 及 `echo "Asia/Shanghai" > /etc/timezone`
  - 复验：`readlink -f /etc/localtime` 必须等于 `/usr/share/zoneinfo/Asia/Shanghai`。
  - 联动重启：若 `systemctl is-active --quiet cron` 成立，执行 `systemctl restart cron`。
- **执行结果反馈**：无需修改时打印 `当前系统时区已是北京时间 (Asia/Shanghai)，无需修改。`；修改成功打印 `系统时区已成功修改为北京时间 (Asia/Shanghai)！`、`当前最新时间：...` 及 `LC_ALL=C timedatectl status | grep -iE 'Local time|Time zone'`；失败打印红色错误；结束后 `按回车键继续...` 返回 `2. 配置类 菜单`。

---

### 【3. 系统类】

#### 节点 `3 -> 1`：`1. Debian 漏洞修补与系统升级`（`system_patch_and_upgrade`）
- **前置校验与用户交互**：校验 root 权限；升级完成后弹出重启确认：`是否立即重启服务器？[y/N]: `（遇 EOF 默认 `N`）。
- **核心执行动作/命令原文**：
  `apt-get update`
  `DEBIAN_FRONTEND=noninteractive apt-get full-upgrade -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold"`
  `DEBIAN_FRONTEND=noninteractive apt-get autoremove -y`
  若用户确认 `y|Y`：执行 `reboot`。
- **执行结果反馈**：升级完成后输出黄色提示 `【提示】系统与内核补丁更新完成，建议立即重启以使新内核生效。`；选 `y|Y` 打印 `正在重启服务器...` 并重启，否则打印 `已暂缓重启，返回菜单。请稍后择机手动重启。`，随后 `按回车键继续...` 返回 `3. 系统类 菜单`。

#### 节点 `3 -> 2`：`2. 安装并配置 nftables 端口转发`（`system_nftables_forward`）
- **前置校验与用户交互**：
  1. 校验 root 权限；先自动安装并启用 `nftables`。
  2. 提示 1：`请输入入站跳跃端口范围（格式如 60000-65000，直接回车取消）: `（校验 `起始-结束`，`1..65535` 且 `起始 < 结束`）。
  3. 提示 2：`请输入本地监听目标端口（格式如 1443）: `（校验 `1..65535` 纯数字）。
  4. 提示 3：`请输入需要绑定的目标公网 IPv4 地址（直接回车则默认对本机所有 IP 生效）: `（留空生成双栈通用规则；非空则通过 `is_valid_ipv4` 严格校验）。
- **核心执行动作/命令原文**：
  - 安装与自启：`apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y nftables` 与 `systemctl enable --now nftables`
  - 写入 `/etc/nftables.d/hy2_nat.nft`（幂等重建 `table inet hy2_nat`，规则为 `udp dport <起>-<止> counter redirect to :<目标端口>` 或 `ip daddr <IP> udp dport <起>-<止> counter redirect to :<目标端口>`）
  - 调用 `ensure_nftables_main_conf` 确保 `/etc/nftables.conf` 含 `#!/usr/sbin/nft -f` 与 `include "/etc/nftables.d/*.nft"` 及开机自启
  - 语法预检并生效：`nft -c -f /etc/nftables.conf` → `nft -f /etc/nftables.conf` → `nft list table inet hy2_nat`
- **执行结果反馈**：任一校验或应用失败输出红色报错并返回；成功打印 `nftables 端口转发配置成功并已立即生效！当前 table inet hy2_nat 规则如下：` 及完整规则列表；结束后 `按回车键继续...` 返回 `3. 系统类 菜单`。

---

### 【4. 常用软件类】

#### 节点 `4 -> 1`：`1. Realm 转发`（`software_realm`）
- **前置校验与用户交互**：校验 root 权限；无本脚本前置交互（后续交互由原厂脚本接管）。
- **核心执行动作/命令原文**：
  `run_remote_script "4.1 Realm 转发" "https://raw.githubusercontent.com/zywe03/realm-xwPF/main/xwPF.sh" install`
- **执行结果反馈**：执行成功后打印黄色醒目快捷指令提醒：`【提示】Realm 安装/操作已结束。后续可直接在终端输入 pf 呼出 Realm 管理菜单。`；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 2`：`2. Sing-box`（`software_singbox`）
- **前置校验与用户交互**：校验 root 权限；无本脚本前置交互。
- **核心执行动作/命令原文**：
  `run_remote_script "4.2 Sing-box" "https://raw.githubusercontent.com/SpeedupMaster/sing-box/main/sing-box.sh"`
- **执行结果反馈**：执行成功后打印黄色醒目快捷指令提醒：`【提示】Sing-box 操作已结束。后续可直接在终端输入 singbox 呼出 Sing-box 管理菜单。`；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 3`：`3. 3x-ui 安装`（`software_3xui_install`）
- **前置校验与用户交互**：校验 root 权限；无本脚本前置交互。
- **核心执行动作/命令原文**：
  `run_remote_script "4.3 3x-ui 安装" "https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh" v3.10.2`
- **执行结果反馈**：执行成功后打印黄色醒目快捷指令提醒：`【提示】3x-ui 安装/操作已结束。后续可直接在终端输入 x-ui 呼出 3x-ui 面板管理菜单。`；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 4`：`4. 3x-ui 修改监听 IP`（`software_3xui_listen_ip`）
- **前置校验与用户交互**：
  1. 校验 root 权限及 `/usr/local/x-ui/x-ui` 可执行文件存在（不存在则报错提示先执行 `[4.3 3x-ui 安装]`）。
  2. 提示：`1 = 设置指定监听 IP, 2 = 清除监听 IP (恢复 0.0.0.0), 0 = 取消返回: `（非 `1`/`2` 均取消返回）。
  3. 选 `1` 时提示：`请输入要绑定的 IPv4 监听地址: `（使用 `is_valid_ipv4` 校验）。
- **核心执行动作/命令原文**：
  - 选 `1`：`/usr/local/x-ui/x-ui setting -listenIP "$ip"`
  - 选 `2`：`/usr/local/x-ui/x-ui setting -listenIP 0.0.0.0`
  - 生效与状态检查：`systemctl restart x-ui` → `/usr/local/x-ui/x-ui setting -show true` 及 `systemctl is-active x-ui`
- **执行结果反馈**：设置并重启成功打印 `x-ui 服务已重启，当前配置与运行状态：` 及面板设置与服务状态；失败输出红色报错；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 5`：`5. IP 净化 - 中枢`（`software_ip_purify_hub`）
- **前置校验与用户交互**：校验 root 权限；无本脚本前置交互。
- **核心执行动作/命令原文**：
  `run_remote_script "4.5 IP 净化 - 中枢" "https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/master/install_master.sh"`
- **执行结果反馈**：执行前打印 `[4.5] 正在调用 IP-Sentinel 中枢安装脚本...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 6`：`6. IP 净化 - 节点`（`software_ip_purify_node`）
- **前置校验与用户交互**：校验 root 权限；无本脚本前置交互。
- **核心执行动作/命令原文**：
  `run_remote_script "4.6 IP 净化 - 节点" "https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/install.sh"`
- **执行结果反馈**：执行前打印 `[4.6] 正在调用 IP-Sentinel 节点安装脚本...`；异常由 `run_remote_script` 报错；无快捷指令提醒；结束后 `按回车键继续...` 返回 `4. 常用软件类 菜单`。

#### 节点 `4 -> 7 -> 1`：`1. 安装 WireGuard`（`wg_install_pkg`）
- **前置校验与用户交互**：校验 root 权限；无交互输入。
- **核心执行动作/命令原文**：
  `apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y wireguard wireguard-tools`
  安装后执行 `command -v wg` 与 `wg --version` 校验。
- **执行结果反馈**：成功打印 `WireGuard 安装成功：<路径> (<版本>)`；失败打印红色错误；结束后 `按回车键继续...` 返回 `4.7 WireGuard 隧道配置助手`。

#### 节点 `4 -> 7 -> 2`：`2. 生成一对新的公钥/私钥`（`wg_generate_keypair`）
- **前置校验与用户交互**：校验 `command -v wg`（未安装则报错提示先选 `[1. 安装 WireGuard]`）；无交互输入。
- **核心执行动作/命令原文**：
  `priv_key="$(wg genkey)"` 与 `pub_key="$(printf '%s' "$priv_key" | wg pubkey)"`
- **执行结果反馈**：成功分行带中文标签打印 `私钥 (PrivateKey - 填进本机配置): <私钥>` 与 `公钥 (PublicKey  - 发给对端配置): <公钥>`；结束后 `按回车键继续...` 返回 `4.7 WireGuard 隧道配置助手`。

#### 节点 `4 -> 7 -> 3`：`3. 交互式一键配置/更新`（`wg_configure_wg0`）
- **前置校验与用户交互**：
  1. 校验 root 权限与 `command -v wg`。
  2. 配置方式选择（`请选择 WireGuard 配置方式：`）：
     - `1. 末节客户端节点 (含 Endpoint 与 PersistentKeepalive = 25)`
     - `2. 中心服务端节点 (完整配置：自动开启并持久化 net.ipv4.ip_forward=1)`
     - `3. 中心服务端节点（手动增加 peer 末节）` → 转入 `wg_peer_add`
     - `4. 中心服务端节点（删除指定 peer 末节）` → 转入 `wg_peer_del`
     - `0. 取消返回`
     提示：`请输入选项 [0-4]: `（非法输入报错并取消）。
  3. **方式 `1`（末节客户端节点）与方式 `2`（中心服务端完整配置）公共前 3 步**：
     - 本机私钥：`请输入本机私钥 PrivateKey（直接回车将自动生成一对新密钥）: `（留空自动生成并带标签打印；非空校验 44 位 Base64）。
     - 监听端口：`请输入本机 WireGuard 监听端口（如 56666）: `（不可留空，`1~65535`）。
     - 内网地址：末节提示 `请输入本机 WG 内网地址 Address（如 10.1.1.2/32）: `，中心提示 `请输入本机 WG 内网地址 Address（如 10.1.1.1/24）: `（`is_valid_ipv4_cidr` 严格校验）。
  4. **方式 `1`（末节客户端单 Peer，与中心分支统一为“描述优先”）**：
     - 对端描述：`请输入对端 描述（如 某某中心 或 某某末节，回车默认 peer）：`（留空默认 `peer`，自动过滤 `\t\r\n`）。
     - 对端公钥：`请输入 <PEER_DESC> 的公钥 (PublicKey): `（44 位 Base64）。
     - 允许网段（基于本端 `Address` 前三位自动推导默认 `/24` 网段）：`请输入 <PEER_DESC> 的所属 WG 网段 AllowedIPs（回车默认 <前三位>.0/24）：`（回车默认；手输用 `is_valid_wg_allowed_ips` 校验）。
     - 对端公网：`请输入 <PEER_DESC> 的公网IP及端口 Endpoint (如 1.2.3.4:56666): `（端口 `1~65535`）。
  5. **方式 `2`（中心服务端多末节循环录入）**：
     - 循环录入 `1~N` 个末节 Peer（先输入描述 `PEER_LABEL`，再动态代入后续提示语）：
       - `请输入该末节描述（如 某地末节，回车默认 末节<序号>）: `（留空默认 `末节1`、`末节2`...，自动过滤制表符与换行）。
       - `请输入新增末节 <PEER_LABEL> 的公钥 (PublicKey): `（44 位 Base64 + 防重复）。
       - `请输入新增末节 <PEER_LABEL> 的WG内网地址 AllowedIPs（如 10.1.1.2/32）: `（**强制手输无默认值**，`is_valid_wg_allowed_ips` 校验 + 宽掩码 `_wg_allowed_has_wide_prefix` 黄色提示并 `[y/N]` 二次确认 + 防重复）。
       - `是否继续添加其他末节节点？[y/N]: `（`y`/`yes` 继续，其余结束录入）。
  6. **方式 `3`（手动增加 peer 末节，`wg_peer_add`）**：
     - 校验 `/etc/wireguard/wg0.conf` 存在且标注为中心节点（`^#[[:space:]]*本机为.*中心`），否则报错引导至第 2 项。
     - 调用 `wg_collect_peers` 读取既有公钥与 `AllowedIPs` 集合，按与方式 `2` 相同的“先描述 `PEER_LABEL` → 再动态提示公钥 → 再动态提示 `AllowedIPs`”顺序循环录入新末节（防与既有及本次重复），将新 Peer 块（含 `#-----------对端 <PEER_LABEL> 配置-----------` 头注释）精准插入至 NAT 注释块之前，写入前自检 `[Peer]` 总数一致。
  7. **方式 `4`（删除指定 peer 末节，`wg_peer_del`）**：
     - 同前置校验；调用 `wg_collect_peers` 按顺序列出 `当前末节 Peer 列表：`（`编号. 备注_AllowedIPs`、`0. 取消`），循环提示 `请输入要删除的末节编号 [0-N]: `；确认后整块删除头注释 + `[Peer]`（保留其他 Peer 与 NAT 注释块），写入前自检剩余条数一致。
- **核心执行动作/命令原文**：
  - 方式 `1`：先 `.bak` 备份再写入单 Peer 配置与 `emit_wg_nat_comment_block`，`chmod 600`。
  - 方式 `2`：静默 `.bak` 备份，按数组批量写入 N 条 `[Peer]` 与 `emit_wg_nat_comment_block`，`chmod 600`；写入 `net.ipv4.ip_forward=1` 至 `/etc/sysctl.d/99-wireguard.conf` 并执行 `sysctl -p /etc/sysctl.d/99-wireguard.conf`。
  - 方式 `3` / `4`：通过 `wg_rewrite_conf` 静默 `.bak` 备份、原子写回、设置 `chmod 600` 并静默调用 `sync_wg_nat_comment_block` 保持 NAT 注释块同步（不自动触发 `wg syncconf` 或重启网卡）。
- **执行结果反馈**：
  - 方式 `1`：输出配置文件生成及 `600` 权限确认。
  - 方式 `2`：输出 IPv4 转发持久化状态及 `中心节点及 N 条末节peer 已配置完成`（不输出备份路径），提示如需公网访问可走第 6 项。
  - 方式 `3`：输出 `已添加 N 条末节 Peer，当前共 M 条`，提示执行第 4 项生效。
  - 方式 `4`：输出 `已删除 1 条末节 Peer（<备注>_<AllowedIPs>），当前剩余 M 条`，提示执行第 4 项生效。
  - 结束后统一触发 `按回车键继续...` 直接返回 `4.7 WireGuard 隧道配置助手`（不在 4.7.3 内部循环停留）。

#### 节点 `4 -> 7 -> 4`：`4. 启动 / 重载 / 设开机自启`（`wg_manage_service`）
- **前置校验与用户交互**：
  1. 校验 root 权限与 `/etc/wireguard/wg0.conf` 文件存在。
  2. 通过 `ip link show wg0` 检测网卡状态：若已启动，提示：`1. 无中断热重载 Peer (wg syncconf)`、`2. 完全重启网卡 (wg-quick down/up)`、`0. 跳过重载，仅确认开机自启与状态`，输入提示：`请输入选项 [0-2]: `；若未启动则直接拉起。
- **核心执行动作/命令原文**：
  - 已启动选 `1`：`wg syncconf wg0 <(wg-quick strip wg0)`
  - 已启动选 `2`：`wg-quick down wg0 && wg-quick up wg0`
  - 未启动：`wg-quick up wg0`
  - 开机自启与状态展示：`systemctl enable wg-quick@wg0` → `wg show`
- **执行结果反馈**：输出重载/启动结果、开机自启设置状态以及 `wg show` 实时隧道详情；结束后 `按回车键继续...` 返回 `4.7 WireGuard 隧道配置助手`。

#### 节点 `4 -> 7 -> 5`：`5. 查看 WG配置(nano /etc/wireguard/wg0.conf)`（`wg_view_config`）
- **前置校验与用户交互**：校验 root 权限、`/etc/wireguard/wg0.conf` 是否存在及 `command -v nano` 是否已安装；编辑前自动记录临时快照。
- **核心执行动作/命令原文**：`nano /etc/wireguard/wg0.conf`；退出后若内容有变更则保留带时间戳 `.bak` 备份（权限 `600`）并执行 `wg-quick strip wg0` 做语法校验。
- **执行结果反馈**：文件或 `nano` 缺失时输出红色错误提示；若文件已修改则输出备份路径、语法校验结果并提示执行第 4 项使修改生效；结束后触发 `按回车键继续...` 返回 `4.7 WireGuard 隧道配置助手`。

#### 节点 `4 -> 7 -> 6`：`6. 配置 nftables NAT 伪装 (客户端经中心节点可访问公网)`（`wg_configure_nat`）
- **前置校验与用户交互**（状态自适应“开启 / 删除”双向开关）：
  1. 校验 root 权限；检测 `command -v nft` 是否可用（仅在操作内核表或进入添加分支时要求存在，无 `nft` 时仍允许清理残留文件与注释）。
  2. 综合检测专属持久化文件 `/etc/nftables.d/wg_nat.nft`、内核表 `nft list table inet wg_nat` 及 `/etc/wireguard/wg0.conf` 中的 `#---已配置nftables NAT 伪装` 标记：
     - **情况 B1（仅残留 `wg0.conf` 注释、无实际规则与文件）**：提示 `检测到 /etc/wireguard/wg0.conf 残留已配置 NAT 注释（当前无实际 nftables NAT 规则），是否清理注释后重新配置？[y/N]: `（确认后自动清理注释并继续走情况 A）。
     - **情况 B2（检测到存在实际规则文件或内核表）**：提示 `检测到当前已配置 nftables NAT 伪装，是否删除？[y/N]: `（输入 `y`/`yes` 执行清理，其余取消）。
     - **情况 A（检测到未配置）**：
       - 若 `/etc/wireguard/wg0.conf` 存在且标注为末节节点（`^#[[:space:]]*本机为.*末节`），提示并询问：`是否仍要继续配置 NAT 伪装？[y/N]: `。
       - 优先从 `wg0.conf` 本端 `Address` 推导默认 `/24` 网段（否则默认 `10.1.1.0/24`），循环提示：`请输入需要做 NAT 伪装的 WG 内网网段（默认 <网段>）: `（留空采用默认值，`is_valid_ipv4_cidr` 严格校验）。
- **核心执行动作/命令原文**：
  - **情况 B（精准删除，零影响其他 nftables 规则）**：
    - 仅执行 `rm -f /etc/nftables.d/wg_nat.nft`（不触碰目录内其他 `.nft` 文件及 `/etc/nftables.conf`）。
    - 仅在 `nft list table inet wg_nat` 存在时执行 `nft delete table inet wg_nat`（严禁 `nft flush ruleset` 或重启清空其他业务表）。
    - 若 `/etc/wireguard/wg0.conf` 存在，调用 `sync_wg_nat_comment_block` 安全将底部 NAT 注释块恢复为 `#---未配置 nftables NAT 伪装---` / `#无` / `#---NAT END---`（保留其余全部配置与 `600` 权限）。
  - **情况 A（开启并持久化，精准加载单表）**：
    - 若 `net.ipv4.ip_forward != 1`，自动写入 `/etc/sysctl.d/99-wireguard.conf` 并执行 `sysctl -p /etc/sysctl.d/99-wireguard.conf`。
    - 写入 `/etc/nftables.d/wg_nat.nft`（幂等重建 `table inet wg_nat` 与 `oifname != "wg0" ip saddr ${wg_subnet} masquerade`）。
    - 调用 `ensure_nftables_main_conf` 后，仅通过 `nft -c -f /etc/nftables.d/wg_nat.nft && nft -f /etc/nftables.d/wg_nat.nft` 精准加载专属表（不执行全量 `flush ruleset`，并对 `/etc/nftables.conf` 做只读语法检查 `nft -c -f /etc/nftables.conf`）。
    - 若 `/etc/wireguard/wg0.conf` 存在，调用 `sync_wg_nat_comment_block` 安全同步为 `#---已配置nftables NAT 伪装，末节节点可通过本机访问公网---` + 逐行 `#` 注释规则 + `#---NAT END---`（保留用户后续追加的 `[Peer]` 等全部配置，权限 `600`）。
- **执行结果反馈**：删除分支输出 `已成功删除 nftables NAT 伪装`；添加分支输出 NAT 配置持久化成功信息及 `wg0.conf` 注释块同步结果（或失败回滚报错）；结束后 `按回车键继续...` 返回 `4.7 WireGuard 隧道配置助手`。

---

### 【5. 快捷检查类】

> **前置自检（进入 `5.1 tcpdump抓包 菜单` 时自动执行）**：非预览模式下校验 root 权限并检查 `command -v tcpdump`，未安装则自动执行 `apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y tcpdump`，已安装直接跳过。
> **通用交互（`5.1.1`~`5.1.4` 共用）**：调用 `_tcpdump_select_iface` 列出可用网卡并默认回车选 `any`；构造完整 BPF 参数数组后调用 `_tcpdump_run_preview_and_exec` 打印完整 `tcpdump -nn -i <网卡> ...` 命令预览并询问 `确认开始抓包？直接回车开始，输入 n 取消 [Y/n]: `；抓包期间隔离 `SIGINT`（按 `Ctrl+C` 仅停止抓包不退出脚本），结束后 `按回车键继续...` 停留返回 `5.1 tcpdump抓包 菜单`。

#### 节点 `5 -> 1 -> 1`：`1. 按端口抓包`（`tcpdump_by_port`）
- **前置校验与用户交互**：选网卡 → 输入端口（支持单端口 `8622` 或逗号多端口 `80,443`，`_tcpdump_validate_ports` 校验 `1~65535`）→ 选方向（`1. 双向`默认 / `2. 仅源端口` / `3. 仅目的端口`）。
- **核心执行动作/命令原文**：`tcpdump -nn -i <网卡> [src|dst] port <端口>`（多端口自动拼接 `( [src|dst] port p1 or [src|dst] port p2 )`）。
- **执行结果反馈**：预览确认后执行抓包，`Ctrl+C` 停止并 `按回车键继续...` 返回 `5.1 tcpdump抓包 菜单`。

#### 节点 `5 -> 1 -> 2`：`2. 按协议抓包`（`tcpdump_by_proto`）
- **前置校验与用户交互**：选网卡 → 快捷选择 `1. TCP`、`2. UDP`、`3. ICMP`（兼容 `icmp or icmp6`）、`4. 自定义协议名`（校验 `^[A-Za-z0-9-]+$`）、`0. 取消返回`。
- **核心执行动作/命令原文**：`tcpdump -nn -i <网卡> <协议表达式>`。
- **执行结果反馈**：预览确认后执行抓包，`Ctrl+C` 停止并 `按回车键继续...` 返回 `5.1 tcpdump抓包 菜单`。

#### 节点 `5 -> 1 -> 3`：`3. 按源目地址抓包`（`tcpdump_by_addr`）
- **前置校验与用户交互**：选网卡 → 输入目标 IP 或 CIDR 网段（`is_valid_ssh_wl_target` 校验 IPv4/IPv6/CIDR）→ 选方向（`1. 双向`默认 / `2. 仅源地址 src` / `3. 仅目的地址 dst`）。
- **核心执行动作/命令原文**：`tcpdump -nn -i <网卡> [src|dst] <host|net> <地址或网段>`。
- **执行结果反馈**：预览确认后执行抓包，`Ctrl+C` 停止并 `按回车键继续...` 返回 `5.1 tcpdump抓包 菜单`。

#### 节点 `5 -> 1 -> 4`：`4. 组合条件抓包`（`tcpdump_by_combo`）
- **前置校验与用户交互**：选网卡 → 依次引导 3 项条件（每项支持直接回车或空格跳过代表 `any`）：
  1. 协议类型（如 `tcp`/`udp`/`icmp`）
  2. 来源或目的 IP / 网段
  3. 端口号（单端口或逗号多端口）
  若 3 项全跳过，提示 `未设置过滤条件，将抓取所选网卡全部流量` 并询问 `是否继续抓取全部流量？[y/N]: `。
- **核心执行动作/命令原文**：各非空条件以 `and` 拼接为 `tcpdump -nn -i <网卡> <组合表达式>`。
- **执行结果反馈**：预览确认后执行抓包，`Ctrl+C` 停止并 `按回车键继续...` 返回 `5.1 tcpdump抓包 菜单`。

---

### 【主菜单独立功能】

#### 节点 `9`：`9. 更新本菜单脚本到最新版`（`update_self`）
- **前置校验与用户交互**：
  1. 校验 root 权限；调用 `download_script_to_temp` 拉取并校验 `$REPO_RAW_URL`（非占位符、`curl -fsSL`/`wget`、首行 shebang、`bash -n` 语法）。
  2. 提取远程 `SCRIPT_VERSION`：若无法解析则报错中止；若等于当前版本则提示已是最新并返回 `0`；若 `sort -V` 判定远程版本低于当前版本则提示跳过以防降级并返回 `0`。
  3. 仅当远程版本更高时，展示版本变化并提示：`确认覆盖更新并重启菜单？[y/N]: `（遇 EOF 默认 `N`）。
- **核心执行动作/命令原文**：
  - 备份旧版：`cp -a /usr/local/bin/debian12 /usr/local/bin/debian12.bak`
  - 覆盖安装并重启：`install -m 755 "$tmp_script" /usr/local/bin/debian12` → `exec /usr/local/bin/debian12`
- **执行结果反馈**：成功则打印 `脚本已更新至 v<remote_ver>（旧版已备份至 /usr/local/bin/debian12.bak），正在重启菜单...` 并直接 `exec` 替换当前进程重启菜单；若已是最新、防降级跳过、取消或失败，则输出相应提示后在主菜单触发 `按回车键继续...` 返回主菜单。
