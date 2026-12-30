# Git Rebase 与 Merge 的区别

> **Rebase** 把自己的提交放到新的起点上重新应用，**Merge** 保留两边的提交历史并把它们接起来。**Squash Merge** 则只把合并后的净变更作为一次新提交写入目标分支。

日常开发中，先分清两个方向：

| 阶段 | 当前分支 | 要解决的问题 |
|---|---|---|
| 开发时同步主分支 | `feature/add-login` | 用 `rebase` 还是 `merge` 引入 `main` 的更新？ |
| 开发完成后合入主分支 | `main` | 保留每次提交，还是把整个需求压成一次提交？ |

这两个选择相互独立。如果希望一个需求在主分支上只留一次提交，**开发时可以用普通 Merge 同步，合入时再用 Squash Merge**，不必为了主分支历史整洁而反复 Rebase。

## 一、开发时：如何同步主分支？

假设从 `main` 的 B 节点拉出登录功能分支，依次提交了 E、F、G。与此同时，同事在 `main` 上提交了 C、D。

```text
A---B---C---D      origin/main
     \
      E---F---G    feature/add-login
```

先切到功能分支，获取远端更新。下面两种方式**二选一**，都从上图开始。

```bash
git switch feature/add-login
git fetch origin
```

图中的 D 代表刚获取的 `origin/main`。注意，`git fetch` 不会自动把本地 `main` 移到 D。

### 1.1 Rebase：换一个起点，重放自己的提交

```bash
git rebase origin/main
```

```text
A---B---C---D                 origin/main
             \
              E'---F'---G'    feature/add-login
```

直观上，**就像当初是从 D 而不是 B 拉出分支，然后才开始开发**。这就是“变基”。

Git 不会直接修改旧提交，而是把 E、F、G 各自的变更依次应用到 D 之后。原来的 E 以 B 为父提交，新生成的 E' 以 D 为父提交。父提交不同，提交哈希也就不同，后续的 F'、G' 同理。

此时只有功能分支更新了，`origin/main` 还在 D。**普通 Rebase 不会自动压缩提交，也不会把功能合入主分支。**

### 1.2 Merge：保留原来的提交，合入主分支更新

```bash
git merge origin/main
```

```text
A---B---C-------D      origin/main
     \           \
      E---F---G---M    feature/add-login
```

两条分支已经分叉，Git 创建合并提交 M。它有两个父提交：功能分支的 G 和主分支的 D。E、F、G 的哈希不变，Git 也能据此判断功能分支已经包含了 D。

如果两条分支没有分叉，当前分支只是落后，普通 Merge 默认可以直接把分支指针向前移动，称为**快进（Fast-forward）**，不需要创建 M。

### 1.3 开发体验对比

| 对比项 | Rebase | Merge |
|---|---|---|
| 提交历史 | 本例中是一条直线 | 保留分叉，多次同步可能出现多个 M |
| 冲突处理 | 逐个重放提交，可能多次停在同一处 | 每次合并集中处理两边的冲突 |
| 推送到已有远端分支 | 已推送的提交被改写后，通常需要强推 | 不改写原提交，通常可以正常推送 |
| 适合场景 | 个人分支，想逐条审查提交 | 多人共用分支，或希望保留原提交 |

遇到冲突，解决后用 `git add` 标记已解决的文件，再执行对应的 `git rebase --continue` 或 `git merge --continue`。要放弃本次操作，可用 `git rebase --abort` 或 `git merge --abort`。

如果确实需要更新已变基的个人远端分支，先确认没有遗漏他人的提交，再用 `git push --force-with-lease`。不要擅自改写共享分支的历史。

## 二、合入时：主分支要保留几次提交？

下面用本地命令演示，假设本地 `main` 已更新到 D，且之后没有新提交。受保护的主分支应通过 MR/PR 选择相应的合入方式。

### 2.1 Rebase 后快进合并：保留每一步

接着 1.1 的结果，D 已经是 G' 的祖先，可以快进：

```bash
git switch main
git merge --ff-only feature/add-login
```

```text
A---B---C---D---E'---F'---G'    main, feature/add-login
```

`main` 从 D 移到 G'，没有额外的合并提交。如果 E、F、G 分别是重构存储层、实现登录接口、补充测试，保留这三步便于逐条审查和定位问题。

### 2.2 Squash Merge：只保留整个需求的净变更

接着 1.2 的结果，即使开发时已经产生了合并提交 M，也可以这样合入：

```bash
git switch main
git merge --squash feature/add-login
git diff --cached
git commit -m "feat(auth): add user login"
```

```text
A---B---C-------D---S    main
     \           \
      E---F---G---M      feature/add-login
```

`git merge --squash` 只把合并结果放入工作区和暂存区，直到执行 `git commit` 才创建 S。**S 只有一个父提交 D**，所以从 `main` 回溯，看不到 E、F、G 和 M；它们仍留在功能分支上。

本例中，D 是 M 的祖先，S 只记录从 D 到 M 的净变化，包括解决冲突时留下的修改，不会重复引入 C、D 的改动。如果开发时选的是 Rebase，只要最终文件内容相同，压缩后主分支看到的变化也相同：

```text
A---B---C---D---S    main
```

如果 E、F、G 是实现登录、修正拼写、按评审意见调整，压成一个 S 便于整体回滚。代价是仅靠主分支历史，无法再定位到哪一次中间提交引入了问题。

### 2.3 用交互式 Rebase 压缩，有什么不同？

从最初的分叉图出发，也可以在功能分支上执行 `git rebase -i origin/main`。保留 E 的 `pick`，将 F、G 的操作改为 `squash`，再按 2.1 快进合并。两种方式都能让主分支只增加一次提交，区别在于**在哪个分支上压缩**：

| 方式 | `main` 最终指向 | 功能分支最终指向 |
|---|---|---|
| 在功能分支上 `rebase -i` 压缩，再快进 | 压缩后的提交 | 同一个压缩后的提交，原历史已改写 |
| 在主分支上 `merge --squash` 后提交 | 新提交 S | 仍指向合入前的提交，本例为 M |

## 三、日常开发怎么选？

- **多人协作，一个需求对应一次提交**：开发时用 `git merge origin/main`，合入时选 Squash Merge。这样不必改写共享分支，也不会把同步时的合并提交带进主分支。
- **个人开发，每次提交都有独立意义**：用 `git rebase origin/main` 整理历史，再快进合入，保留每一步。
- **需要保留原始提交和分支合并关系**：在目标分支上使用 `git merge --no-ff feature/add-login`，显式创建合并提交。

注意不要把 Squash 的方向用反。开发时如果用 `git merge --squash origin/main` 同步，Git 不会记录主分支已经合入的祖先关系，下次同步时可能再次遇到相同的冲突。同理，功能压缩合入后，通常删除旧功能分支，下一个需求从最新的 `main` 重新拉分支。
