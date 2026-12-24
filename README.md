# BROKE WORKS

Nick 的个人作品集。Go for BROKE!

以幻灯片形式展示摄影、海报、平面设计和 River Records 等作品，并收录一份 PBL 项目研究报告。

## 本地浏览

在仓库目录启动静态服务器：

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

在浏览器打开 <http://127.0.0.1:8000/>。使用方向键或页面箭头浏览作品；页面默认每 5 秒自动播放，可以点击左下角按钮暂停。

## 内容维护

- `index.html`：作品集页面、作品顺序和幻灯片设置。
- `images/recovered/`：作品图片，页面直接引用仓库内的文件。
- `PBLPaper/`：PBL 研究报告及配图。
- `vendor/reveal.js/`：页面使用的 reveal.js 6.0.2 运行资源及第三方许可证。

添加或替换图片时，把文件放入图片目录，再更新 `index.html` 中的相对路径。研究报告可以从页面中的链接进入，也可以直接访问 `PBLPaper/`。

## 部署

这是静态网站，无需安装 npm 依赖或构建。将仓库根目录部署到静态托管服务即可；使用 GitHub Pages 时，发布目录选择仓库根目录。`.nojekyll` 用于直接发布静态文件。

## 使用的框架

幻灯片由 [reveal.js](https://github.com/hakimel/reveal.js) 6.0.2 提供。框架及其依赖的许可证保留在 [vendor/reveal.js](vendor/reveal.js/README.md) 中。
