# ADR-0001: 共享 preset 是 best-practices 上的薄层

- 状态:接受
- 日期:2026-12-02

## 背景

这个仓库做的唯一一件事是给 26 个 repo(ghq 里 grep `github>zhaochunqi/renovate-config` 的结果)提供统一的 Renovate 配置。历史上它越写越厚:全局 14 天冷静期、`rangeStrategy: bump`、`group:allNonMajor`、两条 labels、一条挡 peer 依赖 major/minor 的规则,还有一条把 `engines.node` 冻住的规则。

2026-12-02 做了一次逐条审计,结论是这些覆盖项分两类:

- **真的必须自己写**:`config:best-practices` 里一个 `automerge` 都没有(`config.preset.ts` 与它 extends 的 7 个 preset 全查过),所以在它之上"自动合并"这件事只能自己配。
- **纯偏好**:分组方式、冷静期多长、`rangeStrategy` 用哪个、要不要自己列 labels。这些没有对错,只有取舍,而写进共享 preset 就等于替 26 个 repo 做了取舍。

同一次审计还发现两个事实性错误,证明这层"自己写信封"的成本不低:

- `matchManagers: [npm] + matchDepNames: [node]`(注释写"engines/.nvmrc 照常更新")实际挡的正是 `engines.node`——npm manager 把 `engines` 读成 depType `engine`、depName `node`。注释和行为相反了很久。
- 顶层的 `minimumReleaseAge: 14 days` 在 npm 上从来没生效过,因为 `config:best-practices` 带的 `security:minimumReleaseAgeNpm` 是一条 packageRule,优先级更高。

## 决策

`default.json` 只保留 best-practices 不决定、且丢掉会有实际代价的五样:

1. `automerge` 白名单:`minor` / `patch` / `pin` / `pinDigest` / `digest` / `lockFileMaintenance`,major 留人工审。
2. `osvVulnerabilityAlerts: true`:安全更新改从 OSV 离线库查。26 个 repo 里只有 5 个开了 GitHub 的 Dependabot alerts,另外 21 个在只有 `vulnerabilityAlerts` 的情况下一条安全更新都收不到。
3. `platformAutomerge: false`:合并由 Renovate 自己做。GitHub 的 auto-merge 在 Free 计划下只有 public repo 能开,而 preset 里它本来就是死配置(26 个 repo 的 `allow_auto_merge` 已全部关掉)。
4. `minimumReleaseAgeBehaviour: timestamp-optional`:当下不生效(唯一冷静期是 npm 那条,它自己已给 lockFileMaintenance / pin / replacement / bump 打了免检),留着是给"以后谁加全局 `minimumReleaseAge`"当防线——默认的 `timestamp-required` 会让没有 timestamp 的更新永远 pending,2026-09 到 11 月这两类 PR 就是这么整批卡死的。
5. `commitHourlyLimit: 2`:每小时最多推 2 个 commit,新建分支和 rebase 共用额度。默认 `0` 不限,而 `automerge` 下 `rebaseWhen: auto` 等于 `behind-base-branch`,一个 PR 合并会让所有落后 PR 立刻重做、把 CI 打满。限速把 rebase 摊到后续小时,不改变"最终都会更新"。

不配:分组、冷静期、`rangeStrategy`、labels、peer 依赖规则。

具体键值与理由以 `default.json` 注释和 README「这里故意不配的东西」为准,本 ADR 只记录这一层的边界。

## 备选方案

### A. 厚 preset(2026-12-02 之前的形态,已弃用)

`group:allNonMajor` 把所有 minor/patch 收进一个 PR、全局 14 天冷静期、`rangeStrategy: bump`、两条 labels、挡 peer 依赖 major/minor。

拒绝的理由:

- 26 个 repo 一刀切。冷静期该由每个 repo 依赖的可信度决定,分组该由"这个 repo 坏了要多久能定位"决定,不适合放在共享层。
- 一个大组 PR 挂了没法二分,只能整组 revert;按生态拆又要 3~4 倍的 PR 和 CI 次数。两头的代价都比"留给 `config:recommended` 自带的 monorepo / recommended 分组"高。
- 那两条 labels 和挡 peer 的规则都不产生收益,peer 规则还会把 peer 依赖的安全修复一起挡掉。

### B. 只 extends best-practices,仓库退役

让 26 个 repo 各自写 `"extends": ["config:best-practices"]`。

拒绝:会同时丢掉 `automerge`(全部 PR 变成人工合)和 OSV(21 个 repo 继续零安全更新)。这两样恰好是 best-practices 不提供、而收益最直接的东西。

### C. 用 `schedule` 把运行限制到凌晨或每周一次

2026-12-02 试过 `["* 0-3 * * 1"]` → `["* 0-3 * * *"]` → 撤掉(5d2de3a、e3891a4、9a71bbe)。

拒绝的理由:`schedule` 是过滤器不是触发器,它不改变 Renovate 多久跑一次(托管版大约每小时),所以只能做"哪几个整点允许动",做不出"一天一次";cron 的 minutes 位必须是 `*`,窗口窄于 3~4 小时还有整天漏跑的风险。想按频率控,该动的是 `prHourlyLimit` / `commitHourlyLimit` / `prConcurrentLimit`,不是时间窗。

### D. `platformAutomerge: true`,改用 GitHub 原生 auto-merge

拒绝:Free 计划下 private repo 开不了,而 26 个 repo 里 17 个是 private;要用还得改全部 repo 的仓库设置,而仓库设置目前没有任何 IaC 归属(`github-terraform` 里只有 `data "github_repository"`,只读,它只管 secrets 和 variables)。

### E. `rebaseWhen: "conflicted"` / `"never"`,或只给 major PR 加

拒绝:官方明确说 `conflicted` 不要和 automerge 一起用——两个更新可能没一起测过就被连续合进去;分支保护要求 up-to-date 的 repo 里 automerge 还会直接卡住。`never` 更会留下冲突分支和过期状态检查。只给 major 加又管不到 minor/patch 的 rebase 风暴。要的是"别一窝蜂",不是"永远别 rebase",所以选 `commitHourlyLimit`。

## 后果

- **PR 数量上升**:不再有"所有 minor/patch 一个 PR"。换来的是每个 PR 能单独合、单独回滚。
- **冷静期只剩 npm 3 天**:Go、Terraform、Docker、Maven 等生态发版即进 PR。想要更严的 repo 在自己 `renovate.json` 里加 `minimumReleaseAge`。
- **peer 依赖的 major/minor 会重新出现**:人工合,数量不多。
- **`engines.node` 会开始跟着涨**:删掉那条 node 规则之后,Node 版本的三个来源(`engines.node`、`.nvmrc`、Docker `node:XX` 镜像)需要 repo 自己保持单源,参考 README「版本只写一处」。
- **rebase 不会立刻跟上**:一次合并后,超过每小时 2 个额度的落后 PR 要等后续 Renovate 运行才更新;手动 rebase 可绕过。新 PR 创建和 rebase 共用额度,repo 首次接入时 PR 出得更慢。
- **安全覆盖有边界**:OSV 只查直接依赖,且只对 npm / pypi / go / cargo / maven 等有 OSV 数据的 datasource 生效。
- **改这一层的收益要重新评估**:加回任何一条覆盖项之前,先问它是不是"26 个 repo 都该一样的决定",不是就写进具体 repo。
