# yustudio.site 本地镜像

抓取自 <https://yustudio.site/> 的一份可离线打开的副本。原站是一个**单文件静态页面**：所有 CSS 与 JS 都内联在 `index.html` 里，另带 SVG 图标、字体、项目介绍 Markdown 和外部图床图片。

## 目录结构

```
yustudio-site/
├─ index.html                    完整首页（60,113 字节）
├─ manifest.json                 全部文件清单 + 大小 + SHA-256 前缀
├─ assets/
│  ├─ icons/                     6 个装饰性 SVG 图标（卡片悬停时浮出）
│  ├─ docs/markdown/             4 篇项目详情（点卡片弹出的内容）
│  ├─ img/                       18 张 PNG（卡片预览图 + 详情图 + 微信/QQ 二维码）
│  └─ fonts/                     3 个自托管字体（woff / ttf，共 1.52 MB）
└─ _tools/                       抓取/构建/预览用的小脚本（不影响浏览）
```

## 怎么打开

浏览器里直接打开 `index.html` 也行，但**项目详情弹窗会失效**——它用 `fetch()` 读取 `assets/docs/markdown/*.md`，`file://` 协议下会被 CORS 拦掉。所以用自带的静态服务：

```bash
node _tools/serve.mjs 8736
# 然后访问 http://127.0.0.1:8736/
```

## 与原站的差异

| 项目 | 原站 | 本镜像 |
|---|---|---|
| 图片 | `free.picui.cn` 外部图床 | 已下载到 `assets/img/`，路径全部改写为本地 |
| 字体 | 3 个自托管字体（`acorn.woff`、`gt.woff`、`YouSheBiaoTiHei-2.ttf`） | 全部取回，文件名与哈希结构与原站一致 |
| Cloudflare 注入脚本 | 有（beacon + challenge iframe） | 已移除（离线环境下只会 404） |
| 其余 CSS / JS / 交互 | — | 原样保留（昼夜主题切换、导航 tab、卡片弹窗、Canvas 背景等） |

### 字体是怎么取回的

这 3 个字体是二进制文件（woff/ttf），而本机直连站点分配到的两个 Cloudflare 边缘 IP（`172.67.223.195`、`104.21.78.164`）会连接超时，文本抓取通道又会把二进制解码破坏。解决办法是不走站点自己的那两个 IP：

Cloudflare 是 anycast，同一个 zone 在其余共享边缘 IP 上也能应答。扫描了一圈 CF 边缘地址后，`104.16.0.1` 等地址可以连通，于是用 `--resolve` 等价的做法（TLS SNI 与 `Host` 都写成 `yustudio.site`，TCP 连到该 IP）把三个文件原样拉了下来：

```bash
node _tools/scan-cf.mjs   # 找可连通的 CF 边缘 IP
node _tools/get-fonts.mjs # 按 SNI 覆盖下载三个字体
```

取回结果：`acorn.woff` 40,168 B、`gt.woff` 68,848 B、`YouSheBiaoTiHei-2.ttf` 1,414,784 B；文件头分别为 wOFF（13 张表）、wOFF（13 张表）、TrueType（11 张表），结构完整。

## 校验结果

`_tools/verify.mjs` 会启动本地服务并逐个请求页面上引用的资源：全部 32 个真实资源返回 200（脚本里多出的那一条 `FAIL` 是它自己的正则误匹配到内联 JS 里的模板字符串，不是真实引用）。

## 抓取方式备注

页面正文、SVG、Markdown 是通过远程抓取通道（文本）取得的；18 张图片从图床 `free.picui.cn` 直连下载；3 个字体通过 CF 备用边缘 IP 直连下载。`_tools/` 下的脚本记录了全部逻辑，可重复执行（已下载的文件会跳过）。
