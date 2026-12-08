## 上一轮完成
- 已合并推送 main（dcc233b）：一个 deck 只有一个监听会话，最后 --claim 的会话接管，旧监听收到"已由另一个会话接管"后停下且不再重挂
- 本机已更新：main 目录即最新代码；全局 /ppt 命令已重新安装（含 --claim）；本机没装 Codex skill

## 关键结论
- 全套测试通过：服务端 179、svgpath 12/12、e2e 210/210
- 不带 --as 的旧监听只在没人领过编号时有效
- 合并前已在跑的监听进程用的是旧代码，最长 30 分钟到期前仍会收事件；要立刻切干净就在旧会话停掉监听或关掉旧会话
- 以后开发放在单独的 worktree，否则每次保存都会让用户的服务重启
- 已打开的页面仍用旧脚本，需刷新

## 改动文件
- ppt/server.py、ppt/test_server.py、.claude/commands/ppt.md、claude/commands/ppt.md、codex/skills/ppt/SKILL.md

## 当前 blocker
- 无

## 下一步
- feat/api-runner 用真实 key 测试后合并；合并时 README 要加回 runner 部分
- 修行内小标签导出（边框和底色丢失）
- 可选：代码更新后页面提示刷新
