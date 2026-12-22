# Ruiqi Yang 的学术主页

这是发布在 [ruiqiyang77.github.io](https://ruiqiyang77.github.io/) 的 Jekyll 网站。

## 修改内容

- 主页文字：`_pages/about.md`
- 新闻：`_data/news.yml`，页面按日期倒序展示
- 论文：`_data/publications.yml`，页面按文件中的顺序展示
- 论文预览图：`images/paper/`
- 对外发布的本地 PDF：`files/papers/`
- 个人信息和网站配置：`_config.yml`

论文资源填入 `url` 后会成为链接；只设置 `pending: true` 会显示蓝色但不能点击；两者都不填则显示灰色占位文字。根目录的 `preprint.pdf` 是本地草稿，已排除在 Git 和生成的网站之外。

## 本地实时预览

如有需要，先运行 `bundle install` 安装依赖，然后执行：

```bash
bash run_server.sh
```

打开 [http://127.0.0.1:4000](http://127.0.0.1:4000)。修改内容后页面会自动重建并刷新；修改 `_config.yml` 后需要重启服务。

本站基于 [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io/) 修改。字体与图标相关说明见 `assets/fonts/README.md`。
