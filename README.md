# renovate-config

所有 repo 共享的 Renovate preset。配置的唯一事实来源是 `default.json`,改配置只改这一个文件,所有引用它的 repo 下次 Renovate 运行时自动生效。为什么这一层只留这么几条、哪些东西是故意不配的,见 [`docs/adr/`](docs/adr/)。

## 使用方式(新 repo 接入)

1. 在该 repo 安装 [Renovate GitHub App](https://github.com/apps/renovate)
2. 在 repo 根目录添加 `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>zhaochunqi/renovate-config"]
}
```

3. 某个 repo 需要特殊行为时,在它自己的 `renovate.json` 里追加覆盖项(后写的覆盖 preset),不要在本 repo 里为单个 repo 加例外

本 repo 自己的 `renovate.json` 也 extends 了这个 preset,属于 dogfooding,是有意的。

## 什么时候生效

改 `default.json` **不是立刻生效**的:Renovate 下次运行(通常几小时内,或被 webhooks 触发)时才会拉取新版本。在此之前下游 repo 仍按旧 preset 跑。

## 改配置的规矩

| 风险 | 例子 |
| --- | --- |
| 低 | 注释、`labels`、加 `automerge` 的 update type |
| 高 | 增删 `automerge` 规则、动 `platformAutomerge`、`enabled: false`、删 `extends` |

高风险改动:先在一个 repo 上验证,再合到 main;commit message 里写清会影响哪些下游行为。

## 下游的逃生口

某个 repo 临时不想要自动合并,不用改这里,在自己的 `renovate.json` 里覆盖:

```json
{
  "extends": ["github>zhaochunqi/renovate-config"],
  "automerge": false
}
```

其他常用覆盖:`"minimumReleaseAge": "14 days"`(给自己 repo 加冷静期)、`"dependencyDashboard": false`、`"osvVulnerabilityAlerts": false`。

## 当前 preset 的几个已知副作用

- `config:best-practices` 带来 GitHub Actions / Docker digest pin、devDependencies pin、config migration PR、weekly lockfile maintenance、abandonments 检测。
- **每小时最多 2 个 commit(新建分支 + rebase)**:合并一个 PR 后,落后 PR 的 rebase 会摊到后续小时,不会一窝蜂触发 CI。手动 rebase(dashboard / label / checkbox)不受限;新 PR 创建也占这 2 个额度。
- 冷静期只用 preset 自带的那个:**npm 3 天**(`security:minimumReleaseAgeNpm`,理由是不被 npm 72 小时撤回窗口坑)。其他生态(Go、Terraform、Docker、Maven…)在 preset 里没有冷静期,发版即进 PR;想要就自己加 `minimumReleaseAge`。
  npm 这条还带 `internalChecksFilter: strict`,所以 npm 的更新是"满 3 天才出现",和其他生态的"先取最新的已满期版本"不一样。
- `minimumReleaseAgeBehaviour: timestamp-optional` 现在是**保险**:唯一生效的冷静期是 npm 的,而那个 preset 自己已经给 lockFileMaintenance / pin / replacement / bump 打了免检。留着它是因为 Renovate 默认的 `timestamp-required` 会把没有 timestamp 的更新(digest、锁文件刷新)当成永远没满期,`renovate/stability-days` 一直 pending、automerge 永不触发——2026-09 到 11 月这两类 PR 就是被这个坑掉的。哪天谁给全局加了 `minimumReleaseAge`,这行就是防线。代价:哪个 datasource 不给 timestamp,它的更新会零等待进来,只有日志里的警告。
- dependency dashboard 是 preset 默认(`config:recommended` 的 `:dependencyDashboard`),每个 repo 一个看板 issue,列出待处理 PR、Pending 和被跳过的升级;不想要在自己 renovate.json 里关。
- `lockFileMaintenance` 也在 automerge 白名单里,锁文件刷新 PR 会自动合;它没有 timestamp,也不受冷静期约束(现在只有 npm 有冷静期)。
- `osvVulnerabilityAlerts: true`:安全更新改从 OSV 离线库查,不依赖 GitHub 的 Dependabot alerts。
  背景:26 个 extends 本 preset 的 repo 里,只有 5 个开了 Dependabot alerts(`gh api repos/<owner>/<repo>/vulnerability-alerts` 返 204),另外 21 个返 404——在没开的 repo 上,`vulnerabilityAlerts` 一条都拿不到,"安全修复不等冷静期"从来没生效过。
  代价/边界:只覆盖直接依赖,且只对 npm / pypi / go / cargo / maven 等有 OSV 数据的 datasource 生效。命中的 PR 是否跳过冷静期、是否带 `security` 标签,未验证——第一次真的出现安全 PR 时确认一下,再决定要不要显式配 `vulnerabilityAlerts.automerge`。

## 这里故意不配的东西

以下曾经配过或每次都想加,结论是不配,理由写在这免得反复讨论:

- **`group:allNonMajor`(把所有 minor/patch 塞进一个 PR)**:开了就一个 PR 一次 CI,但坏了没法二分,只能整组 revert;拆成按生态分组又要 3~4 倍 PR 和 CI 次数。现在的取舍是**留给 `config:recommended` 自带的 monorepo / recommended 分组**,PR 多一点但每个都能单独合、单独回滚。
- **全局 `minimumReleaseAge`**:冷静期多久取决于每个 repo 依赖的可信度,不适合在共享 preset 里一刀切。现在是 preset 的 npm 3 天,需要更严的 repo 自己加。
- **`rangeStrategy: bump`**:顶层写了也基本不生效——devDependencies 被 `:pinDevDependencies` 钉死,prod 依赖用默认的 `replace` 更符合"跟上游范围走"。
- **`matchDepTypes: [peerDependencies]` 挡 major/minor**:会把 peer 依赖的安全修复一起挡掉,省下的噪音不值。
- **`labels` / `vulnerabilityAlerts.labels`**:默认 `dependencies` 标签够用,自己再列一遍只会让安全 PR 丢掉基础标签。

## 版本只写一处(Python / Node)

Python 版本只放在 `pyproject.toml` 的 `requires-python`,不要同时维护 `.python-version`(Renovate 的 pyenv manager 走 Docker Hub 的 `python` tag,和 `requires-python` 是两个来源、两种写法)或 workflow 里 `setup-uv` 的 `python-version:` 输入(Renovate 不认)。两处不一致时 Renovate 只 bump `requires-python`,`uv lock` 因解释器不匹配直接失败,minor 自动合并被挡住;哪次 lock 碰巧解开了,就会带着错配自动合进去。uv 在没有 `.python-version` 时按 `requires-python` 自己选解释器,CI 里把 `python-version:` 输入删掉即可。先例:`xiaolutech/beancount` bec94c3。

Node 同理:`engines.node` 归 npm manager 管(Renovate 把 `engines` 读成 depType `engine`、depName `node`),`.nvmrc` 归 nvm manager,Docker 的 `node:XX` 镜像归 docker manager——三个来源,三套写法。2026-12 之前 preset 里有一条 `matchManagers: [npm] + matchDepNames: [node] + enabled: false`,把 `engines.node` 冻住了(注释写的是"engines 照常更新",和实际相反),现已删除。要收窄就显式写 `matchDepTypes: ["engine"]`,别再靠模糊的 depName 匹配。

## 注意

- `default.json` 由 Renovate 用 JSON5 解析器读取,注释和尾逗号合法,编辑器按严格 JSON 报的错可忽略
- 配置项参考:<https://docs.renovatebot.com/configuration-options/>
- CI 用 `renovate-config-validator --strict` 校验,并每周一跑一次,用来发现上游 schema / validator 的 breaking 变更;validator 版本在 workflow 里钉死
