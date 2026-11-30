# Debian 12 VPS 运维管理脚本 (`debian12menu.sh`)

面向 Debian 12 环境的综合 VPS 运维管理交互式脚本，采用模块化菜单结构与独立函数封装，便于逐步迭代与维护。

---

## 快速开始（Debian 12 VPS 一键运行）

以 `root` 用户登录 VPS 后执行以下命令即可运行，首次运行会自动注册系统快捷指令 `/usr/local/bin/debian12`：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/365uncle/debian12menu/main/debian12menu.sh)
```

> 若极简系统提示 `curl: command not found`，先执行 `apt-get update && apt-get install -y curl` 后再运行上方命令即可。

后续在终端直接输入以下命令即可随时呼出管理菜单：

```bash
debian12
```

> 本地 Windows（Git Bash）或 macOS 环境下可直接执行 `bash debian12menu.sh`（自动进入纯菜单 UI 预览模式，不会修改本机系统）。

---

## 1. 项目文件结构

| 文件 | 说明 |
| :--- | :--- |
| [debian12menu.sh](./debian12menu.sh) | 主脚本文件，包含多级交互菜单、快捷指令自动注册/自更新及全部 4 大类运维功能 |
| [README.md](./README.md) | 项目架构说明、菜单结构清单与开发进度追踪文档 |
| [LOGIC_TREE.md](./LOGIC_TREE.md) | 脚本菜单层级、上下级跳转与全部 26 个最终功能节点（25 个业务节点 + 1 个自更新）交互逻辑关系文档 |
| [.editorconfig](./.editorconfig) | 统一编辑器编码（UTF-8）与换行符（Unix LF）规范 |
| [.gitattributes](./.gitattributes) | 强制 Git 仓库中的 `.sh` / `.md` 文件以 Unix LF 检出与提交 |
| [.gitignore](./.gitignore) | 忽略本地审查记录与系统临时文件 |

---

## 2. 架构设计说明

### 2.1 菜单交互与本地预览机制
- **主菜单**：提供 4 个一级大类入口（检测类、配置类、系统类、常用软件类），支持输入 `9` 更新脚本、输入 `0` 退出脚本，并对无效输入给出明确提示。
- **多级菜单**：每个大类对应独立的循环菜单函数（`menu_check`、`menu_config`、`menu_system`、`menu_software`），部分模块（如 `1.1 IP质量、解锁`、`4.7 WireGuard 隧道`）提供三级子菜单，均支持输入 `0` 返回上一级。
- **本地预览模式**：支持命令行参数 `--preview` / `-p`（以及 `--help` / `-h`、`--version` / `-v`），在非 Linux 环境（如 Windows Git Bash / macOS）下自动启用纯菜单 UI 预览模式，可流畅测试全部多级菜单跳转，点击具体功能仅打印模拟提示而不修改本机系统。
- **函数隔离与核心辅助函数**：
  - 输入与调度：`read_menu_choice`（自动剔除 `\r` 与空白并安全处理 EOF）、`pause_and_continue`、`init_runtime_mode`、`run_or_preview`、`show_help`
  - 权限与远程执行：`require_root`、`run_remote_script`（`mktemp` + `curl -fsSL`/`wget` + 非空与 `bash -n` 校验 + 独立子 Shell 透传参数 + 自动清理）
  - SSH 双保险：`backup_ssh_configs`、`restore_ssh_configs`、`reload_or_restart_ssh_service`、`ssh_trap_rollback`、`insert_sshd_global_lines`、`set_ssh_ports`、`set_ssh_auth_options`、`set_ssh_root_login`、`detect_ssh_authorized_keys`
  - 防火墙与 WireGuard 辅助：`ensure_nftables_main_conf`、`is_valid_wg_allowed_ips`、`_wg_allowed_has_wide_prefix`、`_wg_prune_backups`、`emit_wg_nat_comment_block`、`wg_collect_peers`、`sync_wg_nat_comment_block`、`wg_rewrite_conf`、`wg_peer_add`、`wg_peer_del`、`wg_install_pkg`、`wg_generate_keypair`、`wg_configure_wg0`、`wg_manage_service`、`wg_view_config`、`wg_configure_nat`
  - 网络与系统校验：`is_valid_ipv4`、`is_valid_ipv4_cidr`、`is_pkg_installed`、`get_current_timezone`

### 2.2 快捷指令安装与自更新机制
- **目标路径**：`/usr/local/bin/debian12`（统一 `install -m 755` 赋权）。
- **自动注册**：脚本启动时自动检测 `/usr/local/bin/debian12` 是否存在且可执行；若通过本地真实文件运行（非 `/dev/fd/` 管道符）则直接安装自身，若通过 `bash <(curl ...)` 远程拉取运行则自动从 `REPO_RAW_URL` 下载写入并赋权 `0755`（含脚本头与 `bash -n` 语法校验）。
- **脚本自更新**：主菜单提供 `9. 更新本菜单脚本到最新版` 选项，重新从 `REPO_RAW_URL` 下载校验后覆盖 `/usr/local/bin/debian12` 并通过 `exec` 重启自身。
- **共存原则**：所有第三方安装脚本（Realm `pf`、Sing-box `singbox`、3x-ui `x-ui`、IP-Sentinel）均在独立子进程中调用，不劫持或覆盖原厂快捷指令。

---

## 3. 菜单结构与开发进度

状态说明：`✅ 已完成` | `🚧 开发中` | `⏳ 待开发`

### 基础框架
| 模块 | 函数名 | 说明 | 状态 |
| :--- | :--- | :--- | :--- |
| 菜单骨架 | `main_menu` / `menu_*` | 主菜单与三级分类二级菜单循环、返回、错误提示 | ✅ 已完成 |
| 快捷指令自动注册 | `install_shortcut` | 自动注册 `/usr/local/bin/debian12`（兼容本地拷贝与远程拉取） | ✅ 已完成 |
| 脚本自更新 | `update_self` | 主菜单 `9` 选项，从 `REPO_RAW_URL` 校验更新并 `exec` 重启 | ✅ 已完成 |

### 1. 检测类 (`menu_check`)
| 编号 | 功能名称 | 函数名 | 状态 |
| :--- | :--- | :--- | :--- |
| 1.1 | IP质量、解锁（三级子菜单：IP质量体检脚本(IPv4、IPv6) / iplense 检测 (IPv4)） | `check_ip_quality` | ✅ 已完成 |
| 1.2 | 融合怪测试（执行后自动清理临时 `ecs.sh`） | `check_ecs` | ✅ 已完成 |
| 1.3 | NQ 测试（NodeQuality） | `check_nq` | ✅ 已完成 |
| 1.4 | TQ 测试（TcpQuality） | `check_tq` | ✅ 已完成 |
| 1.5 | 指定区域测速（默认北京） | `check_beijing_speed` | ✅ 已完成 |

### 2. 配置类 (`menu_config`)
| 编号 | 功能名称 | 函数名 | 状态 |
| :--- | :--- | :--- | :--- |
| 2.1 | 安装常用依赖 | `config_install_deps` | ✅ 已完成 |
| 2.2 | 修改 SSH 端口（两阶段双保险防锁死） | `config_change_ssh_port` | ✅ 已完成 |
| 2.3 | 修改 SSH 登陆方式（密码/密钥）（两阶段双保险防锁死） | `config_toggle_ssh_auth` | ✅ 已完成 |
| 2.4 | 设定定时重启（每日 / 每周 / 每月，默认北京时间） | `config_scheduled_reboot` | ✅ 已完成 |
| 2.5 | 修改系统时区（CST, +8） | `config_set_timezone` | ✅ 已完成 |

### 3. 系统类 (`menu_system`)
| 编号 | 功能名称 | 函数名 | 状态 |
| :--- | :--- | :--- | :--- |
| 3.1 | Debian 漏洞修补与系统升级 | `system_patch_and_upgrade` | ✅ 已完成 |
| 3.2 | 安装并配置 nftables 端口转发（UDP 端口跳跃） | `system_nftables_forward` | ✅ 已完成 |

### 4. 常用软件类 (`menu_software`)
| 编号 | 功能名称 | 函数名 | 状态 |
| :--- | :--- | :--- | :--- |
| 4.1 | Realm 转发（保留原厂 `pf` 指令） | `software_realm` | ✅ 已完成 |
| 4.2 | Sing-box（保留原厂 `singbox` 指令） | `software_singbox` | ✅ 已完成 |
| 4.3 | 3x-ui 安装 v3.10.2（保留原厂 `x-ui` 指令） | `software_3xui_install` | ✅ 已完成 |
| 4.4 | 3x-ui 修改监听 IP | `software_3xui_listen_ip` | ✅ 已完成 |
| 4.5 | IP 净化 - 中枢 | `software_ip_purify_hub` | ✅ 已完成 |
| 4.6 | IP 净化 - 节点 | `software_ip_purify_node` | ✅ 已完成 |
| 4.7 | WireGuard 隧道配置助手（三级子菜单） | `software_wireguard` | ✅ 已完成 |

---

## 4. 迭代记录

- **v1.3.3** (`2026-11-30`)
  - 精简末节节点配置时 `AllowedIPs` 的默认提示语格式：由 `请输入 <描述> 的所属 WG 网段 AllowedIPs（默认 <网段>，回车默认）：` 改为 `请输入 <描述> 的所属 WG 网段 AllowedIPs（回车默认 <网段>）：`，并同步更新 `LOGIC_TREE.md` 与 `README.md`。
- **v1.3.2** (`2026-11-30`)
  - 统一 `4.7.3` 末节与中心节点的录入顺序为「描述优先」并动态代入提示语：
    - 中心节点（完整配置与手动增加 Peer）：先输入描述 `PEER_LABEL`（回车自动递增 `末节1`、`末节2`…，手动增加时自动避让已存在同名标签），再动态代入公钥与 `AllowedIPs` 提示语。
    - 末节客户端：同样改为先输入对端描述 `PEER_DESC`（中立措辞，回车默认 `peer`），再依次动态代入公钥、`AllowedIPs`（保留前三位 `/24` 自动推导）与 `Endpoint` 提示语。
  - 收口第十二轮细节：`_wg_prune_backups` 限定仅清理 14 位时间戳备份（不误伤手工备份）；`wg_peer_del` 空行压缩仅限删除点边界；`wg_rewrite_conf` 备份失败即安全中止；确认 `4.7.3` 全分支执行完毕按回车直接返回 `4.7` 二级子菜单。
  - 同步更新 `LOGIC_TREE.md` 与 `README.md`。
- **v1.3.1** (`2026-11-30`)
  - 升级 `4.7 WireGuard 隧道配置助手`：
    - 子菜单第 `3` 项更名为 `3. 交互式一键配置/更新`；配置方式菜单扩展为 4 项（末节客户端 / 中心完整配置 / 手动增加 peer 末节 / 删除指定 peer 末节）。
    - 末节客户端 `AllowedIPs` 支持基于本端 `Address` 前三位自动推导默认 `/24` 网段；中心服务端支持循环录入多个末节 Peer（`AllowedIPs` 强制手输 + 宽掩码二次确认 + 防重复校验），并新增 `wg_collect_peers`、`wg_peer_add`、`wg_peer_del`、`wg_rewrite_conf` 支持无损增删指定末节（含头注释与 NAT 注释块同步自检）。
    - 子菜单第 `6` 项更名为 `6. 配置 nftables NAT 伪装 (客户端经中心节点可访问公网)`，升级为状态自适应“开启 / 删除”双向开关（含仅残留注释自动清理续配、无 `nft` 时仍可清理残留文件/注释）；添加与删除均精准操作 `/etc/nftables.d/wg_nat.nft` 及 `inet wg_nat` 表，通过 `sync_wg_nat_comment_block` 双向同步 `wg0.conf` 底部 NAT 注释块（带 `#---NAT END---` 结束标记与临时文件 `EXIT` 清理钩子）。
    - 同步更新 `LOGIC_TREE.md` 与 `README.md`。
