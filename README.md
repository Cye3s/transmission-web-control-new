# transmission-web-control（XSS 修复版）

> **来源说明**：本仓库是**独立仓库**，不是 GitHub 上的 fork 关系。
> 代码基线取自 [ronggang/transmission-web-control](https://github.com/ronggang/transmission-web-control)
> 的 `master`（`054e2ed`，最后版本 1.6.1，上游已于 2025-06 归档，不再维护），
> 在此基础上**仅做一项改动**：修掉 UI 中 5 处"未转义直接拼 HTML"造成的存储型 XSS。

除此之外的代码与上游 1.6.1 完全一致：未升级任何第三方库、未改动任何功能逻辑。
仓库只稀疏检出 `src/` 目录（上游 `releases/` 等历史产物不带下来）。

## 为什么要修

TWC 在渲染以下字段时直接拼 HTML，没有做转义：

| # | 位置 | 攻击输入来源 | 后果 |
|---|---|---|---|
| 1 | 种子列表名称 / tooltip（`getTorrentNameBar`） | 种子名称、warning、errorString | 种子名即可注入脚本 |
| 2 | 种子详情"描述"字段 | `.torrent` 的 comment（做种者可任意填写） | 加入种子、打开详情即触发 |
| 3 | 用户标签名 | 本地标签配置 | 标签名注入 |
| 4 | 左侧 tracker 树节点文本 | tracker 名称（来自 announce URL） | tracker 名注入 |
| 5 | 文件列表 name 列 | 种子内文件名 | 文件名注入 |

第 2 条最现实：PT 站点的 comment 字段不受审计，恶意 comment 不需要用户点击任何链接，
只要列表/详情被渲染就会在**已登录的 Web UI 会话**里执行脚本，进而可通过 RPC
改 `download-dir`、用 `torrent-add` 往 `~/.config/autostart` 写启动项实现持久化。

## 修了什么

在两个文件头部加入转义函数，并把上述 5 个汇点改为先转义再输出：

```js
function twcEsc(s){s=(s==null?"":String(s));return s.replace(/&/g,"&amp;").replace(/</g,"&lt;")
 .replace(/>/g,"&gt;").replace(/"/g,"&quot;").replace(/'/g,"&#39;");}
```

- `src/tr-web-control/script/system.js` —— 源码版
- `src/tr-web-control/script/min/system.min.js` —— 页面实际加载的压缩版

两份必须都改：`index.html` 引用的是 min 版，只改源码版等于没改。

完整改动清单、部署与验证步骤见 [修复说明.md](修复说明.md)。

## 部署

TWC 是纯静态文件，替换后刷新浏览器即生效，不需要重启 Transmission：

```bash
WEB=/usr/share/transmission/web    # 换成你的实际 web 根
cp src/tr-web-control/script/system.js         $WEB/tr-web-control/script/system.js
cp src/tr-web-control/script/min/system.min.js $WEB/tr-web-control/script/min/system.min.js
```

浏览器 Ctrl+F5 强刷。

## 验证

1. 列表、详情、文件、tracker、标签页显示正常；
2. 用名称为 `"><img src=x onerror=alert(1)>` 的种子（或把某测试种子的 comment 改成同样内容）验证：
   列表/详情应显示为**纯文本**，不弹 alert。

## 本分支不覆盖的残留风险

- jQuery 1.12.4 / EasyUI 1.5.4 / jQuery Mobile 1.x 仍为 2013–2016 年版本，存在已知 CVE，未升级；
- `index.mobile.html`（移动版）用的 `system.mobile.min.js` 未检出同类汇点，未打补丁；
- 上游已归档，不会有官方修复；此补丁只存在于本 fork 与自行部署的环境。

## 回滚

`git revert` 本仓库的修复提交，或用上游 1.6.1 的同名文件覆盖回去即可。

## 许可与致谢

原项目版权与许可见仓库内 `LICENSE`（保持上游原样）。
感谢 ronggang 及 TWC 的所有历史贡献者。
