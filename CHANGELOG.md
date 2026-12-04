# 更新日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 格式。

> 发版提示：发布新版本时，把对应段落复制到 GitHub Release 正文即可——
> Web UI 顶部"更新提示"弹层展示的正是 Release 的名称与正文。

## [1.0.0] - 2026-12-03

基于 [ronggang/transmission-web-control](https://github.com/ronggang/transmission-web-control)
`master`（`054e2ed`，最后版本 1.6.1，上游已于 2025-06 归档）的 **src 代码**修改而来。

### 安全（Security）

**修复 8 处存储型 XSS**（未转义直接拼 HTML，统一经 `twcEsc()` 转义后再输出）：

| # | 位置 | 攻击输入来源 |
|---|---|---|
| 1 | 种子列表名称 / tooltip（`getTorrentNameBar`） | 种子名称 / warning / errorString |
| 2 | 种子详情"描述"（comment） | `.torrent` 的 comment（做种者可控） |
| 3 | 种子详情面板 name / creator / errorString | 做种者 / tracker 错误文本 |
| 4 | 用户标签名 | 本地标签配置 |
| 5 | 左侧 tracker 树节点文本 | tracker 名（announce URL） |
| 6 | 文件列表 name 列 | 种子内文件名 |
| 7 | peers 表 client（客户端）列 | 对端握手自报的 clientName |
| 8 | tracker 表 announce / 上次返回结果列 | announce URL / lastAnnounceResult |

`src/tr-web-control/script/system.js`（源码版）与 `script/min/system.min.js`
（页面实际加载的压缩版）两份同步修改，缺一不可。

**jQuery 1.12.4 → 3.7.1**，覆盖 CVE-2019-11358（原型污染）、
CVE-2015-9251（跨域 ajax）、CVE-2020-11022 / CVE-2020-11023（htmlPrefilter XSS）。
上限为 3.7.1 的原因：EasyUI 1.5.4 大量使用 jQuery 4 已移除的
`.bind()` / `.unbind()` / `.delegate()`，升 4.x 必须连带重做 EasyUI。

**更新提示内容转义**：release 名称与正文改为经 `twcEsc` 转义后展示
（上游实现为未转义直接 `.html()`，本身即一处注入点）。

### 变更（Changed）

- 版本号 1.6.1 → **1.0.0**：关于对话框与底部状态栏一致显示 `Web Control: 1.0.0`
  （Transmission 版本与 RPC 版本保留在状态栏），去掉构建时间码与版权行；
- 入口 `index.html` → **`plus.html`**：与"同目录官方 `index.html` 并存"的部署方式对齐；
  工具条「原版UI」按钮指向官方 `index.html`（原 `index.original.html` 从不存在，点击 404 空白）；
- 自动更新检查重写：查询本仓库 latest release，按 tag（去 `v` 前缀）与
  `system.version` 严格对比，替代上游的构建日期比较；支持"忽略这个版本"。

### 修复（Fixed）

- 「原版UI」按钮图标：`transmission.png` 54×54 缩为 16×16，不再被按钮裁切。
- **种子属性面板不显示数据（文件 / 服务器 / 用户列表全为空）**：
  - `updateCurrentPageDatas` 用 jQuery 对象的 `.selector` 属性判断表格类型，该属性自 jQuery 3 起已移除，
    读取即 `TypeError`，中断整个填充流程；改为用 `attr("id")` 判断；
  - `fillTorrentBaseInfos` 对 `torrent.pieces` 无条件调用 `Base64.decode_bytes`，Transmission 未返回
    pieces（磁力元数据未就绪、校验中等）时抛错，同样中断后续列表填充；改为 pieces 缺失时跳过 piece 图渲染。
- 种子属性面板「设置」页 5 个数字输入框（`numberspinner`）宽度为 0、只剩上下箭头：
  这些控件在未选中的 tab（`display:none`）中初始化，EasyUI 量得 `outerWidth()=0` 并固化；
  改为显式 `style="width:120px"`，使宽度不再依赖初始化时的可见性。

### 移除（Removed）

- 移动端整套 UI（`index.mobile.html`、jQuery Mobile 1.3.2 / 1.4.5、
  `system.mobile.js(.min)`、移动版样式，合计约 700 KB）及工具条「移动版」入口、UA 自动跳转；
- 上游 About 对话框中的 ronggang 项目链接（wiki / 检查更新 / PT 助手 / 捐赠），
  仅保留本仓库主页；
- `ua-parser.min.js` 及两处 Firefox<60 兼容分支（注释自述"新版本已无此问题"）；
- `json2.min.js`（全项目 0 引用）；
- 上游遗留文件：`release/install-tr-control*.sh`（会覆盖本项目的安装脚本）、
  `.github/ISSUE_TEMPLATE.md`、`.tx/config`、`CHANGELOG-EN.md`。

### 验证

- `node --check` 通过（system.js 与 min 版）；
- Firefox 153（Marionette 驱动真机）与 Chromium 双浏览器：
  布局 / 主题下拉 / 关于对话框 / 搜索框 / 原版UI 图标均正常，无 404、无 JS 报错；
- XSS payload（`"><img src=x onerror=…>`）实测 8 个汇点全部渲染为纯文本，
  无 img/script 元素创建、onerror 未触发；
- 种子属性面板用本地模拟 RPC（1 个含 3 文件 / 1 tracker / 2 peers 的种子）验证：
  `pieces` 缺失与正常两种情况下列表均正常填充（3 / 1 / 2 行），32 个 piece 时 piece 图渲染 32 格；
  5 个数字输入框输入区正常（`.textbox-text` 不再是 0 宽）。