- **v1.3.0** (`2026-11-30`)
  - 重构 `4.7 WireGuard 隧道配置助手`：
    - 优化末节与中心节点交互提示词，并在 `AllowedIPs` 后新增对端描述 `PEER_DESC` 输入（留空默认 `对端节点`）。
    - 中心节点配置解耦 NAT 询问，默认纯内网隧道；新增子菜单第 `5` 项 `查看 WG配置(nano /etc/wireguard/wg0.conf)`（`wg_view_config`）与第 `6` 项 `为中心节点配置 nftables NAT 伪装`（`wg_configure_nat`）。
    - 规范 `/etc/wireguard/wg0.conf` 结构化注释格式，初始化默认写入 `#---未配置 nftables NAT 伪装---`，通过第 `6` 项开启 NAT 后自动替换为 `#---已配置nftables NAT 伪装，末节节点可通过本机访问公网---` 并逐行注释追加实际 nftables 规则。
    - 同步更新 `LOGIC_TREE.md` 与 `README.md`。
- **v1.2.10** (`2026-11-29`)
  - 精简【2. 配置类】全部 5 项菜单与标题文案（同步更新 `debian12menu.sh`、`LOGIC_TREE.md`、`README.md`）：`安装常用依赖`、`修改 SSH 端口`、`修改 SSH 登陆方式（密码/密钥）`、`设定定时重启`、`修改系统时区（CST, +8）`。
