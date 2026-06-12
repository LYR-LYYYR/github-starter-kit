# Git 命令速查

## 看状态

```bash
git status
git status --short --branch
```

## 提交改动

```bash
git add .
git commit -m "Message"
```

## 推送到 GitHub

```bash
git push
```

第一次推送新分支：

```bash
git push -u origin main
```

## 查看远程仓库

```bash
git remote -v
```

## 查看提交记录

```bash
git log --oneline --max-count=10
```

## GitHub CLI

```bash
gh auth status
gh repo view
gh repo create repo-name --public --source=. --remote=origin --push
```

## 当前机器的关键配置

```bash
git config --global user.name
git config --global user.email
git config --global http.proxy
git config --global https.proxy
git config --global init.defaultBranch
```

