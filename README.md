# Weizhe Ni — Academic Website

Personal academic website built with [al-folio](https://github.com/alshedivat/al-folio), a Jekyll starter.

Weizhe Ni is a PhD student at Duke University in the [Robot Dexterity Lab](https://robotdexteritylab.com/), advised by [Prof. Xianyi Cheng](https://xianyicheng.github.io/).

## 本地预览

当前电脑的本地依赖已经安装好，可以直接运行：

```bash
./bin/preview
```

在其他电脑上安装时，需要 Ruby 3.3 或更新版本、Bundler 4.0.6，以及 Node.js 20 或更新版本：

```bash
bundle install
npm ci
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

当前本地地址：<http://127.0.0.1:4000/>。本网站已关闭 ImageMagick 转换，不需要额外安装图片转换工具。

也可以使用原模板的 Docker 环境：

```bash
docker compose up
```

Docker 预览地址：<http://localhost:8080/>。

## 更新个人内容

| 内容                       | 文件                       |
| -------------------------- | -------------------------- |
| 姓名、站点介绍、部署域名   | `_config.yml`              |
| 首页简介、头像和展示区开关 | `_pages/about.md`          |
| 邮箱和学术社交链接         | `_data/socials.yml`        |
| CV 教育与研究信息          | `_data/cv.yml`             |
| 论文与预印本               | `_bibliography/papers.bib` |
| 研究方向                   | `_pages/research.md`       |
| 项目详情                   | `_projects/`               |
| 新闻                       | `_news/`                   |
| 头像与项目图片             | `assets/img/`              |

CV 页面使用 RenderCV YAML 数据。补齐完整履历后，可在 `_pages/cv.md` 的 `cv_pdf` 中填写自己的 PDF 路径，再在 `_data/socials.yml` 中添加相同的 `cv_pdf` 链接。PDF 生成工作流保留为手动触发。主页展示 `selected = {true}` 的论文。

目前只加入已确认的博士在读身份与公开论文，未推断入学年份、先前学历、获奖或工作经历。资料与图片来源见 [docs/CONTENT_SOURCES.md](docs/CONTENT_SOURCES.md)。

## 部署到自己的 GitHub Pages

发布目标仓库为 `weizheduck/weizheduck.github.io`，网站地址为 <https://weizheduck.github.io/>。`_config.yml` 使用根目录部署配置：

```yaml
url: https://weizheduck.github.io
baseurl: ""
```

将 `main` 分支推送到目标仓库后，`Deploy site` 工作流会构建网站并生成 `gh-pages` 分支。在 GitHub 仓库的 `Settings → Pages` 中选择 `Deploy from a branch`，分支选 `gh-pages`，目录选 `/ (root)`。工作流已声明所需的 `contents: write` 权限。更多说明见 [部署指南](docs/INSTALL.md)。

## 验证

```bash
npm run lint:prettier
npm run lint:style-contract
bundle exec al-folio upgrade audit --no-fail
bundle exec jekyll build
```

更多说明：[自定义指南](docs/CUSTOMIZE.md) · [安装与部署](docs/INSTALL.md) · [al-folio 文档目录](docs/README.md)。
