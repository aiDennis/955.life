# 新闻与公司数据更新规范

1. 数据文件：`src/data/news.ts`（政策与新闻动态）、`src/data/companies.json`（公司名录）。
2. 所有新增条目必须来自可核实官方或权威媒体来源，日期使用真实报道时间，严禁编造或推测。
3. 新增前检查现有条目避免重复。
4. 在独立 worktree `/repos/.worktrees/955.life-<YYYYMMDD>` 操作，改动后运行 `npm run build` 退出码 0 再提交。
5. 推送 `origin/main` 成功后，同步主库并删除临时 worktree 与任务分支；随后核验 GitHub Actions `Deploy to GitHub Pages` 状态与线上页面。