- **v1.2.9** (`2026-11-29`)
  - 统一精简与优化菜单标题及交互提示语（同步更新 `debian12menu.sh`、`LOGIC_TREE.md` 与 `README.md`）：更新确认精简为 `确认覆盖更新并重启菜单？[y/N]:`；检测类调整为 `IP质量、解锁`（含 `IP质量体检脚本(IPv4、IPv6)` 与 `iplense 检测 (IPv4)`）及 `指定区域测速（默认北京）`；时区项调整为 `修改系统时区（CST, +8）`；SSH 端口与认证方式两阶段确认提示分别精简为 `新端口测试登录是否成功？[y/N]:` 与 `新登录方式测试是否成功？[y/N]:`。
- **v1.2.8** (`2026-11-29`)
  - 精简全部子菜单显示文本与输入匹配规则：移除菜单项中的 `[1.1]`~`[4.7]` 层级方括号前缀，统一改用纯数字序号展示；删除 `case` 中带小数点编号（如 `1.1`、`4.1`）的重复匹配分支，仅保留单数字序号输入。
  - 新增并同步 [LOGIC_TREE.md](./LOGIC_TREE.md)《脚本菜单层级与交互逻辑关系文档》。
- **v1.2.7** (`2026-11-29`)
  - 升级 `2.4 设定定时重启`（`config_scheduled_reboot`）：支持自由选择 **每日 / 每周（周一~周日）/ 每月（1~31号）** 重启周期；所有参数校验通过后再通过共享函数 `get_current_timezone` 检测时区，非北京时间时明确告知影响并默认 `[Y/n]` 联动 `2.5` 校准为 `Asia/Shanghai` 与重启 `cron`，避免中途取消产生副作用。
