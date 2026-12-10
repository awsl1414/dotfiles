# dotfiles

chezmoi 管理的个人 dotfiles，覆盖 Arch Linux（KDE Plasma）与 macOS，按 base / full 两档决定部署范围。`README.md` 面向使用者，本文件面向在本仓库里改配置的 agent。

## 常用命令

```bash
chezmoi edit ~/.zshrc              # 编辑某个目标对应的源文件
chezmoi diff                       # 预览变更；配置里的 diff.exclude 排除脚本
chezmoi apply                      # 应用；run_onchange 脚本在这里执行
chezmoi add ~/.gitconfig           # 把已有文件纳入管理
chezmoi status                     # 按条目列出差异，脚本条目也在内
chezmoi verify --exclude scripts   # 目标状态一致时退出 0
chezmoi cd                         # 进入源目录
chezmoi data                       # 查看模板数据
chezmoi execute-template '{{ .mirrors.npm }}'
chezmoi update                     # git pull 后 apply

./scripts/cleanup-orphans.sh             # dry-run，列出降档残留
./scripts/cleanup-orphans.sh --apply     # 真删
```

## 档位

`profile` 取 `base` 或 `full`，`kde` 取 `auto` / `on` / `off`。两个值由 `promptChoiceOnce` 在 `chezmoi init` 时询问，写进 `~/.config/chezmoi/chezmoi.toml` 的 `[data]`。

- **base**：shell、git、命令行工具、基础语言运行时与 ghostty 的配置
- **full**：在 base 之上部署 `~/.config/zed` 与 `~/.config/kitty`，并安装重型工具、GUI 应用与 IDE
- **kde**：`auto` 按会话里的 `$KDE_SESSION_VERSION` 判断是否部署 KDE 文件，`on` / `off` 强制开关
- **Linux ARM**（`os == linux` 且 `arch == arm64`）上 full 档降级为 base：GUI 配置不进 destination，full 包清单也不装。macOS arm64 不受影响，判断同时看 os 与 arch

`promptChoiceOnce` 读到已有值就不再询问。换档要改 `chezmoi.toml` 的 `[data]` 再 apply，或者删掉配置文件重新 init。

## 数据流

`.chezmoidata.yaml` 是默认值的唯一来源：`user`、`mirrors`、`profile`、`kde`、`tiers`、`arch_tweaks`、`paths`。模板用 `{{ .user.email }}`、`{{ .mirrors.go }}` 取用。`~/.config/chezmoi/chezmoi.toml` 的 `[data]` 覆盖同名默认值，所以机器本地选择不影响仓库里的默认。

`tiers.full.dirs` 与 `tiers.full.files` 是 full 档的路径清单：`.chezmoiignore.tmpl` 据此排除，`scripts/cleanup-orphans.sh` 也读同一份清单。新增 full 专属路径只改这里，不要在两处各写一份。

`arch_tweaks.arm64.pacman_skip` 列出 ARM 上 Arch 官方仓库没有的包，安装脚本据此跳过。它只作用于 base 清单，因为 ARM 上 full 档不安装。

`paths.kache_shims` 是 kache 编译器 shim 目录（相对家目录）。`dot_zshrc.tmpl`、`dot_cargo/config.toml.tmpl`、`dot_makepkg.conf.tmpl` 三处都从这里取值，改安装位置只改这一处。

## 禁止硬编码

仓库里的配置要能落到任何一台同类机器上，凡是随机器变化的值都不能写死。判据是**这个值在另一台机器上是否仍然成立**：

- **本仓库的选择**（用户、家目录、镜像、kache shim 位置、包清单、档位）→ 写进 `.chezmoidata.yaml`，模板引用；同一值出现两处就是缺陷
- **上游约定**（`/usr/bin/curl` 是 makepkg 的 `DLAGENTS` 默认值、`/etc/profile.d`、`/usr/share`、`/Applications/*.app`）→ 可以写，改上游会一起变
- **可被工具解析的名字**（`gh`、`kache`、`brew`）→ 写裸名交给 PATH，不要绑定绝对路径

`.chezmoi.homeDir` 这类模板变量不是硬编码：模板在每台机器上重新渲染。**已部署文件里出现 `/home/<用户>` 是正常的**，那只是渲染结果。

判断家目录以外的东西时，优先在运行时求值，而不是默认位置写死：

