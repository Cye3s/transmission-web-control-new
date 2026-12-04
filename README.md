# transmission-web-control-new

> **来源说明**：本仓库是**独立仓库**，不是 GitHub 上的 fork 关系。
> 代码基线取自 [ronggang/transmission-web-control](https://github.com/ronggang/transmission-web-control)
> 的 `master`（`054e2ed`，最后版本 1.6.1，上游已于 2025-06 归档，不再维护），
> 在此基础上做了安全修复、依赖精简与入口调整，当前版本 **1.0.0**。
> 逐版本变更见 [CHANGELOG.md](CHANGELOG.md)。

仓库只稀疏检出 `src/` 目录（上游 `releases/` 等历史产物不带下来）。

## 相对上游 1.6.1 的改动（概览）

1. **XSS 修复**：8 处未转义 HTML 汇点改为先经 `twcEsc()` 转义再输出（详见下节）；
2. **jQuery 1.12.4 → 3.7.1**：覆盖 CVE-2019-11358（原型污染）、CVE-2015-9251（跨域 ajax）、
   CVE-2020-11022 / CVE-2020-11023（htmlPrefilter XSS）；
3. **移除移动端**：删除 `index.mobile.html`、jQuery Mobile 1.3.2/1.4.5、移动版脚本与样式（约 700 KB），
   只保留桌面版；工具条的「移动版」入口和 UA 自动跳转一并去掉；
4. **版本号 1.0.0**：关于对话框与底部状态栏统一显示 `1.0.0`，去掉构建时间码与版权行；
5. **入口改为 plus.html**：与「同目录下 index.html 为 Transmission 官方 UI」的部署方式对齐，
   工具条「原版UI」按钮指向 `index.html`（官方 UI），不再引用不存在的 `index.original.html`；
6. **重写自动更新检查**：指向本仓库（`Cye3s/transmission-web-control-new`）的 GitHub latest release，
   按 tag 与 `system.version` 对比（不再用旧版的日期比较）；release 名称与正文经 `twcEsc` 转义后展示，
   支持忽略指定版本；关于对话框中的 ronggang 链接（wiki/更新/PT助手/捐赠）已移除，只保留本仓库主页；
7. **修复「原版UI」图标**：`transmission.png` 从 54×54 缩为 16×16，不再被按钮裁切；
8. **删除无用旧库**：`ua-parser.min.js`（连同两处 Firefox<60 兼容分支）、未使用的 `json2.min.js`。

EasyUI 1.5.4 等其它依赖保持上游原样，未升级。

## 为什么要修 XSS

TWC 在渲染以下字段时直接拼 HTML，没有做转义：

| # | 位置 | 攻击输入来源 | 后果 |
|---|---|---|---|
| 1 | 种子列表名称 / tooltip（`getTorrentNameBar`） | 种子名称、warning、errorString | 种子名即可注入脚本 |
| 2 | 种子详情"描述"（comment） | `.torrent` 的 comment（做种者可任意填写） | 加入种子、打开详情即触发 |
| 3 | 种子详情面板 name / creator / errorString（统一出口的 fallback） | 做种者 / tracker 错误文本 | 与第 2 条同源，详情页另一路渲染 |
| 4 | 用户标签名 | 本地标签配置 | 标签名注入 |
| 5 | 左侧 tracker 树节点文本 | tracker 名称（来自 announce URL） | tracker 名注入 |
| 6 | 文件列表 name 列 | 种子内文件名 | 文件名注入 |
| 7 | peers 表 client（客户端）列 | 对端握手时自报的客户端字符串 | 与恶意 peer 互联即触发 |
| 8 | tracker 表 announce / 上次返回结果列 | announce URL / tracker 返回文本 | 恶意 tracker 注入 |

其中 2、3、7 对 PT 场景最现实：comment / creator 由做种者控制，peer 客户端串在握手时就可控；只要列表/详情/peers 页被渲染就会在**已登录的 Web UI 会话**里执行脚本，进而可通过 RPC
改 `download-dir`、用 `torrent-add` 往 `~/.config/autostart` 写启动项实现持久化。

## 修了什么

在两个文件头部加入转义函数，并把上述 8 个汇点改为先转义再输出：

```js
function twcEsc(s){s=(s==null?"":String(s));return s.replace(/&/g,"&amp;").replace(/</g,"&lt;")
 .replace(/>/g,"&gt;").replace(/"/g,"&quot;").replace(/'/g,"&#39;");}
```

- `src/tr-web-control/script/system.js` —— 源码版
- `src/tr-web-control/script/min/system.min.js` —— 页面实际加载的压缩版

两份必须都改：`plus.html` 引用的是 min 版，只改源码版等于没改。

完整逐版本变更与验证结论见 [CHANGELOG.md](CHANGELOG.md)。

## 部署

TWC 是纯静态文件，替换后刷新浏览器即生效，不需要重启 Transmission。入口为 `plus.html`，
与官方 UI `index.html` 并存。因为本版本**删除**了文件（移动版、旧 jQuery 等），请整体覆盖目录。

**两种放法，推荐 A**：

- **A. 放进 Transmission 官方 web 目录（推荐）**——不改任何服务配置，复制文件即可，
  普通用户最容易上手；
- **B. 独立目录 + `TRANSMISSION_WEB_HOME`**——需要改 systemd 配置，属于进阶用法，
  优点是本项目文件与 Transmission 完全隔离。

### 权限与属主（重要）

**属主改为与 Transmission 运行用户相同，并且只读**——不要用 `root`，也不要给写权限。
下面以 Transmission 4.x 的固定路径为例（`/usr/share/transmission/public_html`）：

```bash
# 1. 查出 Transmission 实际运行用户（不同发行版不同）
systemctl show -p User transmission-daemon     # Debian 通常是 debian-transmission，Arch/Fedora 是 transmission

# 2. 属主改为同一个用户/组（以 Arch/Fedora 的 transmission 为例，Debian 系换成 debian-transmission）
sudo chown -R transmission:transmission \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html

# 3. 去掉所有写权限，只保留读（文件 444、目录 555）
sudo chmod -R a-w \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html
sudo chmod -R a+rX \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html
```

这样做的原因：

- **最小权限**：即使 Web UI 存在 0day 被利用，攻击者拿到的也是 `transmission` 进程身份，
  对静态目录**只有读权限**——无法写入或替换 JS、无法落持久化文件，影响被限制在进程内，
  **不会波及整机**；
- **不用 root**：文件属主不是 root，避免攻破进程后顺带获得 root 属主文件的改写路径；
- **维护成本为零**：Transmission 只读不写这些文件，属主设成它不影响任何功能。

> 更新本项目文件时用 `sudo` 覆盖即可（root 不受属主限制），覆盖后**重新执行一次第 2、3 步**，
> 更新完仍然是 `transmission` 属主 + 只读状态。

#### 需要写权限的部分：落在数据目录，不在 web 目录

Web UI 里的"修改下载目录""重命名文件"等操作，是**通过 Transmission RPC 发起**的，
真正执行写入的是 `transmission` 进程，写的是下载目录与 Transmission 配置目录——
**本项目静态文件始终只需要只读**，给 web 目录加写权限没有意义，只会扩大攻击面。

需要写权限的目录按下表配置（以最小可用为原则）：

| 目录 | 谁写 | 建议权限 | 说明 |
|---|---|---|---|
| web 静态目录（本项目） | 只读 | `transmission` 属主，文件 444 / 目录 555 | 改 JS 也需 root，攻破进程也改不了 |
| 下载目录（含改名） | transmission | `transmission` 属主，`750`（owner rwx） | 不要 `777`，不要 root 属主+`a+w` |
| 配置目录（`settings.json`、`torrents/`、`resume/`、`stats.json`） | transmission | `transmission` 属主，`700` | 保存下载目录设置、会话状态 |

```bash
# 示例：Debian 系（按实际路径与用户名调整）
sudo chown -R debian-transmission:debian-transmission /srv/downloads
sudo chmod -R u+rwX,go-rwx /srv/downloads          # 750
sudo chown -R debian-transmission:debian-transmission /var/lib/transmission-daemon
sudo chmod -R u+rwX,go-rwx /var/lib/transmission-daemon   # 700
```

最小权限要点：

- daemon **不要用 root 运行**（发行版默认即 `transmission` 用户，保持默认）；
- 下载目录 / 配置目录**只给 transmission 属主读写**，不要 `777`、不要 `chmod -R a+w`；
- 不要给 `transmission` 用户 `sudo`、不要加入 `root`/`wheel` 等特权组；
- 如果希望 UI 能把新任务建到某个目录，那个目录必须对 transmission 可写——这属于**数据目录**，
  与 web 目录无关。

这样即便 Web UI 出现 0day 被利用，攻击面也只能落在 transmission 用户自己的下载/配置目录内，
拿不到 web 目录的写权限，也无法借 root 属主文件或 sudo 提权，**不会波及整机**。

### Linux（发行版路径，A 方案，推荐）

**注意：官方 web 目录名随 Transmission 大版本变化，先确认再放：**

| Transmission 版本 | web 根目录 | 说明 |
|---|---|---|
| **4.x（当前）** | `/usr/share/transmission/public_html` | 4.0 起改名（源码 `web/public_html` 装到 `share/transmission/public_html`） |
| 3.x / 2.94 | `/usr/share/transmission/web` | 老路径 |

```bash
# 自查实际是哪个（哪个存在用哪个）
ls -d /usr/share/transmission/public_html 2>/dev/null \
  || ls -d /usr/share/transmission/web 2>/dev/null

# 以包管理查询也可确认（按发行版选一条）
pacman -Ql transmission-cli | grep -E 'public_html|/web/'
dpkg -L transmission-daemon | grep -E 'public_html|/web/'
```

| 发行版 | Transmission 运行用户（默认） |
|---|---|
| Debian / Ubuntu | `debian-transmission` |
| Arch / Manjaro | `transmission` |
| Fedora / RHEL / Rocky | `transmission` |

```bash
# Manjaro/Arch + Transmission 4.x（固定路径；3.x/2.94 换成 /usr/share/transmission/web）
sudo rsync -a --delete src/tr-web-control/ \
  /usr/share/transmission/public_html/tr-web-control/
sudo cp src/plus.html /usr/share/transmission/public_html/plus.html

sudo chown -R transmission:transmission \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html
sudo chmod -R a-w \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html
sudo chmod -R a+rX \
  /usr/share/transmission/public_html/tr-web-control \
  /usr/share/transmission/public_html/plus.html
```

（`sudo` 因为该目录属 root；Debian 系把 `transmission` 换成 `debian-transmission`。
**不改任何服务配置**，刷新浏览器即可。）

> **关于 `--delete`**
> - **作用**：让目标目录与源 `tr-web-control/` 完全一致——源里已删除的文件
>   （如旧版移动端页面、`ua-parser.min.js`）在目标目录也会被删除，从 1.6.1 升级上来时能清掉残留。
> - **范围**：只影响 `public_html/tr-web-control/` 这一层。`public_html` 下的官方 `index.html`、
>   以及单独 `cp` 过去的 `plus.html` 都不在 rsync 目标内，不会被删。
> - **什么时候去掉**：`tr-web-control/` 里还放了自己的主题、插件等文件时必须去掉，否则会被一并删除；
>   去掉后 rsync 只覆盖和新增，旧文件会一直留在目标目录（不影响运行，需自行清理）。
> - **建议**：首次部署可保留；不确定时先加 `--dry-run` 看清单：
>   `sudo rsync -a --delete --dry-run src/tr-web-control/ /usr/share/transmission/public_html/tr-web-control/`

> **升级不会被覆盖**：包管理只会替换/删除**包内文件**，本项目新增的 `plus.html`
> 与 `tr-web-control/` 目录不属于包，`apt/pacman/dnf upgrade` 不会动它们（实测可行）。
> 唯一的变数是**大版本改目录名**（4.0 把 `web` 改成 `public_html`）：升级后确认一次路径，
> 旧目录若还在，新路径下再覆盖一次即可；不需要时旧目录可自行清理。

### Linux（独立目录，B 方案，进阶）

```bash
sudo mkdir -p /opt/tr-web-control
sudo rsync -a --delete src/tr-web-control/ /opt/tr-web-control/tr-web-control/
sudo cp src/plus.html /opt/tr-web-control/plus.html
sudo chown -R transmission:transmission /opt/tr-web-control
sudo chmod -R a-w /opt/tr-web-control
sudo chmod -R a+rX /opt/tr-web-control
```

（B 方案的目录完全由本项目管理，保留 `--delete` 更干净，没有误删风险。）

systemd 里加环境变量（不修改 Transmission 自带 unit 文件）：

```ini
# /etc/systemd/system/transmission-daemon.service.d/webui.conf
[Service]
Environment=TRANSMISSION_WEB_HOME=/opt/tr-web-control
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart transmission-daemon
# 访问 http://<host>:9091/plus.html
```

### Docker（如 linuxserver/transmission）

```yaml
services:
  transmission:
    volumes:
      - /volume1/docker/tr-web-ui:/web          # 本项目文件放这里
    environment:
      TRANSMISSION_WEB_HOME: /web
```

> 不依赖镜像内置的 web 路径（4.x 是 `/usr/share/transmission/public_html`，3.x 是 `.../web`）：
> `TRANSMISSION_WEB_HOME` 指到自己的挂载点即可（上例为 `/web`）。

```bash
# 容器以 PUID:PGID 运行（linuxserver 默认 abc=911:911，
# 常见配置是 PUID=1026 PGID=101，以你自己的 compose 为准）
sudo chown -R 1026:101 /volume1/docker/tr-web-ui
sudo chmod -R a-w /volume1/docker/tr-web-ui
sudo chmod -R a+rX /volume1/docker/tr-web-ui
```

### Windows

Web UI 由 `transmission-daemon` 提供（Qt 图形客户端没有内置 Web 服务）。两种放法：

```powershell
# A. 系统安装目录（需要管理员权限，推荐——不用改服务配置）
# 目录名随版本：4.x 为 public_html，3.x/2.94 为 web，放前先看一眼
Copy-Item -Recurse -Force .\src\tr-web-control 'C:\Program Files\Transmission\public_html\'
Copy-Item -Force .\src\plus.html 'C:\Program Files\Transmission\public_html\'

# 或 B. 独立目录 + 用户环境变量（无需管理员）
$env:TRANSMISSION_WEB_HOME = 'D:\apps\tr-web-control'
```

Windows 下 `Program Files` 目录默认仅管理员可写，普通用户与 service 账户只读访问——效果与上面的
“只读”要求一致，无需额外设权限。访问 `http://127.0.0.1:9091/plus.html`。

> 注意：**不要直接双击 plus.html 用 file:// 打开**——页面需要通过 HTTP 加载翻译与模板，
> file:// 下 Firefox/Chrome 会拦截这些请求，表现为界面半初始化、对话框空白。
>
> `Copy-Item -Force` 是覆盖式复制，**不会删除**目标目录里的旧文件；从旧版本升级时若要清理残留
> （如已从项目移除的移动端目录），需手动删除目标目录中多余的文件。

### 与 Transmission 升级的关系

- 本项目是**纯前端静态文件**，与 Transmission 二进制无绑定，**日常小版本升级不影响本项目**；
- 本项目文件是**额外文件**，不属于发行版包，`apt/pacman/dnf upgrade` **不会删除它们**，
  直接放官方目录也不会因升级丢文件（已实测）；
- 唯一需要留意的是 **大版本改目录名**：4.0 把 `web` 改成了 `public_html`；升级后确认一次路径，
  若新路径下没有本项目文件，重新覆盖一次即可（幂等，纯静态无状态），覆盖后重复 chown/chmod 两步；
- 例外：若 Transmission **大版本**（如 4.x → 5.x）改动 RPC 接口或 Web UI 约定导致冲突，
  **本项目会跟进升级适配**——届时在 [CHANGELOG.md](CHANGELOG.md) 发布对应版本；
- 部署后可用这条命令确认文件是**本项目版本**而非官方/旧版：

```bash
grep -c 'twcEsc' /path/to/web/tr-web-control/script/system.js   # 应 > 0
```

浏览器刷新即可：`plus.html` 引用的脚本带 `?v=` 版本参数，普通刷新就会取到新版；
若仍显示旧界面，再 Ctrl+F5 强制刷新。

## 验证

1. 列表、详情、文件、tracker、标签页显示正常；
2. 用名称为 `"><img src=x onerror=alert(1)>` 的种子（或把某测试种子的 comment 改成同样内容）验证：
   列表/详情应显示为**纯文本**，不弹 alert。

## 已知残留风险

- **EasyUI 1.5.4**（2018 年）保持上游原样：未见公开 CVE，但属于老组件，升级到 1.10 需重做主题与部分组件行为，未做；
- 其它前端依赖同样未升级：jquery.form（2014，种子文件上传用）、FileSaver、clipboard.js、webui-popover、Base64；
  这些只用于页面内小功能，未见公开 CVE，但不在维护状态；已删除未使用的 json2、ua-parser 及全部移动端文件；
- XSS 只覆盖上面列出的 8 个汇点，不保证 UI 其它位置没有同类问题；
- 上游已归档，不会有官方修复；本仓库为独立维护版本。

## 回滚

`git revert` 本仓库的修复提交，或用上游 1.6.1 的同名文件覆盖回去即可。

## 许可与致谢

原项目版权与许可见仓库内 `LICENSE`（保持上游原样）。
感谢 ronggang 及 TWC 的所有历史贡献者。
