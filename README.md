# git-collision-demo

一个用来演示 git 提交哈希（SHA-1）的示例仓库。

## 亮点

`main` 是一条直线历史，其中两笔的哈希前 5 位都是 `9b513`：

| 提交 | 时间 | 说明 |
| --- | --- | --- |
| `9b513a5` | 19:00:00 | chore: init repository |
| `9b513d1` | 20:29:22 | docs: document the colliding pair |

两笔的内容完全不同（一笔加 README，一笔改 README），唯一被刻意控制的是提交时间戳。
git 会把 author / committer 的时间戳算进哈希，时间一改哈希就全变，
所以前缀撞车只是枚举量的问题——5 位十六进制约 105 万种可能。

## 怎么查出来

任意 bash 环境（含 Git Bash）：

```bash
git log --format="%h %s" | cut -c1-5 | sort | uniq -d
```

PowerShell：

```powershell
git log --format="%h" |
  ForEach-Object { $_.Substring(0, 5) } |
  Group-Object | Where-Object Count -gt 1
```

## 顺带一提

`git log --abbrev-commit` 默认显示 7 位。前 5 位相同并不影响 git 解析引用——
短哈希出现歧义时，git 会自动加长到唯一前缀。

`git rev-list HEAD --count` 数的是从 HEAD 可追溯的提交，因为这里是直线历史，
所以它等于仓库的全部提交数。