- 工具能自报就自报（`brew --prefix`、`rustc -vV` 取目标三元组）——见 `dot_zsh/path.zsh.tmpl` 与 `dot_zshrc.tmpl` 的 kache test runner
- cargo 的 `rustdoc` 不展开 `$HOME` / `~`（实测被拼成相对路径），这种地方只能写绝对路径，但值仍由模板从数据键渲染
- 只有确实没有查询手段时才回退到按平台的默认位置，并写明这是回退

## 跨平台

1. **`.chezmoiignore.tmpl`**：非 Linux 排除 makepkg、mirrors.zsh、fcitx5、pipewire、environment.d、`.local/`；full 档目录按 profile 与 ARM 规则排除；KDE 文件按 `kde` 参数排除。**go 的 env 文件按 OS 二选一**：Linux 读 `~/.config/go/env`，macOS 读 `~/Library/Application Support/go/env`（`go env GOENV` 的默认值），两份源文件内容相同、只部署对应平台那份
2. **模板条件**：`{{ if eq .chezmoi.os "linux" }}` / `"darwin"` 分支，用在 zshrc、aliases、path 与两个安装脚本
3. **平台专属文件**：kitty 的 `keybindings/linux.conf` 与 `keybindings/macos.conf` 分开维护，`kitty.conf.tmpl` 按 os 分支 include 对应文件

写 ignore 时，`{{ . }}` 必须单独成行。写成 `{{- range }}{{ . }}` 会把多轮输出粘成一个不存在的路径，ignore 静默失效。判断 KDE 会话用 `env "KDE_SESSION_VERSION"` 模板函数；模板数据里没有 `.Env`，用它取环境变量会直接报错。

仓库根的普通目录（没有 `dot_` / `private_` 前缀）会被当成目标目录部署，新增同级目录时要同时写进 ignore。

## kitty 与 SSH

kitty 把 `TERM` 设为 `xterm-kitty`。远端缺这个 terminfo 时，`clear`、行编辑、光标定位全部失效，报 `'xterm-kitty': unknown terminal type.`。两边各有对策：

- **Arch**：base 清单里的 `kitty-terminfo` 包（官方 `extra`，只含 terminfo，依赖仅 ncurses）保证本机作为 SSH 目标时可用。它与本机是否使用 kitty 无关。
- **macOS**：brew 没有独立的 terminfo 包，kitty 以 cask 形式装进 `/Applications`，不写系统 terminfo 数据库。改为在 kitty 窗口中把 `ssh` 别名为 `kitty +kitten ssh`，由 kitten 在连接时把 terminfo 传到目标机。别名只在 `KITTY_WINDOW_ID` 存在时生效，其他终端保持原生 `ssh`。

脚本、`.mcp.json` 里的 SSH 工具等非交互调用不经过 kitten，需要 `TERM=xterm-kitty` 时得自行保证远端有 terminfo。

## 脚本

`.chezmoiscripts/` 按文件名前缀排序执行：

| 前缀 | 脚本 | 行为 |
|---|---|---|
| `run_once_before_10` | `install-zsh-plugins.sh` | 克隆 Oh My Zsh、zsh-autosuggestions、zsh-syntax-highlighting、Powerlevel10k，均 `--depth 1` |
| `run_onchange_30` | `install-packages.sh.tmpl` | **仅 Linux**。Arch：按档位读清单，`pacman -S --needed` 加 `paru -S --needed`；非 Arch 打印跳过后 `exit 0` |
| `run_onchange_after_30` | `install-macos-packages.sh.tmpl` | **仅 macOS**。`brew bundle` 读 base/full Brewfile；单条清单失败重试一次，失败项汇总后非零退出 |
| `run_onchange_after_50` | `install-git-tools.sh.tmpl` | 先装 bun（macOS 走 Homebrew，Arch 走 pacman），再用 bun 装 commitizen 与 cz-git |
| `run_onchange_after_60` | `verify-packages.sh.tmpl` | **仅 macOS**。`brew bundle check` 复验清单，兜住 bundle 退出码为 0 但实际缺包的情况 |

Linux 与 macOS 的装包脚本拆成两个文件，原因是两者差异太大：macOS 需要 `run_after`（先落 dotfiles，npm/go 才读得到 `.npmrc` / `GOPROXY`）、失败聚合与单次重试；Linux 需要 sudo 一次认证与 Ctrl+C 时终止子进程。混在一个模板里两边都难读。

