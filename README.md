# DOUGEai 官网

DOUGEai 品牌官网：AI 算力聚合平台静态营销单页（深墨绿 + 薄荷渐变主题，零依赖、零构建）。

## 结构

```
index.html          页面（全部分区：Hero / 厂商墙 / 作品画廊 / 三能力 / 编程直连 / FAQ / CTA / 页脚）
assets/style.css    全部样式（响应式断点 1020 / 760 / 560）
assets/main.js      交互脚本（导航、画廊筛选、代码标签页、复制、入场动画、数字滚动）
```

## 本地预览

直接双击 `index.html` 即可，无需任何依赖；或起一个静态服务：

```
python -m http.server 8000
```

## 部署

- GitHub Pages：仓库 Settings → Pages → Deploy from branch → `main` / `(root)`。
- 其他静态托管（OSS、Vercel、Netlify 等）：上传本目录全部文件即可。

## 上线前替换

示例接口地址 `https://api.dougai.ai` 为占位符，购入正式域名后请全局替换（出现在 Hero 副文案、编程直连代码片段、三步接入与 FAQ 中）。

## 声明

文中出现的模型与品牌名称（OpenAI、Anthropic、Claude、GPT、Gemini、DeepSeek、Seedance 等）仅作兼容性说明，归各自权利人所有。
