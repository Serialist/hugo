# Hugo 个人博客（《Linux基础及应用》课程大作业）

本项目基于 **Hugo** 与 **PaperMod** 主题搭建，记录《Linux基础及应用》课程的学习笔记与实验总结。

## 站点结构

- `hugo.toml`：站点核心配置（启用 `PaperMod` 主题、`HTML/RSS/JSON` 输出、六大导航菜单及 `homeInfoParams` 首页简介）。
- `content/about/`：关于页面（包含个人简介与照片）。
- `content/posts/`：课程相关技术博客文章（均已发布 `draft: false`，配置了 `categories` 与 `tags`）。
- `content/archives.md`：时间轴归档页面。
- `content/search.md`：站内搜索页面（基于 Fuse.js 与 `index.json`）。
- `.github/workflows/hugo.yaml`：GitHub Actions 自动构建并部署至 GitHub Pages（`gh-pages` 分支）。

## 本地运行（宿主机访问）

在 Linux / WSL 终端执行：

```bash
hugo server --bind 0.0.0.0 -D
```

随后在宿主机浏览器访问 `http://<虚拟机IP>:1313`（或 `http://localhost:1313`）。

## 常见问题与解决办法

1. **Ubuntu 默认仓库 Hugo 版本过低**：`apt` 安装的 Hugo v0.92.2 无法兼容新版 PaperMod（要求 `>= 0.158.0`），通过下载官方 `hugo_extended_0.158.0_linux-amd64.tar.gz` 解决。
2. **GitHub Actions 找不到主题**：在 `.github/workflows/hugo.yaml` 中为 `actions/checkout@v4` 添加 `submodules: recursive` 参数，确保拉取 `themes/PaperMod` 子模块。
3. **搜索功能无结果**：在 `hugo.toml` 中配置 `[outputs] home = ["HTML", "RSS", "JSON"]`，并创建 `content/search.md`（`layout: "search"`）。
4. **子路径部署图片/样式丢失**：设置 `baseURL = "https://serialist.github.io/hugo/"`，并将“关于”页面的图片放在页面包 `content/about/avatar.png` 中使用相对路径引用。
