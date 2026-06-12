# GitHub Starter Kit

这是一个给自己用的 GitHub 入门仓库，用来记录从本地项目到 GitHub 仓库的完整链路。

## 现在已经打通的能力

- GitHub CLI 登录：`gh auth status`
- 本地 Git 提交：`git add` + `git commit`
- 创建 GitHub 仓库：`gh repo create`
- 推送到 GitHub：`git push`
- Git 默认分支：`main`
- Git 代理：`http://127.0.0.1:3128`

## 最常用流程

```bash
git status
git add .
git commit -m "Describe the change"
git push
```

## 第一次创建新项目并推到 GitHub

```bash
mkdir my-project
cd my-project
git init
echo "# my-project" > README.md
git add README.md
git commit -m "Initial commit"
gh repo create my-project --public --source=. --remote=origin --push
```

## 常用检查

```bash
gh auth status
git remote -v
git status --short --branch
git log --oneline --max-count=5
```

## 什么时候该放 GitHub

- 代码、网页、脚本、小工具
- 简历或作品集，但公开前要检查隐私信息
- 课程资料、学习笔记、项目模板
- 需要跨电脑同步或长期保存的内容

不建议直接公开上传含手机号、身份证、私密配置、密钥、token 的文件。

