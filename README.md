# workspace

用 **git worktree** 组织多仓开发的目录骨架。一个人同时维护十几个仓、几条版本线时，用它代替「到处 clone 一份、靠记忆找分支」。

## 两条正交的轴

```
workspace/
├── sources/          项目轴：每个远端仓只有一份，detached HEAD，不放改动
├── lines/            版本轴：每条线是一组 worktree
│   └── 2.6.0/
│       ├── line.conf      ← 唯一真相源：哪个仓检出哪个分支
│       ├── NOTES.md       ← 这条线的坑、环境、发版流程
│       └── <仓>/          ← git worktree，检出一条分支
├── docs/             工程词典（通用部分）
├── docs/local/       内部知识，不进 git
├── examples/
└── bin/ws            六个动词的管线脚本
```

`sources/<仓>` 是唯一真身，`lines/<线>/<仓>` 只是它的一个检出。同一个仓同时在多条线里出现时，磁盘上不会有多份 `.git`。

## 为什么不用 submodule

submodule 要求父仓记录子仓的 commit，于是「改一个仓」变成「改两个仓」，还要处理分离 HEAD 和 `--recursive`。worktree 不引入这层关系：分支是远端协作单位，worktree 只是本地检出手法。

## 六个动词

```bash
ws ls               # 所有线的状态：分支 / 脏文件 / 领先落后 / 快照
ws sync             # 所有 sources 拉取远端
ws new <线>         # 按 line.conf 批量建 worktree（预检分支、幂等）
ws rm <线>          # 删线（脏 / 未推送 / 缺快照则拒绝）
ws snap <线>        # 生成 SNAPSHOT.md
ws doctor           # worktree 元数据体检
```

依赖只有 `git` 和 `awk`，无配置文件——`line.conf` 就是配置。

## 上手

```bash
git clone <this-repo> ~/workspace
cd ~/workspace

# 1. 每个仓 clone 进 sources/，保持 detached
git clone git@host:team/repo-a.git sources/repo-a

# 2. 写一条线
mkdir -p lines/2.6.0
cp examples/line.conf lines/2.6.0/line.conf   # 然后改成你的仓和分支

# 3. 建 worktree
bin/ws new 2.6.0
bin/ws ls
```

## line.conf

```
# 类型: version
repo-a   develop/2.6.0
repo-b   develop/2.6.0   detach
repo-c   release/2.6.0
```

- 第 1 列仓名（对应 `sources/<仓>`），第 2 列分支，第 3 列可选 `detach`。
- 分支本地不存在但 `origin` 有，`ws new` 会自动建跟踪分支。
- 预检不通过时**什么都不建**，不会留下半条线。

## 发版流

一条线一条 develop：

```
develop/x  →  建 release/x  →  push  →  打 tag
                  ↑
         补丁走临时线 hotfix-x.y.z
```

补丁线检出 release，修完 merge 回 develop，线删掉。

## 给 AI 用

`AGENTS.md` 是规则入口，OpenCode 和 Hermes 都读它。两边的查找方式不同：

| | OpenCode | Hermes |
|---|---|---|
| 范围 | 从 cwd 一路向上 | 从 git root 向下到 cwd |

Hermes 在 `lines/<线>/<仓>` 里读不到根目录的 `AGENTS.md`（该目录自带 `.git`），所以跨仓任务要在 `~/workspace` 或 `~/workspace/lines/<线>` 启动它。

## 许可

MIT