`run_onchange` 脚本正文顶部写入了对应清单文件的 sha256，改清单会让脚本内容变化并触发重跑。**失败也会重跑**：chezmoi 只在脚本成功后才记下内容哈希，失败时哈希不入状态，下次 `apply` 自动重试（实测 v2.74 / v2.75），无需改清单或 `state delete-bucket`。成功后再 apply 且内容未变才会跳过。脚本通过 `{{ .chezmoi.sourceDir }}` 找到 `packages/`。

改这个脚本时注意两件事：

- **sudo 一次认证、循环内用 `-n`**：逐包调用 `sudo pacman` 时，密码输不上会连续失败，累计 3 次触发 `pam_faillock` 锁账号（`faillock.conf` 默认 3 次 / 600 秒）。所以认证放在 `ensure_sudo` 里做一次，循环里只用 `sudo -n`。
- **sudo/paru/brew 必须在后台跑再 `wait`**：sudo 等密码时会自己捕获 SIGINT，bash 等前台命令时又会把 trap 压后到命令结束，两者叠加会让 Ctrl+C 完全失效。后台 + `wait` 时 `wait` 可被信号打断，trap 才能立即执行并终止子进程。

脚本显式检查返回值而不用 `set -e` 配合 `|| echo`：退出码 130 表示被信号打断，要中止整个脚本；其他非零才是单个包安装失败，继续下一个，最后汇总非零退出。

`run_once` 只执行一次，`run_onchange` 在脚本内容变化时重跑。执行发生在 apply 阶段，`diff` 和 `status` 只显示不执行。名字里带 `after_` 的脚本在文件落地之后才跑——这就是两个安装脚本都带 `after_` 的原因：`.npmrc`、`.config/go/env` 必须先就位，npm/go 才会用镜像而不是绕代理直连官方源。

## 包清单

每个档位下三份清单：`pacman.txt`、`aur.txt`、`Brewfile`，按平台取用。

- Arch 的 base：keyring、CLI 工具、终端、输入法与音频、基础语言运行时
- Arch 的 full：字体、图形驱动、多媒体播放器与重型开发工具
- macOS 的 base：CLI 工具、基础语言运行时、通用终端与常用 GUI 应用
- macOS 的 full：重型工具、GUI 应用与 IDE

两侧的划分不要求对称：同一个软件在两个平台可以属于不同档位。

非核心仓库的 cask 必须同时写 `tap` 行并把 cask 改成全限定名。裸名只在已 tap 的仓库和核心仓库里查找；核心仓库里存在同名但已被 disable 的 cask（实测：`orca` 的 `disabled: true`，是 Plotly 的图表工具而非这里要的 stablyai/orca），报错信息只说找不到，容易被误判成名字写错。`Brewfile` 里 `trusted: true` 写在 tap 行上。

上游有问题的包不留在清单里（留在里面只会让每台新机首轮必失败，并让 `verify-packages` 永久标红）：

- `qq` 已被 Homebrew 官方 disable（2026-12-02 起，要求签名下载 URL），只能官网手动装
- `oomol-lab/tap` 的 `Formula/dockswipe.rb` 把 `url` 写在 `on_macos` 里，`brew tap` 的全平台校验判为无效，连带 `lockime` 装不上
- `zen`（Brewfile `cask "zen"` 与 AUR `zen-browser-bin`）按需求移除

`packages/` 整目录被 ignore，只作为数据源。

## 编译器缓存 kache

`kache` 替代 ccache，同时缓存 Rust 与 C/C++。安装来源按平台不同，但配置完全共用：

- Arch：AUR `kache-bin`（同时提供 x86_64 与 aarch64），二进制在 `/usr/bin/kache`
- macOS：brew `kunobi-ninja/kunobi/kache`（不在核心仓库，需 tap），二进制在 `/opt/homebrew/bin/kache`

相关配置分三处，缺一不可：

- `dot_zshrc.tmpl`：把 shim 目录前置到 PATH（幂等，重复 source 不会叠加），并按 `rustc -vV` 报出的目标三元组设置 `CARGO_TARGET_<TRIPLE>_RUNNER=kache test-runner`。不用 `X86_64_UNKNOWN_LINUX_GNU` 写死，也不用 `[target.'cfg(all())']`：后者会同时接管 `cargo run`
- `dot_cargo/config.toml.tmpl`：`rustc-wrapper = "kache"`，`rustdoc` 指向 shim 的绝对路径。cargo 不展开 `$HOME` / `~`（实测会拼成相对路径），所以只能用绝对路径；不能省，否则无 zshrc 的环境里 `cargo doc` 不经过缓存
- `dot_makepkg.conf.tmpl`：`BUILDENV` 必须写 `!ccache`，并把 shim 目录前置到 PATH。makepkg 进 fakeroot 后会再次 source 本文件，所以那段先摘掉已有条目再前置，避免重复

