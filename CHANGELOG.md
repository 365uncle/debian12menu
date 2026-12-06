# 更新日志与开发进度 (`CHANGELOG.md`)

> 本文件用于归档 `debian12menu.sh` 的完整版本迭代历史与各功能模块开发进度。
> **维护约定**：后续每次功能升级、文案调整或问题修复，更新日志与开发进度统一追加至本文件（交互逻辑变更同步更新 [LOGIC_TREE.md](./LOGIC_TREE.md)），不再写入 `README.md`。

---

## 一、模块开发进度总览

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
| 2.1 | 修改系统名称（同步更新 `/etc/hosts`） | `config_change_hostname` | ✅ 已完成 |
| 2.2 | 安装常用依赖 | `config_install_deps` | ✅ 已完成 |
| 2.3 | SSH相关（二级子菜单：修改 SSH 端口 / 修改 SSH 登陆方式 / 配置SSH白名单 / 查看 SSH配置） | `menu_config_ssh` | ✅ 已完成 |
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

### 5. 快捷检查类 (`menu_quick_check`)
| 编号 | 功能名称 | 函数名 | 状态 |
| :--- | :--- | :--- | :--- |
| 5.1 | tcpdump抓包（三级子菜单：按端口 / 按协议 / 按源目地址 / 组合条件抓包） | `quick_tcpdump_menu` | ✅ 已完成 |

---

## 二、完整版本迭代记录

