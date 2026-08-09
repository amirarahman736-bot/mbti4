# 干饭人格 MBTI

这是可直接部署到 GitHub Pages 的静态网页版本，无需安装依赖或执行构建命令。

## 目录结构

```text
index.html              页面入口
js/app.js               页面逻辑与交互
css/style.css           页面样式与动画
images/                 PNG 图片资源
svg/                    SVG 页面及组件资源
README.md               部署说明
.nojekyll               禁用 Jekyll 资源处理
```

## GitHub Pages 部署

1. 新建 GitHub 仓库。
2. 将本目录中的全部文件和文件夹上传到仓库根目录。
3. 打开仓库的 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/ (root)`，然后保存。
6. 等待 GitHub Pages 完成部署后，访问页面提供的地址。

## 本地预览

可直接双击 `index.html`。也可以在本目录启动任意静态文件服务器，例如：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080/`。

## 注意事项

- 请保持现有目录结构，否则图片和 SVG 路径会失效。
- 页面使用浏览器 `localStorage` 保存测试答案。
- 字体通过 Google Fonts 加载；网络不可用时会自动使用系统中文字体。
