# commandcode-go-opencode-provider

[Command Code](https://commandcode.ai) API provider for [opencode](https://opencode.ai). Use Claude, GPT, Gemini, DeepSeek, Qwen, Kimi, GLM, MiniMax, Step, and other models through a single API key.

> **衍生自** [brent-weatherall/opencode-commandcode-provider](https://github.com/brent-weatherall/opencode-commandcode-provider) — 原始專案由 [Brent Weatherall](https://github.com/brent-weatherall) 建立。

### 本 fork 主要改動

- **本機 command-code 自動讀取**：啟動時優先從本機安裝的 `command-code` npm 套件讀取完整模型清單與推理程度（`reasoningEfforts`），找不到才退回 bundled `models.json`
- **推理程度 variants 自動生成**：所有具備 `reasoningEfforts` 的模型會自動產生 `variants`（如 `low` / `medium` / `high` / `xhigh` / `max`），升級本機 `command-code` 後無需手動 sync 即可取得新模型與推理程度
- **共用 catalog 模組**：`src/catalog.ts` 提供統一的套件解析、bundle 萃取與模型建構邏輯，同時供 plugin 與 sync 指令使用
- **缺成本資料的模型不再被丟棄**：改用保守預設成本保留模型，確保上游新增的模型不會因缺少成本資料而消失
- **同名模型自動消歧**：相同顯示名稱的模型（如 `MiniMax M3` / `MiniMax M3 Free`）會自動加上區分後綴
- **Windows 相容**：修正 sync 指令 `/tmp` 硬編碼改為 `os.tmpdir()`

## Quick Start

### 1. Install

```bash
opencode plugin commandcode-go-opencode-provider
```

This installs the provider and registers all available models automatically.

### 2. Connect

Run `/connect` in opencode, search for **Command Code**, and enter your API key:

```
/connect
```

### 3. Select a model

Run `/models` to pick from available models:

```
/models
```

## Manual Configuration

If you prefer to configure manually, add this to your `opencode.json`:

```json
{
  "plugin": ["commandcode-go-opencode-provider/server"],
  "provider": {
    "commandcode": {
      "npm": "commandcode-go-opencode-provider",
      "name": "Command Code",
      "env": ["COMMANDCODE_API_KEY"]
    }
  },
  "model": "commandcode/deepseek-v4-flash"
}
```

The plugin auto-registers models at startup. It prefers the model catalog (including reasoning effort variants) from a locally installed [`command-code`](https://www.npmjs.com/package/command-code) package, and falls back to the bundled [`models.json`](./models.json) if that package is not found. You only need the `provider.commandcode` block — no need to list individual models.

Optional overrides:

- Env: `COMMANDCODE_PACKAGE_PATH` — path to the `command-code` package root (or its `dist/index.mjs`)
- Config file `~/.config/opencode/commandcode-go-opencode-provider.json`:
  ```json
  {
    "commandCodePackagePath": "C:/Users/you/AppData/Roaming/npm/node_modules/command-code",
    "disableModelSync": false
  }
  ```

### Environment Variable

Set `COMMANDCODE_API_KEY` instead of using `/connect`:

```bash
COMMANDCODE_API_KEY=your-key opencode
```

## Available Models

| Model ID | Name | Tier | Reasoning | Context |
|---|---|---|---|---|
| `claude-fable-5`                           | Claude Fable 5              | premium      | yes | 1M     |
| `claude-haiku-4-5-20251001`                | Claude Haiku 4.5            | premium      | no  | 200K   |
| `claude-opus-4-7`                          | Claude Opus 4.7             | premium      | yes | 1M     |
| `claude-opus-4-8`                          | Claude Opus 4.8             | premium      | yes | 1M     |
| `claude-sonnet-4-6`                        | Claude Sonnet 4.6           | premium      | yes | 1M     |
| `claude-sonnet-5`                          | Claude Sonnet 5             | premium      | yes | 1M     |
| `gpt-5.3-codex`                            | GPT-5.3 Codex               | premium      | yes | 400K   |
| `gpt-5.4`                                  | GPT-5.4                     | premium      | yes | 400K   |
| `gpt-5.4-mini`                             | GPT-5.4 Mini                | premium      | yes | 400K   |
| `gpt-5.5`                                  | GPT-5.5                     | premium      | yes | 256K   |
| `gpt-5.6-luna`                             | GPT-5.6 Luna                | premium      | yes | 1M     |
| `gpt-5.6-sol`                              | GPT-5.6 Sol                 | premium      | yes | 1M     |
| `gpt-5.6-terra`                            | GPT-5.6 Terra               | premium      | yes | 1M     |
| `deepseek/deepseek-v4-flash`               | DeepSeek V4 Flash           | open-source  | yes | 1M     |
| `deepseek/deepseek-v4-pro`                 | DeepSeek V4 Pro             | open-source  | yes | 1M     |
| `google/gemini-3.1-flash-lite`             | Gemini 3.1 Flash Lite       | open-source  | yes | 1M     |
| `google/gemini-3.5-flash`                  | Gemini 3.5 Flash            | open-source  | yes | 1M     |
| `zai-org/GLM-5`                            | GLM-5                       | open-source  | no  | 200K   |
| `zai-org/GLM-5.1`                          | GLM-5.1                     | open-source  | no  | 200K   |
| `moonshotai/Kimi-K2.5`                     | Kimi K2.5                   | open-source  | no  | 256K   |
| `moonshotai/Kimi-K2.6`                     | Kimi K2.6                   | open-source  | no  | 256K   |
| `MiniMaxAI/MiniMax-M2.5`                   | MiniMax M2.5                | open-source  | no  | 200K   |
| `MiniMaxAI/MiniMax-M2.7`                   | MiniMax M2.7                | open-source  | no  | 1M     |
| `Qwen/Qwen3.6-Max-Preview`                 | Qwen 3.6 Max Preview        | open-source  | yes | 1M     |
| `Qwen/Qwen3.6-Plus`                        | Qwen 3.6 Plus               | open-source  | yes | 1M     |
| `Qwen/Qwen3.7-Max`                         | Qwen 3.7 Max                | open-source  | yes | 1M     |
| `stepfun/Step-3.5-Flash`                   | Step 3.5 Flash              | open-source  | yes | 1M     |

Full model list is maintained in [`models.json`](./models.json) as a fallback. Upgrade your local/global `command-code` install to pick up new models and reasoning efforts on the next OpenCode start. Run `bun run sync` to refresh the committed `models.json` from local `command-code` (or npm latest with `--remote`).

## Development

```bash
git clone https://github.com/FanFan4204/opencode-commandcode-provider.git
cd commandcode-go-opencode-provider
bun install
```

For local testing, create `opencode.local.json` (gitignored) with `file://` paths:

```json
{
  "plugin": ["file:///path/to/commandcode-go-opencode-provider/server"],
  "provider": {
    "commandcode": {
      "npm": "file:///path/to/commandcode-go-opencode-provider",
      "name": "Command Code (local)",
      "env": ["COMMANDCODE_API_KEY"]
    }
  }
}
```

Run `opencode --config opencode.local.json` to test with your local build.

### Sync Models

```bash
bun run sync              # update models.json from local command-code (npm latest if missing)
bun run sync -- --remote  # force download latest command-code tarball from npm
bun run sync:global       # update models.json + write to ~/.config/opencode/opencode.jsonc
```

At runtime OpenCode does not need `bun run sync` if `command-code` is installed locally or globally — the plugin scrapes that package on startup.

## License

MIT
