# Haocheng Peng — Academic Website

精简的 Jekyll 学术主页：Biography、News、Publications、Experience 和 Services。没有导航栏、博客、评论系统或 JavaScript 框架；深色配色自动跟随系统设置。

## 本地预览

当前机器使用独立 Conda 环境 `haocheng-site`，不会修改系统 Ruby 或其他 Conda 环境。

```bash
./bin/site serve --host 127.0.0.1 --port 4000
```

打开 <http://127.0.0.1:4000/>。修改 `_config.yml` 或依赖后，需要重启预览进程。

只编译：

```bash
./bin/site build
```

其他已配置 Ruby 3.1+ 的机器：`bundle install`，然后 `bundle exec jekyll serve`。本项目不再依赖 Docker、Node、Jupyter 或 ImageMagick。

## 内容维护

- `_pages/about.md`：个人简介、照片、联系方式及 Services。
- `_bibliography/papers.bib`：全部论文及链接，两处论文列表共用同一份数据。
- `_news/`：每条新闻一个 Markdown 文件；日期按月份显示。
- `_includes/experience.html`：经历、机构图标及官网链接。
- `assets/css/main.scss`：唯一的样式入口，包括手机布局和系统深色配色。
- `assets/teaser/`：论文预览图。
- `_data/publication_sources.yml`：论文信息和图片来源的维护记录，不会显示到网页。

保留现有 `assets/pdf/cv.pdf`，但目前网页不链接该文件。Google 验证文件也予以保留。

## 发布

`.github/workflows/deploy.yml` 只负责构建和发布到原有 GitHub Pages 分支；PR 仅构建检查，不发布。本地修改不会自动提交或推送。

## Credits

网站从 al-folio 模板精简而来，原 MIT 许可证见 `LICENSE`。保留的 Font Awesome 和 Academicons 图标字体使用 SIL OFL 1.1 许可证。
