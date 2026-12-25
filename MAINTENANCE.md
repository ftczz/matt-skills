# Matt Skills 自维护指南

本仓库从 [mattpocock/skills](https://github.com/mattpocock/skills) 完整 Fork，沿用 [MIT 许可](LICENSE)。首次分支基线是 [688f28b](https://github.com/mattpocock/skills/commit/688f28b1fffc493a91d0d92f4a41ec1a8a853194)，包版本为 1.3.2。上一次本地定制参考的 [d1478fc](https://github.com/mattpocock/skills/commit/d1478fcb140db0b93c0c8df17bcfd311844749d0) 也是 1.3.2。两次提交之间，TDD 新增了检查测试替身与真实依赖是否一致的提醒。本分支已吸收这条规则。更新以提交和文件差异为准。

## 从哪里开始

| 入口 | 用途 |
|---|---|
| [main](https://github.com/ftczz/matt-skills/tree/main) | 保留上游原貌，只接受上游主线快进。 |
| [maintained](https://github.com/ftczz/matt-skills/tree/maintained) | 保存经过复核的定制、说明和入口。日常维护从这里建短分支。 |
| [查看两条分支的差异](https://github.com/ftczz/matt-skills/compare/main...maintained) | 查看自共同基线以来的定制。主线前进后还需单独检查上游变化。 |
| [上游更新历史](https://github.com/mattpocock/skills/commits/main/) | 核对改名、删除、触发方式、安装布局和新增依赖。 |

首次获取定制版，在空目录的上一级运行一次：

```sh
git clone --branch maintained https://github.com/ftczz/matt-skills.git
cd matt-skills
git remote add upstream https://github.com/mattpocock/skills.git
```

仓库保留上游目录名和调用名。独立试用时，从本分支选择完整技能目录，并保留其相对文件。仓库首页的上游安装命令会取得上游发行版。已有共享安装时，避免同时安装同名副本或执行整仓重链接。

本地使用 `matt-` 前缀的环境通过自身的共享源和安装索引维护。发布到本分支时将名称与跨技能调用还原为仓库原名，并保留本地语言说明。回迁时反向映射，保留本地入口、别名和引用。仓库合并不会更新已安装的技能。不要把个人配置、绝对路径、私有工单和运行日志带进公开提交。

## 三项长期定制

| 技能 | 合并时要保留的行为 | 用什么例子检查 |
|---|---|---|
| [tdd](skills/engineering/tdd/SKILL.md) | 按行为触发。批准的业务预期可直接使用，待验证能力和实现建议仍需证据。复用已有失败测试，保留未改变的约束。定向复测后合并相关回归。 | 字段改为可选，先让旧实现暴露缺省值失败，保留拒绝零值的断言。换文案无需额外红绿循环。 |
| [diagnosing-bugs](skills/engineering/diagnosing-bugs/SKILL.md) | 原因清楚时直接验证最小修复。疑难故障用能区分解释的探针。允许只诊断，控制探查范围，清理临时改动并复验原场景。 | 调用返回成功但窗口没有出现，检查实际窗口。已有可复现失败时不另建平台。 |
| [implement-spec](skills/engineering/implement-spec/SKILL.md) | 按依赖和写集并发，按最小可独立交付范围合入。复用项目评审与验证，保留高风险早审和整体验收。 | 两端必须一起接通才能通过契约测试时组内联调。独立修复无需等待。共享文件只约束写入顺序。 |

[ask-matt](skills/engineering/ask-matt/SKILL.md) 只同步以上三个入口的说明。用户文档、目录索引和菜单摘要随规则一起更新。其余技能的执行逻辑沿用上游。单票 implement 保留上游默认流程。

## 更新一次

建议在需要上游修复、发现行为冲突或明确要求更新时操作。仅检查更新可停在第一步。以下命令在仓库根目录执行，假定 `origin` 指向个人 Fork，`upstream` 指向 Matt 的原仓库。

### 1. 先看变化

```sh
git status --short --branch
git remote -v
git fetch upstream main
git fetch origin
git rev-list --left-right --count origin/main...upstream/main
git log --oneline origin/maintained..upstream/main
git diff --name-status origin/maintained...upstream/main -- skills docs .claude-plugin scripts
git diff origin/maintained...upstream/main -- skills/engineering/tdd skills/engineering/diagnosing-bugs skills/engineering/implement-spec skills/engineering/ask-matt
```

工作区有未保存改动时保持原样，换干净工作树处理。左右计数的左列非零代表个人主线含独有提交，先查清来历。没有新增上游提交时无需合并。检查新脚本、钩子、工具权限和外部操作后再运行它们。

### 2. 在短分支三方合并

以下用 `sync/matt-review` 作为示例分支名。若已存在，用新的名称。只有已获授权且主线可快进时才推送镜像。

```sh
git push origin refs/remotes/upstream/main:refs/heads/main
git switch -c sync/matt-review origin/maintained
git merge --no-ff --no-commit upstream/main
git status --short
git diff --cached --stat
```

Git 使用共同祖先、本地定制和上游新版本做三方合并。即使没有文本冲突也要检查语义，尤其是同一流程的多个调用入口。

- 普通修复、示例、文档和兼容性改进可合并。上游已覆盖定制目标时删去重复规则。
- 上游重新要求整票测试先行、重复审批或额外发布操作时，保留本分支约束并检查调用方。发生产品决策冲突时明确列出差异再决定。
- 遇到删除或改名先查迁移说明、相对引用、菜单和本地别名。历史安装不随目录消失直接删除。
- 只暂存已核对的路径。要放弃本次未提交的合并，在干净起点创建的短分支上使用 `git merge --abort`。

### 3. 验证和发布

```sh
git diff --name-only --diff-filter=U
git diff --cached --check
npm ci --ignore-scripts
npm run check-frontmatter
npm run check-plugin-version
git diff --cached -- skills/engineering/tdd skills/engineering/diagnosing-bugs skills/engineering/implement-spec skills/engineering/ask-matt
```

未解决冲突清单应为空。核对上表的行为样例。按 [仓库约定](AGENTS.md) 对照文档和调用入口。只有涉及插件清单时才补跑相应校验。静态检查不能证明模型实际遵循。

验证通过且获准发布后提交合并，先在个人 Fork 内复核。若采用 PR，将基仓库明确选为 `ftczz/matt-skills`，目标分支选 `maintained`，使用 **Create a merge commit** 保留上游祖先。不要 squash 这次同步，也不要向原作者提交个人定制。

```sh
git commit -m "Merge upstream skills and verify maintained behavior"
git push -u origin HEAD:refs/heads/sync/matt-review
```

每次同步在提交或 PR 里简记上游提交号、保留的差异和未验证项即可。已合并更新出错时，先确认合并提交的第一父节点是原维护分支，再用 `git revert -m 1 <merge-commit>` 在修复分支回退并重新验证。禁止用强推覆盖共享历史。

### 4. 更新本地安装时

单独确认本地共享源相对上次发布是否还有新改动。依本机维护规则加锁、快照、按文件合并并更新来源与校验值。检查相对引用、入口和新会话发现结果。仅更新仓库时跳过这一步。线上回退和本地回退各自处理。

<a id="review"></a>

## 其他技能取舍

本次按基线扫描 39 个入口，其中工程 20、生产力 7、杂项 3、实验 9。后两类未随默认插件交付。以下为静态审阅建议，未对全部技能进行模型实测。

| 优先级 | 候选 | 判断与理由 |
|---|---|---|
| 同期观察 | [implement](skills/engineering/implement/SKILL.md) | 缺省提交当前分支，再启动评审。仅在频繁需要只改不提交或重复评审时，才值得维护自用入口。 |
| 先用项目约定 | [to-tickets](skills/engineering/to-tickets/SKILL.md)、[to-spec](skills/engineering/to-spec/SKILL.md)、[triage](skills/engineering/triage/SKILL.md) | 拆票已覆盖依赖与审批。平台、模板、状态词汇、验证范围和发布权限在项目里定义。出现跨项目反复误出票时再抽取公共规则。 |
| 先用项目约定 | [code-review](skills/engineering/code-review/SKILL.md) | 已有规范与需求双轴，且项目规则优先。先在调用处控制重复评审和阻断标准。 |
| 关注说明同步 | [ask-matt](skills/engineering/ask-matt/SKILL.md) | 保持路由描述与实际技能一致即可。 |
| 保留上游 | [codebase-design](skills/engineering/codebase-design/SKILL.md)、[domain-modeling](skills/engineering/domain-modeling/SKILL.md)、[grilling](skills/productivity/grilling/SKILL.md)、[handoff](skills/productivity/handoff/SKILL.md) 等 | 通用方法和词汇已有清晰边界。没有证据表明长期分叉优于项目约定。 |
| 暂不推广 | [实验目录](skills/in-progress/README.md) | 先在隔离环境试用。尤其注意 software-factory 提供的是术语，并非可直接运行的调度器。 |

默认跟随上游。只有在多个任务重复出现同一问题、项目规则难以处理，且能给出可验证正反例时，才扩大长期维护范围。
