# git-to-github

一个用于练习 Git 工作流并将项目推送到 GitHub 的示例仓库。

## 说明

本仓库由 WorkBuddy 协助初始化，演示了从本地空文件夹到 GitHub 远程仓库的完整流程：

1. `git init` 初始化本地仓库
2. 添加文件并完成首次提交（commit）
3. 在 GitHub 上创建远程仓库
4. 关联远程仓库并推送（push）

## 目录结构

```
git-to-github/
├── README.md
└── .gitignore
```

## 常用 Git 命令

| 命令 | 作用 |
| --- | --- |
| `git init` | 初始化本地仓库 |
| `git add .` | 暂存所有更改 |
| `git commit -m "msg"` | 提交暂存的更改 |
| `git remote add origin <url>` | 关联远程仓库 |
| `git push -u origin main` | 推送到远程并设置上游 |
| `git status` | 查看工作区状态 |
| `git log --oneline` | 查看提交历史 |