- **v1.2.6** (`2026-11-29`)
  - 优化 `2.3` 公钥预检交互确认（`detect_ssh_authorized_keys`）：强制继续与非核心用户确认改为不区分大小写，统一兼容 `y` / `Y` / `yes` / `YES`，消除仅认全大写 `YES` 导致的误取消。
- **v1.2.5** (`2026-11-29`)
  - 重构 `2.3` 公钥预检逻辑（新增 `detect_ssh_authorized_keys`）：从硬编码 `/root/.ssh/authorized_keys` 升级为读取 `sshd -T` 实际生效配置，完整支持 `AuthorizedKeysCommand`、`TrustedUserCAKeys`、自定义 `AuthorizedKeysFile`（自动展开 `%h`/`%u`/`%%` 与相对路径），并追踪 `root`、`$SUDO_USER`、`su`/`logname` 及本地可登录用户；未命中时列出全部已查路径并提供输入 `YES` 强制进入双开测试的兜底机制，彻底避免已用密钥登录却被误拦。
- **v1.2.4** (`2026-11-29`)
  - 在【2. 配置类】新增 `2.5 修改系统时区（CST, +8）`（`config_set_timezone`）：以 `/etc/localtime` 为真实时区判定首选，优先使用 `timedatectl set-timezone Asia/Shanghai`（无 systemd 容器分步兜底并统一复验 `/etc/localtime`），缺时区文件时自动 `--reinstall` 补装 `tzdata` 并断言存在，修改后联动重启运行中的 `cron` 服务且使用 `LC_ALL=C` 稳定展示状态。
