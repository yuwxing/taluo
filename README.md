# 午后发呆塔罗

78 张塔罗牌占卜与入门静态站点。

## 页面

- `index.html` — 首页（女巫立绘 + 塔罗入门知识卡 + 五个入口）
- `meanings.html` — 牌面解读（22 张大阿尔卡纳正逆位关键词、小阿尔卡纳规律）
- `assets/` — 牌面插画、缩略图、首页素材与图标
- `tarot_78.json` — 78 张牌库数据
- `tarot-config.js` — AI 解读接口配置（默认本地文案）

## 本地预览

```bash
python -m http.server 8080
```

然后打开 http://127.0.0.1:8080/ 。

## 部署

纯静态站点，可直接接入 Cloudflare Pages / GitHub Pages 等静态托管，无需构建步骤。
当前线上地址：https://ai-wego.top/leisure/tarot/
