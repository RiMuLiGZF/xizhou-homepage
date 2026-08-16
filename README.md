# 汐舟主页（xizhou-homepage）

个人主页 · v1.15.1（双皮肤单文件版：文艺风 + 科技风，可手动切换）

## 文件结构

- `index.html` — 主页本体（HTML/CSS/JS 全部内联，单文件）
- `404.html` — 404 兜底页
- `assets/` — 图片、字体、JS 库（全部本地引入）

## 部署

1. 把 `og:url` / `og:image` 中的 `https://[你的域名]/` 替换为真实域名（两处均需绝对 URL）。
2. 推送 `main` 分支，在 GitHub Pages 设置中选择从根目录部署。
3. 首页主题色、文案等均可在 `index.html` 内直接修改。

## 许可说明

- 标题字体「得意黑」（`assets/smiley-sans.woff2`）为 SIL OFL 开源协议。
- `assets/three.min.js` 为 MIT 开源库。
- 页面文案与图片为个人原创，版权归作者所有。
