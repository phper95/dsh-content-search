# dsh-content-search 🧭

> DeepSeek Harness 全局对话内容搜索插件：**跨所有工作区全文搜索会话内容**，消息级命中 + 关键词高亮 + **一键跳转到具体消息位置**。

[English README](./README.en.md) | [GitHub 仓库](https://github.com/phper95/dsh-content-search) | [npm](https://www.npmjs.com/package/@phper95/dsh-content-search)

## ⚠️ 关于本项目

本仓库 fork 自 [animerqi/dsh-global-search](https://github.com/animerqi/dsh-global-search)（MIT），
针对 **dsh 0.2.3+（session.v4 日志格式）** 修复了三个导致插件在较新版本上完全不可用的问题：

| # | 问题 | 现象 | 修复 |
|---|---|---|---|
| 1 | 日志文件名硬编码 `session.jsonl.zstd` | 新版是 `session.v4.jsonl.zstd`，索引为 0 条，搜索无结果 | 自动探测 `session*.jsonl(.zstd)`，兼容新旧版本 |
| 2 | 点击结果用 `ctx.get('sessions').open()` | 新版该服务不存在，点击无任何反应 | 改用 `uiWorkspace.openSession(id)`，并保留旧 API 回退 |
| 3 | 角色过滤先于文本匹配 | 正确消息被 `[data-message-bubble]` 判定提前过滤，永远定位不到 | 文本匹配优先，角色仅作降级校验；并按证据长度排序避免短词误命中 |

原项目版权归 animerqi 所有，见 [LICENSE](./LICENSE)。

## ✨ 功能

- 🔍 **全局全文搜索**：搜索所有工作区、所有历史会话的用户消息与助手回复内容（不再局限于对话标题）
- 📍 **消息级命中**：结果精确到会话里的某条消息，显示角色（问/答）、时间与上下文片段
- ✨ **关键词高亮**：命中片段中的关键词高亮显示，一眼定位
- 🎯 **精确跳转**：点击结果打开会话并**自动滚动到该条消息**，闪烁高亮提示
- ⌨️ **Ctrl+F 快捷键**：随时呼出搜索面板（Mac 为 Cmd+F），已打开时再次按下聚焦输入框
- 📶 **索引进度**：首次使用自动扫描全部会话，界面实时显示索引进度
- 🔄 **实时增量**：新消息通过事件监听增量入索引，无需手动重建
- 🎨 **无侵入 UI**：透明遮罩，背景完全不变，只有搜索面板浮出；点击面板外区域或 Esc 关闭

## 📥 安装方式

### 前提

- 已安装 **DeepSeek Harness**（桌面版 DeepWharf 或 CLI 均可）
- 插件依赖 **Web 界面**（`profiles/web`），请通过 Web 界面使用

### 第 0 步：确定 DSH_HOME

插件会安装到 DSH 数据目录下，先确认它在哪里（三者取其一）：

| 场景 | DSH_HOME |
|---|---|
| 桌面版 DeepWharf（Windows） | `%APPDATA%\DeepWharf\harness` |
| 标准安装（默认） | `~/.dsh`（即 `%USERPROFILE%\.dsh`） |
| 自定义（设置了 `$DSH_HOME` 环境变量） | `$DSH_HOME` |

下面的 npm 安装方式不需要手动指定这些路径；只有「方式二（本地源码安装）」才需要按上表替换路径。

### 方式一：npm 安装（推荐）

已发布到 npm：**[@phper95/dsh-content-search](https://www.npmjs.com/package/@phper95/dsh-content-search)**

```bash
dsh plugin --profile web add @phper95/dsh-content-search
```

该命令会把包装进 profile（`~/.dsh/profiles/web/`）并自动登记到 `dsh.profile.bundles`，
包自带的 `cordis.patch.yml` 由 dsh 自动合并。

装完重启：

```bash
systemctl --user restart dsh-web        # 或重启桌面应用
```

<details>
<summary>命令不可用时的等价手动步骤</summary>

```bash
# 1. 装进 profile
cd ~/.dsh/profiles/web && pnpm add @phper95/dsh-content-search

# 2. 登记 bundle（编辑 package.json，在 dsh.profile.bundles 末尾加一条）
#    "@phper95/dsh-content-search"

# 3. 重启
systemctl --user restart dsh-web
```

</details>

### 方式二：本地源码安装（开发 / 未发布时的用法）

```bash
git clone https://github.com/phper95/dsh-content-search.git
cp -r dsh-content-search ~/.dsh/plugins/dsh-content-search

# scope 包需要两级目录
mkdir -p ~/.dsh/profiles/node_modules/@phper95
ln -s ~/.dsh/plugins/dsh-content-search ~/.dsh/profiles/node_modules/@phper95/dsh-content-search
```

再编辑 `~/.dsh/profiles/web/package.json`：

```json
{
  "dependencies": {
    "@phper95/dsh-content-search": "link:../../plugins/dsh-content-search"
  },
  "dsh": {
    "profile": {
      "bundles": ["...已有的...", "@phper95/dsh-content-search"]
    }
  }
}
```

### 验证安装

- ✅ 侧边栏底部出现 **「内容搜索」** 按钮（或按 **Ctrl+F** 呼出面板）
- ✅ 输入关键词能搜到历史会话内容
- ✅ `http://127.0.0.1:<端口>/api/content-search/status` 返回 `phase: ready`

```bash
curl -s "http://127.0.0.1:3080/api/content-search/status" | head -c 200
# 期望: {"phase":"ready","started":true,"scanned":197,"total":197,"failed":0,"sessions":193,...}
```

> 若 `sessions: 0` 而 `scanned` 大于 0，说明 dsh 又换了日志文件名，需要扩展
> `lib/index.js` 里的文件探测列表（`session*.jsonl(.zstd)`）。

### 升级插件

```bash
# npm 安装的
dsh plugin --profile web add @phper95/dsh-content-search@latest
# 或
cd ~/.dsh/profiles/web && pnpm update @phper95/dsh-content-search

# 源码安装的
cd ~/.dsh/plugins/dsh-content-search && git pull

systemctl --user restart dsh-web
```

## 🚀 使用

1. 点击侧边栏底部的 **「内容搜索」** 按钮，或按 **Ctrl+F**（Mac：Cmd+F）
2. 输入关键词（支持中文、英文、代码片段等任意子串），稍候即出结果
3. 点击任意**命中片段** → 自动打开对应会话并滚动定位到该消息（闪烁高亮）
4. 点击会话标题区 → 打开会话（定位到首个命中）
5. 点击面板外区域或按 **Esc** 关闭面板

## 🏗️ 架构

```
lib/index.js    Host 半：扫描会话日志（多帧 zstd + JSONL 事件）→ 内存索引 → HTTP 搜索 API
lib/client.js   Client 半：侧边栏按钮 + 搜索面板 + 快捷键 + DOM 定位跳转（React）
```

- 会话日志位置：`<DSH_HOME>/sessions/<工作区>/<会话ID>/session.jsonl.zstd`
  （自动探测 `$DSH_HOME`、`~/.dsh`、`%APPDATA%\DeepWharf\harness`）
- 搜索 API：
  - `GET /api/content-search?q=<关键词>&limit=<数量>` → 搜索结果（含 snippet 高亮偏移与 DOM 定位指纹）
  - `GET /api/content-search/status` → 索引状态
  - `POST /api/content-search/rescan` → 强制重建索引
- 跳转定位：Host 返回每条命中的 `fingerprint`（剥离 markdown 符号与空白后的文本指纹），Client 在会话 DOM 中匹配 `[data-chat-anchor-key]` 消息块并滚动高亮；配有多候选回退（关键词 / 原始前缀）

## ⚙️ 开发要点（踩坑记录）

- **Cordis `inject` 必须声明依赖服务**：`inject: []` 会让 `apply` 立即执行，`ctx.get('webServer')` 拿到 `undefined` 导致路由注册被静默跳过；声明 `inject: ['webServer']` 后 cordis 会等服务就绪再 `apply`。Client 半同理（`exports.inject = ['timer']`）。
- **会话日志是多帧 zstd 容器**：`session.jsonl.zstd` 是多个独立 zstd 帧拼接（追加写入），不能整体解压；需按帧格式解析边界后逐帧解压。
- **Client 半服务访问**：`ctx.get(name)` 无需声明；`ctx.name` 属性访问必须声明在 `inject` 里（动态包白名单）。
- 测试：`node test-host.mjs`（独立 mock ctx 验证扫描与搜索逻辑）。

## 📝 限制

- 索引保存在内存中，应用重启后自动重建（一般几秒内完成，界面有进度提示）
- 单个会话日志超过 64MB 会被跳过（防止占用过多内存）
- 每条消息最多索引前 20000 字符
- 跳转定位依赖消息块已渲染；极早期历史消息若未加载，至少会打开对应会话

## 📄 许可证

[MIT](./LICENSE) © 2026 animerqi
