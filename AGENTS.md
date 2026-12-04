# AGENTS.md — workspace

这是多仓管理骨架，入口是 `bin/ws`；业务构建与测试按目标仓自己的指令执行。OpenCode 与 Hermes 共用本文件。

## 工作边界

- 每个远端仓的唯一真身在 `~/workspace/sources/`；业务代码改动放在 `~/workspace/lines/<线>/<仓>/` 的 worktree，sources 不留未提交改动。只读检查、部署类操作可直接在 sources 做；本骨架自身的修改就在 workspace 根仓完成。
- 不另 clone 或复制一份仓来工作；发现重复副本先核对并询问保留哪份。
- `lines/<线>/line.conf` 是仓与分支配置的唯一来源：`仓名 分支 [detach]`，示例见 `examples/line.conf`。版本线目录用版本号，临时线用 `feat-xxx` / `hotfix-x.y.z`；实际状态以 `ws ls` 为准。
- Hermes 从 Git root 向下加载指令，须在 `~/workspace` 或 `~/workspace/lines/<线>` 启动；进入单个业务仓会读不到本文件。OpenCode 可从嵌套仓向上发现本文件。

## 版本线命令

命令用完整路径 `~/workspace/bin/ws`，不依赖当前目录或 PATH。

```bash
~/workspace/bin/ws ls                       # 先看状态；领先/落后基于本地远端引用
~/workspace/bin/ws sync                     # 每天首次工作 fetch 全部 sources；不 pull/merge
~/workspace/bin/ws new <线>                 # 先准备 line.conf；分支须已在本地或 origin 存在
~/workspace/bin/ws git <线> diff            # 批量只读 Git；另支持 status/log/show 和附加参数
~/workspace/bin/ws snap <线>                # 生成 SNAPSHOT.md，不手改
~/workspace/bin/ws rm <线>                  # 移除 worktree，归档剩余线文件到 lines/_removed/
~/workspace/bin/ws doctor                   # 检查并 prune 失效 worktree 元数据，会写 Git 元数据
```

- `ws new` 跳过已存在的目录，不会替它切换分支；新 worktree 不自动准备 `.env`、`application-local.yml` 或证书，按需查 `assets/env/<线>/`。
- `ws git` 省略线名时从 cwd 推断，workspace 根目录必须显式给线名；Git 写操作逐仓执行。
- `ws rm` 拒绝脏改动、无 upstream 或未推送提交；版本线还须先 `ws snap`。`--force` 仅跳过快照检查，归档不是代码备份。
- 本仓无自动测试/CI 配置；改 `bin/ws` 至少运行 `bash -n bin/ws`。`ws new/rm/sync/doctor` 有副作用，不作为纯只读验证命令。

## 业务工程入口

进业务源码或起服务前，按问题读取 `~/workspace/docs/local/`：

- `engineering.md`：JDK、构建、测试约束、服务端口与依赖方向。
- `ops.md`：部署命令、启动顺序与运行约束。
- `troubleshooting.md`：日志、配置与排障。
- `code-map.md`：仓之间的职责、架构意图与部署边界。

缺失时先查目标仓配置，不猜端口或部署顺序。`docs/local/`、`assets/` 不进 Git；根仓 `.gitignore` 使用白名单，新增根目录文件或目录时检查是否被忽略。

## 交接与共享上下文

- OpenCode 用 `/matt-handoff`；两端执行会话交接都读取 `/home/lujiawu/workspace/.opencode/skills/handoff/SKILL.md`。项目级适配复用 Matt 原始要求，原始仓及软链接目标保持不变。
- 会话交接保存到 `~/workspace/handoff/`，不依赖 TMPDIR；该目录与项目级 handoff skill 进 Git。记录目标、决策、实际进度、阻塞与下一步，引用已有 Spec、ticket、提交和报告，不复制正文；不保存凭据，不把交接视为验收或完成证明。
- `~/workspace/wiki` 是软链接，唯一真身为 `/home/lujiawu/wikis/xm_working`。操作前读 `wiki/AGENTS.md`，按需读 `wiki/wiki/SCHEMA.md`（均相对 workspace）；需求、Spec、ticket 和开发测试交付遵循 Wiki 现有契约，会话交接只引用它们。

## 范围控制

- 方案讨论先用核心链路图明确职责与最小范围；“ok／继续”不自动授权完整实施。
- 优先复用已有能力；附加可靠性、认证或版本管理机制先说明必要性和成本。技能流程与子代理不得扩大范围，主代理发现偏离须收敛。
