# transmission-web-control-new

> **来源说明**：本仓库是**独立仓库**，不是 GitHub 上的 fork 关系。
> 代码基线取自 [ronggang/transmission-web-control](https://github.com/ronggang/transmission-web-control)
> 的 `master`（`054e2ed`，最后版本 1.6.1，上游已于 2025-06 归档，不再维护），
> 在此基础上**仅做一项改动**：修掉 UI 中 5 处"未转义直接拼 HTML"造成的存储型 XSS。

除此之外的代码与上游 1.6.1 完全一致：未升级任何第三方库、未改动任何功能逻辑。
仓库只稀疏检出 `src/` 目录（上游 `releases/` 等历史产物不带下来）。

## 相对上游 1.6.1 的改动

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

## 为什么要修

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

完整改动清单、部署与验证步骤见 [修复说明.md](修复说明.md)。

## 部署

TWC 是纯静态文件，替换后刷新浏览器即生效，不需要重启 Transmission。
入口为 `plus.html`，与同目录的官方 UI `index.html` 并存。因为本版本**删除**了文件（移动版、旧 jQuery、update 检查依赖等），请整体覆盖目录：

```bash
WEB=/usr/share/transmission/web            # 换成你的实际 web 根（官方 index.html 所在目录）
rsync -a --delete src/tr-web-control/ $WEB/tr-web-control/   # 若不想删多余文件，去掉 --delete
cp src/plus.html $WEB/plus.html
```

> 注意：**不要直接双击 plus.html 用 file:// 打开**——页面需要通过 HTTP 加载翻译与模板，
> file:// 下 Firefox/Chrome 会拦截这些请求，表现为界面半初始化、对话框空白。
> 本地快速测试请用 `transmission-daemon` + `TRANSMISSION_WEB_HOME`，访问 `http://127.0.0.1:9091/plus.html`。

浏览器 Ctrl+F5 强刷。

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
