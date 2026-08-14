# 天天提示生成器

每天一条今日好运提示：宜与忌、幸运数字、幸运颜色、星座/生肖守护。截图即分享。

## 功能

- 随机生成当日提示（宜 X，忌 Y 模板库）
- 幸运数字（1–9）、幸运颜色（9 种基础色）
- 星座 / 生肖默认随机，可手动切换
- 截图友好设计：底部提示「长按保存，分享你的今日好运！」

## 线上访问

- GitHub Pages：https://fanhan3927.github.io/daily-tip-generator/
- 本地使用：双击 `index.html` 直接打开

## PWA（离线可用）

站点是完整 PWA，支持安装到手机/桌面（添加到主屏幕）并离线使用：

- `manifest.webmanifest`：应用清单（图标、主题色、独立窗口模式）
- `sw.js`：Service Worker，导航请求 network-first、静态资源 cache-first
- 首次访问后自动缓存全部资源，断网仍可打开
- 更新内容后推送即可，SW 会在下次访问时自动更新

## SEO

- Open Graph / Twitter Card 分享卡片（`og-image.png` 1200x630）
- 结构化数据 JSON-LD（WebApplication）
- canonical、theme-color、语义化 meta

## 绑定自定义域名（CNAME）

暂无域名时跳过即可。以后获得域名后，按 `CNAME.example` 内的三步说明操作：

1. 域名服务商处添加 DNS（子域名用 CNAME → `fanhan3927.github.io`；根域名用 4 条 A 记录 `185.199.108.153` 等）
2. 将 `CNAME.example` 改为 `CNAME` 并写入你的域名，提交推送
3. GitHub Pages 自动签发 HTTPS 证书

## 技术

单文件 HTML + CSS + 原生 JavaScript，零依赖、零构建，可部署到任意静态托管。
