# d.pyz.me 项目规则

## 依赖安装与共享

- 本地安装、升级依赖只用 pnpm；不要执行 `npm install` 或 `yarn install`。
- EdgeOne 构建保留 `package-lock.json`；本地 `pnpm-lock.yaml` 已忽略。
- 新增依赖：`pnpm add <package>`，再执行 `npm install --package-lock-only`。
- 跨项目规则总则见 `/Users/mew/code/AGENTS.md`。

## Git 提交规则

- 每次完成修改并验证后，必须执行 `git add` + `git commit`，不得留下已完成但未提交的改动。
- 只提交本次任务相关文件；不把既有无关改动、密钥、依赖目录或构建产物混入提交。
- 多个项目分别提交，不跨仓库混合提交。
- 本项目规则要求 push 才能触发 EdgeOne 部署，因此功能/修复类提交按项目流程推送；
  文档或规则类改动如无需部署，可只本地提交。
- 提交前检查 `git status` 和 `git diff`；存在未解决冲突时先解决再提交。