- **v1.2.3** (`2026-11-29`)
  - 落地第三轮复核全部修复项（`R01 ~ R05`）：
    - 新增 `is_pkg_installed`（`dpkg-query -W -f='${Status}'` 严格校验 `install ok installed`），替代 `dpkg -s` 避免已卸载保留配置态误判，并对 `curl`/`wget`/`bash` 增加 `command -v` 二进制双保险校验；将 `ca-certificates` 保留回常用依赖列表（共 12 项），保障极简镜像下 HTTPS 证书可用。
    - `install_shortcut` 缺失 `curl` 自动补装前输出友好进度提示，失败时给出明确警告而非黑屏静默等待。
    - 加固 `README.md` 首次一键运行命令（补齐 `curl -fsSL` 与 `curl` 安装失败拦截，收敛绝对化表述）。
- **v1.2.2** (`2026-11-29`)
  - 精准调整 `2.1 安装常用依赖`：检测包列表固定为 11 项（`curl`、`wget`、`bash`、`sudo`、`iperf3`、`tcpdump`、`traceroute`、`mtr-tiny`、`nano`、`tar`、`cron`），通过 `dpkg -s` 逐项过滤已安装包，全部已安装时直接跳过且不执行 `apt-get update`，仅对缺失包增量安装。
  - `install_shortcut` 增加启动静默 `curl` 补装检测（已安装则跳过）。
  - 更新 `README.md` 首次一键运行命令，内置前置 `curl` 自检逻辑。
- **v1.2.1** (`2026-11-28`)
  - 落地第二轮独立复核全部 9 项优化（`N01 ~ N09`）：
    - `2.3` 仅密钥登录改为仅在当前 `PermitRootLogin=yes` 时收紧为 `prohibit-password`，原为 `no` 时严格保持不放松。
    - 优化两阶段 `trap` 中断处理（引入 `_SSH_ABORT` 标志位），消除中断后外层函数二次回滚与重复提示。
    - 抽出 `ensure_nftables_main_conf` 与 `is_valid_ipv4_cidr`，补齐 WireGuard 服务端 NAT 的 `/etc/nftables.conf` 创建、开机自启与网段 CIDR 校验，并修正 `wg0.conf` 备份失败时的误报提示。
    - `update_self` 改用 `sort -V` 严格防降级；`run_remote_script` 补齐 `bash -n` 语法校验；清理 `require_cmd` 与 `restart_ssh_service` 两处死代码。