- **v1.6.3** (`2026-12-07`)
  - 优化【2. 配置类 -> 3. SSH相关】子菜单三项细节：
    - 第 `3` 项名称及内部提示精简为 `3. 配置SSH白名单`（去掉“登录”二字）。
    - 重构 `2. 修改 SSH 登陆方式（密码/密钥）`（新增 `apply_ssh_auth_mode_conf` 替代旧 `set_ssh_auth_options`/`set_ssh_root_login`）：统一写入高优先级 `/etc/ssh/sshd_config.d/00-auth-mode.conf`（清除其他 `.conf` 冲突项且保留 `99-whitelist.conf`），拉齐「仅限密钥登录」（`Pubkey=yes` / `Password=no` / `PermitRootLogin=without-password`）与「密码 + 密钥登录」（`yes` / `yes` / `yes`，且原 `PermitRootLogin != yes` 时增加 root 密码登录二次确认）两套标准化参数，消除不同云厂商默认镜像差异，保持公钥检查、`sshd -t` 预检与“新窗口是否可登陆？(y/n)”自动回退机制。
    - 优化 `4. 查看 SSH配置`（新增 `print_ssh_auth_params_with_cn`）：在 `PubkeyAuthentication`、`PasswordAuthentication`、`PermitRootLogin` 三行后动态附带对齐的通俗中文注释说明（同时兼容 `without-password` 与 `prohibit-password`）。
    - 同步更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.6.2** (`2026-12-07`)
  - 调整 `2.3.3 配置 SSH 登录白名单`（`config_ssh_whitelist`）的添加方式菜单与默认值边界：
    - 菜单调整为 `1. 一键添加WG网段、当前连接SSH地址`、`2. 添加单IP地址`、`3. 添加自定义网段`、`0. 返回 / 结束添加`。
    - 仅方式 `1` 自动探测并带入本机 `wg0` `/24` 网段（`DEFAULT_WG_CIDR`）与当前 SSH 连接来源 IP（`CURRENT_CLIENT_IP`），分两步引导确认并支持未检测到时直接回车跳过。
    - 方式 `2`（单 IP）与方式 `3`（自定义网段）严格改为纯手动必填，不读取任何系统默认值；配置文件按 `WG内网网段`、`单IP地址`、`自定义网段` 分段输出，不生成空分类块。
    - 同步更新追加模式回读归类、`LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.6.1** (`2026-12-07`)
  - 优化 `2.3.3 配置 SSH 登录白名单`（`config_ssh_whitelist`）的分类与录入顺序：
    - 将添加分类精简并更名为 `1. 按网段添加` 与 `2. 按单IP添加`（移除独立自定义分类），并按所选类型严格区分校验 CIDR 网段与单个 IP。
    - 将条目备注后置为录入最后一步可选引导（`请输入该条目的备注说明（可选，直接回车默认不添加备注）: `），留空生成纯净条目，填写则在条目上方附加 `# <备注>`；追加模式同步支持保留既有条目备注并自动归类。
    - 保持 `Match all` 守卫、不生成空分类块、`sshd -t` 语法预检与“新窗口是否可登陆？(y/n)”双保险回滚机制不变；同步更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.6.0** (`2026-12-07`)
  - 主菜单新增第 `5` 大类【5. 快捷检查类】（`menu_quick_check`）及 `5.1 tcpdump抓包` 全引导三级子菜单（`quick_tcpdump_menu`）：
    - 进入 `tcpdump抓包` 时自动检测 `command -v tcpdump`，缺失则自动 `apt-get install -y tcpdump`，已安装直接跳过。
    - 提供 `1. 按端口抓包`（支持单/多端口与双向/源/目的）、`2. 按协议抓包`（TCP/UDP/ICMP/自定义）、`3. 按源目地址抓包`（IPv4/IPv6/CIDR 与方向）、`4. 组合条件抓包`（协议/地址/端口均支持回车或空格跳过为 `any`，全跳过前二次确认）。
    - 全程问答式引导（自动列出可用网卡默认 `any`）、执行前预览完整 `tcpdump` 命令、抓包期间隔离 `Ctrl+C`（仅停止抓包不退出脚本），结束后停留本子菜单。
  - 在【2. 配置类 -> 3. SSH相关】新增第 `4` 项 `4. 查看 SSH配置`（`config_ssh_view_status`）：
    - 基于 `sshd -T` 与配置文件一键展示实时监听端口/地址、综合判定的登陆方式（仅密钥 / 仅密码 / 混合登录 + 参数明细）及当前 SSH 白名单完整内容（未配置时给出明确提示），查看完毕停留在 `SSH相关` 子菜单。
  - 同步更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.5.0** (`2026-12-06`)
  - 重构【2. 配置类】菜单层级：收拢为 5 项（`1. 修改系统名称`、`2. 安装常用依赖`、`3. SSH相关`、`4. 设定定时重启`、`5. 修改系统时区（CST, +8）`），新增独立循环二级子菜单 `2.3 SSH相关`（`menu_config_ssh`），包含：
    - `1. 修改 SSH 端口`（`config_change_ssh_port`）
    - `2. 修改 SSH 登陆方式（密码/密钥）`（`config_toggle_ssh_auth`）
    - `3. 配置 SSH 登录白名单`（`config_ssh_whitelist`，新增）
    - 严格保持在 `SSH相关` 子菜单内循环停留，仅输入 `0` 时返回 `2. 配置类` 菜单。
  - 新增 `config_ssh_whitelist`、`is_valid_ssh_wl_target` 与 `_ssh_wl_trap_rollback`：
    - 统一写入 `/etc/ssh/sshd_config.d/99-whitelist.conf`（不改动主配置），首行注释后固定写入 `Match all` 强制回到全局上下文（防止被更早 drop-in 未闭合 `Match` 块吞掉），采用多行分段中文注释格式（`# 1. 内网组网段`、`# 2. 外部跳板/救命单 IP` 或自定义备注），不生成空分类块。
    - 前置校验主配置 `Include /etc/ssh/sshd_config.d/*.conf`（缺失则中止防虚假生效），展示当前连接来源 IP（`$SSH_CONNECTION`）、本机 `wg0` `/24` 网段参考及 `/etc/ssh/` 下潜在 `AllowUsers`/`DenyUsers`/`Match` 冲突提醒；支持重新配置、追加条目、清空关闭。
    - 循环引导式录入并支持预览完整配置；采用 `sshd -t` 语法预检 → `systemctl reload ssh` 平滑重载 → 新窗口登录确认（非 `y`/`Y` 或信号中断均自动撤销恢复原状）双保险防失联机制。
  - 同步更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.4.1** (`2026-12-01`)
  - 加固 `2.1 修改系统名称`（`config_change_hostname`，落地第十五轮复核 T01~T05）：
    - 重写 `/etc/hosts` 前自动备份 `/etc/hosts.bak.<时间戳>`，并对 `awk` 生成结果增加返回码与非空双守卫，失败即放弃覆盖；存在多条 `127.0.1.1` 行时自动去重，避免旧映射残留。
    - 展示当前主机名时对空串回退 `/etc/hostname` 与 `未知`；输入提示明确告知允许点号 `.`。
    - 同步修正两处注释中的交叉编号引用（`2.5`/`2.6`），更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
- **v1.4.0** (`2026-12-01`)
  - 在【2. 配置类】新增第 `1` 项 `1. 修改系统名称`（`config_change_hostname`），原配置类菜单项顺延为 `2`~`6`（并同步顺延脚本内部跨模块引导编号）：
    - 展示当前 `Hostname`，支持合法性校验（仅允许字母、数字、连字符 `-` 与点号 `.`，禁空格与首尾 `-`/`.`，每段不超 63 字符），留空回车直接取消。
    - 通过 `hostnamectl set-hostname` 永久生效（极简无 systemd 环境回退 `/etc/hostname` + `hostname`），并自动同步更新 `/etc/hosts` 中 `127.0.1.1` 映射（无则追加），避免 `sudo` 报 `unable to resolve host`。
  - 同步更新 `LOGIC_TREE.md` 与 `CHANGELOG.md`（保持 `README.md` 首页不变）。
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
