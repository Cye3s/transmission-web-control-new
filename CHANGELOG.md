# 更新日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 格式。

> 发版提示：发布新版本时，把对应段落复制到 GitHub Release 正文即可——
> Web UI 顶部"更新提示"弹层展示的正是 Release 的名称与正文。

## [1.0.0] - 2026-12-03

基于 [ronggang/transmission-web-control](https://github.com/ronggang/transmission-web-control)
`master`（`054e2ed`，最后版本 1.6.1，上游已于 2025-06 归档）的第一个独立版本。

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

### 移除（Removed）

- 移动端整套 UI（`index.mobile.html`、jQuery Mobile 1.3.2 / 1.4.5、
  `system.mobile.js(.min)`、移动版样式，合计约 700 KB）及工具条「移动版」入口、UA 自动跳转；
- 上游 About 对话框中的 ronggang 项目链接（wiki / 检查更新 / PT 助手 / 捐赠），
  仅保留本仓库主页；
- `ua-parser.min.js` 及两处 Firefox<60 兼容分支（注释自述"新版本已无此问题"）；
- `json2.min.js`（全项目 0 引用）。

### 验证

- `node --check` 通过（system.js 与 min 版）；
- Firefox 153（Marionette 驱动真机）与 Chromium 双浏览器：
  布局 / 主题下拉 / 关于对话框 / 搜索框 / 原版UI 图标均正常，无 404、无 JS 报错；
- XSS payload（`"><img src=x onerror=…>`）实测 8 个汇点全部渲染为纯文本，
  无 img/script 元素创建、onerror 未触发。

## 上游历史（Transmission Web Control 1.6.1 及更早，维护者 ronggang）

### 2018.03.30 v1.5.1-update2
* 修复
	* 修复种子列表字段顺序调整后，格式显示错位的BUG; Fixed #169 #170
	* 修复种子属性中的文件列表及服务器列表按钮的提示文本；
	* 修复在种子列表中右键“复制保存目录到剪切板”功能；#171

* 增加
	* 增加 “恢复界面默认设置” 功能；
	* 种子属性页面增加 “复制下载路径” 功能；#171

* 调整
	* 更新几个图标

### 2018.03.29 v1.5.1-update1
* Fixed #165 #166 #167 #168

### 2018.03.28 v1.5.1
#### 注意：从该版本起将启用新的更新地址，请重新下载安装脚本。

https://github.com/ronggang/transmission-web-control/blob/master/release/install-tr-control.sh

* [-] 删除 master 下的 src.tar.gz 文件，以后本仓库下不再保存打包文件；

* [!] 修复剩余时间排序错误的BUG；Fixed #161；
* [!] 修复在其他语言中，参数窗口内容显示错位的BUG；Fixed #158
* [!] 修复参数配置“启用时间段限制”点击时，时间输入框状态没有更新的BUG；

* [*] 更新安装脚本，包文件地址指向新的仓库；
* [*] 恢复显示BT服务器列表，增加参数可以设置；Close #161

* [+] 增加界面状态记忆功能，取消“自动显示种子属性”功能；
* [+] 增加额外参数设置选项，用于配置一些Tr本身功能之外的参数；
* [+] 增加“复制保存目录到剪切板”功能，用于复制当前已选中的种子保存目录；

### 2018.03.12 v1.5.0-Beta
* 修复
	* 修复几个对话框在暗色主题下标题看不清楚的BUG
	* 修复切换导航后未能清除之前的选择，导致误删除的BUG；Fixed #48 #152
	* 修复多个Tracker显示不正常的问题；Fixed #146
	* 修复移动设备上翻页按钮无法显示的BUG
	* 修复删除种子后没有清除已选中内容状态的BUG
	* 批量添加Tracker时，限制重复的内容；Close #146

* 删除
	* 删除老版本的安装脚本及安装包

* 更新
	* 更换新Logo，同时在暗色主题下使用白色Logo。
	* 更新安装说明Wiki链接
	* 更新导航栏所有图标，以更好的适配其他主题；

* 新增
	* 重新整理关于页面，增加相关链接；
	* 在config.js中增加是否显示BT服务器参数（没有界面配置）；
	* 关于页面增加 PT助手（https://github.com/ronggang/PT-Plugin） 链接；
	* 安装脚本添加目录参数
	* 种子列表增加列“最近活动时间”；Close #148

### 2018.02.08 v1.4.1
- [+] 增加允许一次增加多个Tracker； #105 #116
- [+] 增加几个EasyUI官方主题样式；

### 2017.11.08
- [+] 增加分享率颜色显示； #14
- [+] 增加 `trackers` 栏，用于显示当前服务器列表； #86
- [+] 增加 `保存目录` 栏；
- [+] 恢复检测更新代码；
- [+] 增加 Changelog.md；

### 2017.10.14
- [!] 修复 #94 中移动UI文字内容显示问题；
- [!] 修复因Cookie引起的界面无法正常显示的问题； #83
- [-] 删除Cookie依赖；
- [+] 增加新的安装脚本及更新方式。

### 2016-2017
- 更新了源程序的tar文件
- 修复英文界面的一些笔误
- 添加了http的安装方法
- 更新了install.sh的英文注释
- 更新了easyui到1.5.1和jquery到1.12.4 By -- @balonik
- 修复问题 #20, #21, #23, #39, #40, #43, #44, #53 By -- @balonik
- 替换了一些中文注释为英文注释.
- 修复问题 #77, #81 （如果载入错误，请清空cookies。） By -- @balonik
- 种子列表数修改为最多300，同时也可修改config.js中的"pagination:true" 为"pagination:false"来显示所有种子。 By -- @balonik