- **v1.2.0** (`2026-11-28`)
  - 全面落地代码核查 `M01 ~ M14` 全部修复项：
    - SSH 模块新增 `PermitRootLogin` 接管、`INT/TERM/HUP` 信号中断自动回滚 `trap`、TCP 端口占用预检（`ss -lnt`）与优先 `systemctl reload`。
    - 新增远程脚本统一执行器 `run_remote_script`（`mktemp` + `curl -fsSL`/`wget` 兜底 + 非空校验 + 自动清理），改造全部 10 处远程脚本并补齐 `require_root`（去除 `4.1 Realm` 对 `sudo` 的硬依赖）。
    - 统一快捷指令安装与自更新权限为 `install -m 755`，`update_self` 新增版本比对、变更确认与 `.bak` 备份。
    - 全部 20 处业务输入统一改用 `read_menu_choice`；`apt-get` 统一加入 `DEBIAN_FRONTEND=noninteractive`；`2.4` 定时重启自动启用 `cron` 服务并使用 `/usr/sbin/reboot`。
    - `4.7 WireGuard` 覆盖配置前自动备份（权限 `600`）、强化 CIDR/公钥/Endpoint 校验，并为服务端新增可选 nftables NAT (`MASQUERADE`)。
    - 新增 `--help`/`--version` 参数与 `source` 保护（兼容 `curl | bash`），并补全 `README.md` 文档。
- **v1.1.1** (`2026-11-28`)
  - 新增本地预览模式（支持 `--preview` / `-p` 参数，且在非 Linux 环境如 Windows Git Bash 下自动启用），各级菜单可流畅跳转，具体业务仅打印模拟提示不修改系统。
  - 加固菜单输入读取函数 `read_menu_choice`，自动剔除 Windows `CRLF` 残留 `\r` 并安全处理 EOF，避免管道/非交互场景死循环。
  - 新增 `.gitattributes` 与 `.editorconfig`，强制工作区与 Git 仓库保持 `.sh` 文件为 Unix `LF` 换行符。
- **v1.1.0** (`2026-11-28`)
  - 新增【1. 检测类】大类（`1.1` IP质量、解锁三级子菜单含 Check.Place 与 iplense、`1.2` 融合怪测试并自动清理临时文件、`1.3` NQ 测试、`1.4` TQ 测试、`1.5` 指定区域测速（默认北京））。
  - 将原有三大类顺延重新编号为【2. 配置类】（`2.1~2.4`）、【3. 系统类】（`3.1~3.2`）、【4. 常用软件类】（`4.1~4.7`），原有业务逻辑保持不变。
- **v1.0.0** (`2026-11-28`)
  - 完成【常用软件类】全部 7 项功能（旧编号 `3.1~3.7`，现为 `4.1~4.7`）。
  - 完善 `install_shortcut` 快捷指令自动注册函数，并在主菜单新增 `9. 更新本菜单脚本到最新版`（`update_self`）。
- **v0.3.0-system** (`2026-11-28`)
  - 完成【2. 系统类】全部 2 项功能（`2.1` Debian 漏洞修补与系统升级含重启确认、`2.2` nftables 端口转发与独立 `table inet hy2_nat` 持久化架构）。
  - 新增 `is_valid_ipv4` 通用 IPv4 校验辅助函数。
  - 常用软件类继续保持空白占位。
- **v0.2.0-config** (`2026-11-28`)
  - 完成【1. 配置类】全部 4 项功能（`1.1` 常用依赖安装与校验、`1.2` 两阶段双保险修改 SSH 端口、`1.3` 两阶段双保险切换 SSH 密码/密钥登录、`1.4` 每日定时重启管理）。
  - 新增通用辅助函数：`require_root`、`restart_ssh_service`、`backup_ssh_configs`、`restore_ssh_configs`、`insert_sshd_global_lines`、`set_ssh_ports`、`set_ssh_auth_options`。
  - 系统类与常用软件类继续保持空白占位。
- **v0.1.0-skeleton** (`2026-11-28`)
  - 搭建 `debian12menu.sh` 菜单骨架与全部 13 个子功能空白占位函数。
  - 预留快捷指令安装占位函数 `install_shortcut()` 及 GitHub Raw 下载方案说明。
  - 创建 `README.md` 同步记录架构、菜单结构与开发进度。