shim 目录由 `.chezmoidata.yaml` 的 `paths.kache_shims` 提供，默认 `~/.local/lib/kache/shims`，三处共用这一个值。

四个坑：

1. **不能同时启用 ccache**。两者都是 `cc` 的 shim，且各自沿 PATH 反查真编译器，同时存在会让它们互相调用成环，报 `kache is running inside N other kache wrappers`，编译直接失败。所以 `BUILDENV` 里是 `!ccache` 而不是 `ccache`。
2. **`makepkg.conf` 里的 PATH 不能省**。`~/.zshrc` 的 PATH 前置只对交互 shell 生效；systemd 服务、非登录 shell、部分 CI 不加载 zshrc，此时 makepkg 的 `cc` 会绕过 kache 落到 `/usr/bin/cc`。在配置里显式前置可覆盖这些场景。
3. **`rustc-wrapper = "kache"` 要求 `kache` 在 PATH 中**。只写配置不配 PATH 时，cargo 直接报 `No such file or directory (os error 2)`，不是静默降级。zshrc 那段 PATH 前置正是保证这一点。
4. **升级或更换安装方式后要重建 shim**。AUR 装到 `/usr/bin/kache`、brew 装到 `/opt/homebrew/bin/kache`，旧 shim 可能仍指向已删除的 `~/.cargo/bin/kache`，表现为 `cc` 静默绕过 kache（编译照常成功但没有缓存）。执行 `kache init --shims --force` 重建；`kache doctor` 里 `Binary` 与 `C/C++ shims` 都应为 ✓。`--shims <DIR>` 可以在别处建一份，不要因此改 `paths.kache_shims` 之外的地方

`kache daemon install` 会重写 `~/.config/systemd/user/kache.service`，同样用于修正升级后指向旧路径的服务文件。

## 首次使用与验证

新机器先 `chezmoi init`，再 `chezmoi apply`。没有终端（脚本、CI）时 init 要加 `--promptDefaults`，否则 `promptChoiceOnce` 打不开 `/dev/tty`，init 直接失败。`apply` 没有这个 flag；未 init 就 apply 会打印 `config file template has changed` 警告并继续，档位取 `.chezmoidata.yaml` 的默认值，且不会生成配置文件。

已经跑过 init 的机器，如果配置文件由加档位参数之前的模板生成，`apply`、`diff`、`status` 都会打印同一段警告，重跑一次 `chezmoi init` 即可消除。

验证只对临时 destination，不要碰真实 home：

```bash
T=$(mktemp -d); mkdir -p "$T/home"
CZ=(--source "$PWD" --destination "$T/home" --config "$T/cfg.toml" \
    --cache "$T/cache" --persistent-state "$T/state.bolt")
chezmoi "${CZ[@]}" init --promptDefaults
chezmoi "${CZ[@]}" apply --exclude scripts
chezmoi "${CZ[@]}" --override-data '{"profile":"full"}' managed
rm -rf "${T:?}/home"
```

`--override-data` 可以改 `.chezmoi.os`、`.chezmoi.arch`、`.profile`，用来验证分支。`stat "/etc/arch-release"` 不受它影响，读的是真实文件系统，macOS 上走不到 Arch 分支，这类改动只能到真实 Arch 机器确认。

直接 `chezmoi verify` 会因脚本条目失败：脚本不参与 diff，却参与 verify，加 `--exclude scripts`。

## 命名

- `dot_` 前缀 → 目标名去掉前缀（`dot_zshrc.tmpl` → `~/.zshrc`）
- `private_` 前缀 → 部署后为私有权限
- `.tmpl` 后缀 → 走 Go 模板
- 目录名同样按前缀映射（`private_dot_config/kitty/` → `~/.config/kitty/`）
- 目标路径含空格时**不要加前缀**，直接按字面建目录（`Library/Application Support/go/env.tmpl` → `~/Library/Application Support/go/env`）。`literal_` 是「停止解析其后所有属性」，写成 `literal_private_Library` 会得到字面量目录名 `private_Library`；要私有权限时正确写法是 `private_literal_Library`

`CLAUDE.md` 只有一行 `@AGENTS.md` 导入，规则只写在本文件。
