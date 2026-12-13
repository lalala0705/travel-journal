# 途中 · 个人旅行杂志

面向手机和电脑的生活方式杂志网页，包含年度封面、图文精选、十二座城市目录、主题筛选和城市篇章弹窗。

## 当前内容

这是视觉初稿。图片为 Unsplash 远程示意摄影，不代表作者拍摄或实际旅行地点；标题为编辑选题，尚未加入真实游记和出行日期。城市目录来自作者提供的目的地。

## 本地查看

直接用浏览器打开 `dist/index.html`。无需安装依赖。示意图片需要联网加载。

## 发布到 GitHub Pages

1. 把本项目的 `dist/`、`.github/` 和本说明放到仓库根目录。
2. 仓库 Settings → Pages → Build and deployment → Source 选择 GitHub Actions。
3. 到 Actions → Deploy travel magazine → Run workflow，选择 main 并运行。
4. 等待工作流成功，通过 github-pages 环境显示的实际地址访问。

后续推送到 main 会自动触发发布。只发布 `dist/`，不发布本地 Git 配置和其他文件。

## 后续更新

- 首页与精选文案：编辑 `dist/index.html`。
- 城市目录与篇章弹窗：编辑 `dist/app.js`。
- 样式：编辑 `dist/style.css`。
- 自己的照片建议先缩小并压缩，放在 `dist/images/`，在 HTML 中使用相对路径 `images/照片名.webp`。同时修改替代文本和示意标记。
- 当前没有上传后台或在线编辑器；修改文件并提交后发布。需要手机直接编辑与发布时，可以后续接入内容管理系统。

网页展示图不替代原图备份。删除手机原图前，请另外保存可验证的独立备份。

## 检查

运行 `node --check dist/app.js` 验证 JavaScript 语法。
