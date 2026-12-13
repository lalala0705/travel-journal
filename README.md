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
- 作者工作台：打开网站下方“写一篇手记”，或访问 `studio.html`。照片在当前浏览器压缩处理、自动排版，不上传。
- 草稿使用 IndexedDB 自动保存，仅限当前设备与浏览器。支持标题、日期、回忆、正文、照片说明、封面、排序、展示勾选及宽屏/手机预览。
- “整理成手记草稿”仅按用户提供的文字生成标题与分段，不调用 AI 或识别照片。
- 导出 JSON 草稿可备份和导入其他设备；导出 HTML 可离线阅读。HTML 仅含勾选照片，JSON 包含本篇所有展示图。
- 本机模式没有作者登录、云端同步或在线发布；任何访问者都可在自己的浏览器使用编辑器，互相看不到草稿。
- 本篇最多 30 张照片，每张原文件上限 20 MB，展示图长边最多 1800 像素。本篇压缩数据约 28 MB 上限。HEIC/RAW 等需先转为 JPG。
- 初次打开工作台与导出 HTML 时需要联网读取站点样式。请使用已部署的 HTTPS 地址，不要直接双击 studio.html。

网页展示图不替代原图备份。删除手机原图前，请另外保存可验证的独立备份。

## 检查

运行 `node --check dist/app.js` 验证 JavaScript 语法。

作者工作台检查：`node --check dist/studio.js` 和 `node --test tests/studio-core.test.cjs`。
