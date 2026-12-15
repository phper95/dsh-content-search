# dsh-content-search 🧭

> A global conversation-content search plugin for DeepSeek Harness: **full-text search across all workspaces and sessions**, message-level hits, keyword highlighting, and **one-click jump to the exact message**.

[中文 README](./README.md) | [GitHub Repository](https://github.com/phper95/dsh-content-search) | [npm](https://www.npmjs.com/package/@phper95/dsh-content-search)

## ⚠️ About this project

Forked from [animerqi/dsh-global-search](https://github.com/animerqi/dsh-global-search) (MIT),
with fixes for **dsh 0.2.3+ (`session.v4` log format)**: the original was completely unusable there.

| # | Issue | Symptom | Fix |
|---|---|---|---|
| 1 | Log filename hard-coded as `session.jsonl.zstd` | 0 sessions indexed, search always empty | Probe `session*.jsonl(.zstd)` automatically |
| 2 | Click used `ctx.get('sessions').open()` | Service gone in newer dsh, click did nothing | Use `uiWorkspace.openSession(id)`, keep old API as fallback |
| 3 | Role filter ran before text matching | Correct message filtered out by `[data-message-bubble]`, never located | Text match first, role only as fallback check |

Original work © animerqi — see [LICENSE](./LICENSE).

## ✨ Features

- 🔍 **Global full-text search**: search user messages and assistant replies across every workspace and every historical session (no longer limited to conversation titles)
- 📍 **Message-level hits**: results pinpoint the exact message in a session, showing role (Q/A), timestamp, and context snippet
- ✨ **Keyword highlighting**: matched keywords are highlighted in the snippet for instant scanning
- 🎯 **Precise jump**: clicking a result opens the session and **auto-scrolls to that message** with a flash highlight
- ⌨️ **Ctrl+F shortcut**: summon the search panel anytime (Cmd+F on Mac); pressing again while open refocuses the input
- 📶 **Indexing progress**: automatically scans all sessions on first use, with live progress in the UI
- 🔄 **Live incremental updates**: new messages are appended to the index via event listeners — no manual rebuild
- 🎨 **Non-intrusive UI**: transparent overlay keeps the background untouched; only the search panel appears; click outside or press Esc to close

## 📥 Installation

### Prerequisites

- **DeepSeek Harness** installed (desktop app DeepWharf or CLI)
- The plugin relies on the **Web UI** (`profiles/web`), so use it through the Web interface

### Step 0: Locate DSH_HOME

The plugin installs under the DSH data directory. Find yours first:

| Scenario | DSH_HOME |
|---|---|
| Desktop DeepWharf (Windows) | `%APPDATA%\DeepWharf\harness` |
| Standard install (default) | `~/.dsh` |
| Custom (with `$DSH_HOME` env var set) | `$DSH_HOME` |

The steps below use `%APPDATA%\DeepWharf\harness` as an example — replace it with your actual path.

### Method 1: npm install (recommended)

Published on npm: **[@phper95/dsh-content-search](https://www.npmjs.com/package/@phper95/dsh-content-search)**

```bash
dsh plugin --profile web add @phper95/dsh-content-search
```

This installs the package into the profile (`~/.dsh/profiles/web/`) and registers it in
`dsh.profile.bundles`. The bundle's own `cordis.patch.yml` is merged by dsh automatically.

Restart afterwards:

```bash
systemctl --user restart dsh-web        # or restart the desktop app
```

<details>
<summary>Equivalent manual steps if the command is unavailable</summary>

```bash
# 1. install into the profile
cd ~/.dsh/profiles/web && pnpm add @phper95/dsh-content-search

# 2. register the bundle (edit package.json, append to dsh.profile.bundles)
#    "@phper95/dsh-content-search"

# 3. restart
systemctl --user restart dsh-web
```

</details>

### Method 2: Local source install (development / unpublished)

```bash
git clone https://github.com/phper95/dsh-content-search.git
cp -r dsh-content-search ~/.dsh/plugins/dsh-content-search

# scoped packages need two directory levels
mkdir -p ~/.dsh/profiles/node_modules/@phper95
ln -s ~/.dsh/plugins/dsh-content-search ~/.dsh/profiles/node_modules/@phper95/dsh-content-search
```

Then edit `~/.dsh/profiles/web/package.json`:

```json
{
  "dependencies": {
    "@phper95/dsh-content-search": "link:../../plugins/dsh-content-search"
  },
  "dsh": {
    "profile": {
      "bundles": ["...existing...", "@phper95/dsh-content-search"]
    }
  }
}
```

### Verify the installation

- ✅ A **「内容搜索 / Content Search」** button appears at the bottom of the sidebar (or press **Ctrl+F**)
- ✅ Typing a keyword finds content from historical sessions
- ✅ `http://127.0.0.1:<port>/api/content-search/status` returns `phase: ready`

```bash
curl -s "http://127.0.0.1:3080/api/content-search/status" | head -c 200
# expected: {"phase":"ready","started":true,"scanned":197,"total":197,"failed":0,"sessions":193,...}
```

> If `sessions: 0` while `scanned` is greater than 0, dsh changed its log filename again —
> extend the file probe list in `lib/index.js` (`session*.jsonl(.zstd)`).

### Upgrading

```bash
# npm install
dsh plugin --profile web add @phper95/dsh-content-search@latest
# or
cd ~/.dsh/profiles/web && pnpm update @phper95/dsh-content-search

# source install
cd ~/.dsh/plugins/dsh-content-search && git pull

systemctl --user restart dsh-web
```

## 🚀 Usage

1. Click the **「内容搜索 / Content Search」** button at the bottom of the sidebar, or press **Ctrl+F** (Cmd+F on Mac)
2. Type a keyword (Chinese, English, code fragments — any substring works), results appear in a moment
3. Click any **hit snippet** → the session opens and auto-scrolls to that message (flash highlight)
4. Click the session title area → opens the session (positioned at the first hit)
5. Click outside the panel or press **Esc** to close

## 🏗️ Architecture

```
lib/index.js    Host half: scans session logs (multi-frame zstd + JSONL events) → in-memory index → HTTP search API
lib/client.js   Client half: sidebar button + search panel + hotkey + DOM-based jump positioning (React)
```

- Session log location: `<DSH_HOME>/sessions/<workspace>/<session-id>/session.jsonl.zstd`
  (auto-detects `$DSH_HOME`, `~/.dsh`, `%APPDATA%\DeepWharf\harness`)
- Search API:
  - `GET /api/content-search?q=<keyword>&limit=<count>` → results (with snippet highlight offsets and DOM-location fingerprints)
  - `GET /api/content-search/status` → index status
  - `POST /api/content-search/rescan` → force a full index rebuild
- Jump positioning: the Host returns a `fingerprint` per hit (text with markdown symbols and whitespace stripped); the Client matches `[data-chat-anchor-key]` message blocks in the session DOM and scrolls to highlight, with multi-candidate fallbacks (keyword / raw prefix)

## ⚙️ Development Notes (pitfalls we hit)

- **Cordis `inject` must declare service dependencies**: with `inject: []`, `apply` runs immediately and `ctx.get('webServer')` returns `undefined`, silently skipping route registration; declaring `inject: ['webServer']` makes Cordis wait for the service before calling `apply`. Same for the client half (`exports.inject = ['timer']`).
- **Session logs are multi-frame zstd containers**: `session.jsonl.zstd` is a concatenation of independent zstd frames (append-written); it cannot be decompressed as a whole — parse frame boundaries first, then decompress frame by frame.
- **Client-half service access**: `ctx.get(name)` needs no declaration; `ctx.name` property access must be declared in `inject` (dynamic-package whitelist).
- Test: `node test-host.mjs` (standalone mock ctx verifying scan and search logic).

## 📝 Limitations

- The index lives in memory and is rebuilt automatically after an app restart (usually within seconds, with progress shown in the UI)
- Session logs larger than 64MB are skipped (to bound memory usage)
- Up to the first 20000 characters of each message are indexed
- Jump positioning depends on message blocks being rendered; if very early history isn't loaded, the session still opens

## 📄 License

[MIT](./LICENSE) © 2026 animerqi
