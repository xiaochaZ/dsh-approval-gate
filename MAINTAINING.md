# 维护说明（接续项目）

本项目是 [`moon09300731/dsh-approval-gate`](https://github.com/moon09300731/dsh-approval-gate) 的**社区接续维护版本**，包名 `@xiaochaz/dsh-approval-gate`，仓库 `xiaochaZ/dsh-approval-gate`。

## 为什么接续

上游自 **0.5.0**（npm 发布于 2026-08-18）后停止维护：

- GitHub `main` 最后提交 `8419bc37`（2026-08-20），此后无新提交、无 release、无新版本；
- 9 个 open PR 全部未被合并（含修同一个致命 bug 的多份重复提交）；
- 12+ 个 open issue 无一有维护者回应，其中包括 [#25](https://github.com/moon09300731/dsh-approval-gate/issues/25)——与本项目 fixes #1 完全一致的「换到官方桌面版后门控静默失效」。

于是我们接管维护：把上游最新代码 + 社区 PR + 我们自己定位的修复合成一个可用版本，并按 issue 逐条消化。

## 基线

| 项 | 值 |
|---|---|
| 上游仓库 | `https://github.com/moon09300731/dsh-approval-gate` |
| 基线版本 | 上游 `main`（提交 `8419bc37`，package version 0.5.2） |
| 基线提交 | `8419bc37`（2026-08-20） |
| 本项目版本 | `0.5.6` |
| 许可 | MIT（沿用上游，保留原作者版权声明，见 `LICENSE`） |

## 与原版的差异

全部差异记录在 [`CHANGELOG.md`](./CHANGELOG.md)。概括：

1. **修复：官方桌面版 / 任意 profile 下门控静默失效**（`permissionPresets.current()` 传参签名不匹配，异常被 catch 吞掉）。
   —— 这等价于上游 issue #25 与 PR #18。
2. **修复：profile 路径硬编码 `profiles/web`**，导致 `desktop`（官方桌面版）下设置页误报「未配置」、一键配置写错文件。
   —— 这等价于上游 PR #24。
3. **改进：失败不再完全静默**，判定失败写审计日志并降级人工，可由 `audit.log` 自诊断。
4. 合并社区 PR 中仍然有效的修复项（逐条列在 `CHANGELOG.md`，标注对应上游 PR 编号）。

## 内部标识：哪些必须跟着包名走、哪些可以保持原样

上游的内部标识分两类，改包名时只有第一类必须跟着改。

**必须等于包名（改包名就要改，`npm test` 会校验）**

- `client.js` 里 `window.__ModuleLoader__.load({ id })` 的 id。宿主的客户端模块系统把**解析后的包名**当作浏览器模块身份（`WebBootGraph` 的 `row.id`），bundle 路由也按包名拼（`plugins/??<包名>/client.js&rev=…`）。id 与包名不一致时：这条 row 永远注册不上 → 系统按设计回退到该 row 的单资源 combo URL、把同一份 bundle 再执行一次 → 第二次 `register()` 抛 `duplicate factory registration` → 该插件 import 失败，**整页前端 boot 中止**（0.5.3 桌面端「应用无法启动」事故根因）。
  守卫：`tools/check-client-id.mjs`（`npm test` 已包含）；`node tools/check-client-id.mjs <profile>/node_modules` 可一次性审计整机所有客户端插件。

**可以保持原样（与模块身份无关）**

- `src/index.mjs` 的 `NAME = 'dsh-approval-gate'`：审计前缀与日志标签；
- `$DSH_HOME/auto-approve/` 数据目录：与包名无关，改包名不会搬移或丢失 `allowlist.json` / `learning.json` / `audit.log`；
- UI 插槽 id（`dsh-approval-gate.notice` / `.history` / `.settings`）：前端状态键与排序，保持稳定可让上游版平滑替换；
- 样式标记 `data-plugin-css="dsh-approval-gate"`：纯装饰属性，模块系统按 owner 记录样式，不依赖它的取值。

## 与上游的同步策略

上游已停更，**不再做机械同步**。若上游恢复更新（有 PR 合并或新版本发布），处理原则：

1. 先读上游 diff，按 `CHANGELOG.md` 里记录的修复清单逐项比对，避免把已修的 bug 改回去；
2. 上游新增的功能特性优先并入；本项目的修复保持为独立提交，便于三方合并；
3. 每次并入后必须跑一遍「验证」章节的检查（`--dump-config` + 数据文件 + 活体探针）。

## 贡献

Issue / PR 都欢迎，尤其：

- 宿主 DSH 版本升级后的签名漂移（本插件依赖 `permissionPresets` / `sessionProjections` 内部 API）；
- 风险判定误报/漏报样本（附 `audit.log` 片段与操作类型）。

提交前请确保 `npm test` 通过（两个入口的 `node --check` + 客户端 bundle id 校验 + 8 条用例），并说明测试过的 DSH 版本与 profile 类型（`web` / `desktop`）。

## 本项目相对上游的改造方式（可重建）

上游 10 个 open PR 全部 **无法** `git apply` 到 main（PR 基线 `9e0eefd` 早于 `8419bc37`，patch context 已漂移），所以改造以「锚点替换脚本」形式保存，可直接复现、也可在上游再更新时重跑：

- `apply-fork.mjs`：服务端 `src/index.mjs` 的 24 处改造。每处都要求锚点**恰好命中 1 次**，改完自动 `node --check`，失败即中止（不会半途写坏）。
- `patches/*.frag`：各改造点的完整新代码（profile 解析、设置页状态、一键初始化、词边界匹配、判定模型解析、flash 调用、重试包装、路由守卫、模型 API）。
- `apply-fork-client.mjs`：前端 `client.js` 的 4 处改造（判定模型输入框、初始化卡片显示实际路径与歧义提示）。
  注意：从上游覆盖 `client.js` 后，`__ModuleLoader__.load({ id })` 要手工改回**包名**（锚点脚本不管这一处，`npm test` 会拦下）。

同步上游新版本时的步骤：

1. 取上游新 tarball 覆盖 `src/`、`client.js`、`cordis.patch.yml`、`README*.md`、`LICENSE`；
2. 跑 `node apply-fork.mjs && node apply-fork-client.mjs`（锚点漂移会立刻报错，据此更新对应 `.frag`）；
3. `npm test`（含客户端 bundle id 校验；从上游覆盖过 `client.js` 时会被它拦下）；
4. 更新版本号与 CHANGELOG。

## 上游关系

本仓库已是**独立仓库**（不再是 fork），但历史完整建立在上游 `main`（`8419bc37`）之上，因此这些命令仍然有效：

```sh
git remote add upstream https://github.com/moon09300731/dsh-approval-gate.git   # 首次
git fetch upstream && git log --oneline HEAD..upstream/main                      # 看上游有没有新提交
git diff upstream/main --stat                                                    # 看本项目相对上游的全部改动
```

若上游恢复维护，可直接在本仓库开 PR，或用 rebase 把本项目的提交叠到新的上游 `main` 上（若 `src/` 结构变化大，退回上面的锚点脚本流程更稳）。上游 issue #25 下留有一条根因说明（2026-10-22），供后来者检索。

## 已知未修（欢迎 PR）

- 黑名单词表未系统性重整（本项目只改匹配方式为词边界）。
- 风险判定仍只依据工具名、目标模式与模型/用户填写的说明文本；不解析工具真实参数，存在被说明文字误导的固有局限。
- `allowlist.json` 的学习机制仍以启发式指纹为准，没有独立沙箱隔离；高安全场景建议保持人工或停用学习。
- 静态依赖宿主内部 API（`permissionPresets`、`approval/request`、`session.readEvents`、`llm.stream`、`agentDefaultModel`、`webServer`）；DSH 升级后需重跑 `CHANGELOG.md` 与 README 的验证步骤。

## 上游仍有新 issue 时的接续做法（2026-12）

本仓已是独立仓，无法代替上游关闭 issue、置顶或改上游 README；能稳定做的是：

1. **在本仓留一张唯一的存量对照表**：现有 issue #2（「上游存量账」）在每次上游新增 issue/PR 后更新一行；从上游搜来的用户先看到它，避免重复登记。
2. **上游新 issue 回复统一模板**：先感谢并给出版本事实（npm `dsh-approval-gate` 停在 0.5.0；GitHub 上游 main 停在 0.5.2；已修复并发布的社区版是 `@xiaochaz/dsh-approval-gate` v0.5.6），再贴安装/tgz 直装命令，最后请对方到本仓开新 issue（附 DSH 版本、profile、插件版本、`audit.log` 片段）。只回复与问题直接相关的技术事实，不在每个 issue 下复制整篇公告。
3. **让上游 owner 做唯一能做的三件事**：请把本仓写进上游 README 顶部（「项目已由 xiaochaZ 接续维护」并附链接）、在 npm 把 `dsh-approval-gate` 的 latest 指向新包或直接发一条 deprecate 说明、或者把仓库/issue 迁移给你（transfer 或加为 maintainer）。owner 无回应时，这三件都不能由本仓单方面完成。
4. **把入口做小**：本仓 README 顶部与 package 描述已写明社区接续；Release notes 每次附安装命令；新 issue 模板要求版本三要素（DSH 版本 / profile / 插件版本）与 `audit.log` 片段。
5. **可选的自动化（需用户同意后再上）**：在本仓加一个定时 GitHub Actions，轮询上游 `issues?state=open`，发现新 issue 时在本仓建/更新一张镜像卡或发通知；它只能提醒，不能替上游改 issue。不要为此重新启用 fork 的 issues（当前 fork 镜像仓已设 `has_issues=false`）。
6. **npm 渠道是最大缺口**：只要 npm 上的 `dsh-approval-gate` 仍是 0.5.0，新用户 `npm install` 就会继续踩旧 bug 来上游报 issue。需要尽快用 npm 账号登录后发布 `@xiaochaz/dsh-approval-gate@0.5.6`（或由 owner deprecate 旧包）；网络/人机验证阻断时只影响这个动作，不影响 GitHub Release 分发。
