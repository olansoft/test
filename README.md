# git-collision-demo

一个用来演示 git 提交哈希的示例仓库。

其中有两笔提交的哈希前 5 位相同，可用下面的命令找到它们：

```bash
git log --all --pretty=format:"%h %s" | sort | uniq -c -w5
```

或者用更直观的方式：

```bash
git log --all --format="%h %s" | cut -c1-5 | sort | uniq -d
```
