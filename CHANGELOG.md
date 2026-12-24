# 更新日志

## 1.0.2 — 修复客户端模块注册 id

改为 scope 包名后，`lib/client.js` 里 `__ModuleLoader__.load({ id })` 的 id 仍是旧的
无 scope 名 `dsh-content-search`，而加载器按包名 `@phper95/dsh-content-search` 查找，
导致客户端插件未能注册，侧栏按钮与 Ctrl+F 全部失效（控制台报
`duplicate factory registration for "dsh-content-search"` 和
`loaded without registering "@phper95/dsh-content-search"`）。

修复：模块 id 改为与 `package.json` 的 `name` 完全一致（`@phper95/dsh-content-search`）。

## 1.0.1 — 文档与包信息更新

无代码变更，仅修正仓库与文档信息。

- README（中/英文）：安装方式改为 npm 优先，仓库地址统一指向
  `github.com/phper95/dsh-content-search`；移除 fork 来源链接
- CHANGELOG：移除 fork 来源说明
- LICENSE：版权行改为双署名（保留原作者版权声明 + 本次修改署名）
- 底部版权行改为 `© 2026 phper95`

## 1.0.0 — 适配 dsh 0.2.3+

在 dsh **0.2.3-alpha.4**（日志格式 `session.v4.jsonl.zstd`）上实测修复了三个
导致插件完全不可用的问题。原版在旧版 dsh 上工作正常，下列改动向上兼容。

### 修复

- **会话日志文件名适配**
  - 问题：硬编码 `session.jsonl.zstd`，新版 dsh 使用带版本号的
    `session.v4.jsonl.zstd`，导致扫描 197 个文件后索引仍为 0 条，搜索永远无结果。
  - 修复：先按已知文件名探测，再以正则兜底匹配 `session*.jsonl(.zstd)`，
    并优先选取版本号最高的文件。

- **点击结果无法跳转**
  - 问题：原实现调用 `ctx.get('sessions').open(sessionId)`，该客户端服务在
    新版 dsh 中不存在，调用被 `try/catch` 静默吞掉，点击毫无反应。
  - 修复：改用 `ctx.get('uiWorkspace').openSession(sessionId)`（新版正确的会话
    导航 API），并保留 `workspaceNavigation` 与旧 `sessions.open` 作为回退链。

- **消息定位永远失败**
  - 问题：角色过滤（`[data-message-bubble]`）执行在文本匹配之前。新版 dsh
    并非所有消息块都带该属性，导致正确元素在文本比对前就被 `continue` 跳过。
  - 修复：改为「文本命中优先，角色只作降级校验」；若首轮因角色判定全部跳过，
    自动放宽角色约束重试一次。

- **短词误定位**
  - 问题：证据列表按原顺序匹配，`disk` 这类 4 字符短词在数百条消息中极易
    命中错误位置。
  - 修复：证据按长度降序排序，优先使用最长指纹。

### 改进

- 定位失败时向 console 输出结构化诊断（anchor 数量、候选证据、元素样本），
  便于在新版本上快速判断是「未渲染」还是「匹配逻辑不符」。
- README 安装说明改为 bundle 注册方式，并注明「`sessions: 0` 即日志格式需扩展」。

### 兼容性

| dsh 版本 | 日志文件 | 状态 |
|---|---|---|
| 0.2.x | `session.v4.jsonl.zstd` | ✅ 实测可用 |
| 0.1.x | `session.jsonl.zstd` | ✅ 保留原探测分支 |

### 已知限制（沿用原项目）

- 索引保存在内存，重启后重建；单文件超过 64MB 跳过；每条消息最多索引前 20000 字符。
- 长会话采用虚拟滚动，目标消息若未被渲染到 DOM，定位可能停在会话而非精确消息位置。
