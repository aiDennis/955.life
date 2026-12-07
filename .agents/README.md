# 955.life Agent Workspace (`.agents`)

本目录为 `955.life` 的项目协作规范入口。

## 项目概览

- **站点**：[955.life](https://955.life) —— Ideal Work-Life Utopia（955 公司清单、劳动法与工时动态）
- **技术栈**：Astro 7 + Tailwind CSS 4（Node `>=22.23.4`），部署于 GitHub Pages（`.github/workflows/deploy.yml`）+ Bing IndexNow
- **提交身份**：仓库本地已配置 `Dennis <deshunge@gmail.com>` 与 SSH deploy key，禁止用 `git -c` 覆盖

## 常用命令

```bash
npm run dev       # 本地预览
npm run check     # Astro + TypeScript 诊断检查
npm run build     # 静态构建 + flatten-sitemap
```

详见 [rules/content-updates.md](./rules/content-updates.md)。
