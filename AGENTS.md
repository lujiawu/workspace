# AGENTS.md — workspace

多仓工作区：`sources/` 存每个远端仓的唯一真身，`lines/` 用 git worktree 组织版本线。

OpenCode 与 Hermes 都读这个文件，不需要维护两份。

## 规则

1. **仓的唯一真身只有一份，在 `~/workspace/sources/`。** 不复制第二份。
2. **要改代码就开一条线**，在 `~/workspace/lines/<线>/` 里干。`sources/` 里不留暂存改动。
3. **线的真相源是 `line.conf`**，状态不手写，跑 `~/workspace/bin/ws ls`。
4. **版本号 = 目录名，分支 = 它的来源。** 版本线用 `2.6.0`，临时线用 `feat-xxx` / `hotfix-x.y.z`。
5. **不做需要「同步」的事。** 出现两份副本就先停下来，先问该删哪份。

## 第一条命令

```bash
~/workspace/bin/ws ls          # 所有线的状态：分支 / 脏文件 / 领先落后 / 快照
~/workspace/bin/ws sync        # 所有 sources 拉取远端（每天第一件事）
```

## 目录

| 路径 | 作用 |
|---|---|
| `~/workspace/sources/` | 每个远端仓的唯一真身；只读类、部署类仓直接在这里干活 |
| `~/workspace/lines/` | 版本视图（worktree）+ 临时工作线 |
| `~/workspace/docs/` | 工程词典：代码侧、运维侧、架构地图（本仓通用部分） |
| `~/workspace/docs/local/` | 内部工程知识，**不进 git** |
| `~/workspace/assets/` | 不进 git 的运行时资产与本地配置来源 |
| `~/workspace/examples/` | `line.conf` 等示例 |
| `~/workspace/scratch/` | 试验田，随时可删 |
| `~/workspace/bin/ws` | 管线管理脚本 |

## 工程词典（进源码前先查）

| 要知道什么 | 读哪 |
|---|---|
| JDK/构建/测试铁律/服务端口/依赖方向 | `~/workspace/docs/local/engineering.md` |
| 部署命令/启动顺序/关键约束 | `~/workspace/docs/local/ops.md` |
| 日志体系/配置体系/排障/监控 | `~/workspace/docs/local/troubleshooting.md` |
| 架构意图与部署边界 | `~/workspace/docs/local/code-map.md` |

`docs/local/` 缺失时说明还没建工程词典，不要凭空猜服务端口或部署顺序。

## 工具

| 命令 | 用途 |
|---|---|
| `~/workspace/bin/ws ls` | 全局状态表 |
| `~/workspace/bin/ws sync` | fetch 全部 sources |
| `~/workspace/bin/ws new <线>` | 按 line.conf 批量建 worktree（预检分支、幂等） |
| `~/workspace/bin/ws rm <线>` | 删线（脏/未推送/缺快照则拒绝） |
| `~/workspace/bin/ws snap <线>` | 生成 SNAPSHOT.md |
| `~/workspace/bin/ws git [线] <status\|diff\|log\|show>` | 对线上所有仓批量跑只读 git（只列有内容的仓） |
| `~/workspace/bin/ws doctor` | worktree 元数据体检 |

不确定的事，先跑 `~/workspace/bin/ws doctor`，再跑 `~/workspace/bin/ws ls`，不要靠记忆。

## 两个 harness 的差异

| | OpenCode | Hermes |
|---|---|---|
| 查找方式 | 从 cwd 一路向上 | 从 git root 向下到 cwd |
| 在 `lines/<线>/<仓>` 里 | 能读到本文件 | **读不到**（该目录自带 `.git`，成了它的 root） |

所以：**Hermes 要在 `~/workspace` 或 `~/workspace/lines/<线>` 启动**；进到单个仓里它会丢掉本文件的规则。OpenCode 没有这个限制。

## 方案对焦与 KISS

- 教训：曾将方案讨论中的确认推进成完整实施，并附加快照、任务表、租约和自建消费管理，导致复杂度远超用户预期。
- 结合上下文理解“ok／继续”；方案对焦阶段的确认不自动代表代码实施授权。
- 先用核心链路图明确职责和最小范围，再细化实现。
- 优先复用已有能力。可靠性、认证、版本管理等附加机制须说明必要性与成本，不能自动并入首版。
- 技能流程和子代理不得扩大任务范围；主代理负责控制整体复杂度，发现偏离时立即停下并收敛。
