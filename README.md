# d — Arch Linux bash command generator

`d [prompt]` → prints a single valid Arch Linux bash command to stdout and copies it to the clipboard.

```sh
d "list all node_modules folders recursively"
# → find . -type d -name "node_modules" -prune -print  (also copied to clipboard)

d "show disk usage sorted by size"
d "install ripgrep with pacman"
```

## Stack

- **Bun** + **CoffeeScript** (via `coffeescript` + custom `coffee-loader.mjs` Bun plugin)
- **agl-ai** (`file:../agl` / `bun link agl-ai`) — single microagent via `Agent.factory` + `output_tool`
- **aigw** — agl is a thin client; provider routing (incl. the Muse model via the `meta` provider) lives in aigw, not in `d`

## Microagent

One file — `src/d.coffee` — wraps the entire agent workflow per `agl/docs/MICROAGENT.md`:

- exactly **one** `Agent.factory` with `output_tool: { command: string }`
- zero extra tools, **one** `agent.run` with `<user-request>` XML tag
- typed output (`command`) consumed by deterministic CLI boundary

System prompt focuses the model on Arch Linux bash (pacman, systemctl, find/grep/awk, quoting, `&&` chaining, etc.) and forbids placeholders/markdown.

Deterministic code handles: arg parsing, stdout, and clipboard (`wl-copy` → `xclip -selection clipboard` → `xsel` → `pbcopy` → `clip.exe`) via `spawnSync`.

## Setup — models

`d` talks to aigw (default `localhost:1234`, override via `AIGW`); aigw resolves model specs (`default`, `provider:alias`) and holds all upstream API keys — `d` needs no keys of its own.

1. Model resolution: `D_MODEL` (env, or `.env` in the project dir) > aigw `default` (1s window, no retries) > fallback `meta:muse-ember` (Muse via aigw's `meta` provider).
   Override with `D_MODEL=meta:muse-ember bun src/d.coffee "..."` or `D_MODEL=local:qwen4-35b-a3b-strata bun src/d.coffee "..."`.

2. `.env` is gitignored (see `.gitignore`). Do not commit it. `d` loads it automatically (cwd, then project root); you can also use `bun --env-file .env src/d.coffee "..."`.

3. The Muse fallback requires aigw's `meta` provider to be configured (`~/.config/aigw/config.yaml`: `baseUrl: https://api.meta.ai`, `apiKey`, model alias `muse-ember` → wire id `muse-ember-1.1`).

## Muse model via aigw

Since the agl refactor (thin aigw client), `d` no longer registers a provider module — agl passes model strings through to aigw verbatim, and aigw routes `provider:alias` specs per its config. The Muse model is served as `meta:muse-ember` (wire id `muse-ember-1.1` at `https://api.meta.ai`).

If aigw's `meta` provider is missing or the upstream key lacks access, the fallback returns aigw's `model_not_found` error; pin a working model with `D_MODEL`.

## Install as `d` in $PATH

```sh
# link agl-ai (already cloned at /workspace/agl)
npm --prefix /workspace/daemon-0 install --cache /tmp/npm-cache file:../agl
# or: bun link agl-ai   # (requires bun link setup; falls back to npm file: link in sandbox)

# link d globally (outside sandbox this works; in sandbox use /tmp/bin)
bun link              # or: npm link
# now `d` is available anywhere:
d "compress all pngs in ./images with optipng"

# Sandbox workaround (read-only /home):
mkdir -p /tmp/bin && ln -sf /workspace/daemon-0/bin/d /tmp/bin/d
export PATH="/tmp/bin:$PATH"
# or:
export PATH="/workspace/daemon-0/bin:$PATH"
d "list large files over 100M"
```

Local run without global link:

```sh
bun --preload ./coffee-loader.mjs src/d.coffee "list large files over 100M"
# or via preload auto (bunfig.toml):
bun src/d.coffee "show services that failed"
bun ./bin/d "find and replace foo with bar in all js files"
bun --env-file=.env src/d.coffee "install bat with pacman"
```

## Clipboard

Copies to system clipboard automatically; prints command to stdout regardless. Tries `wl-copy` → `xclip -selection clipboard` → `xsel --clipboard --input` → `pbcopy` → `clip.exe`. Falls back gracefully with a warning if no tool is available. Under Bun, `xclip`'s daemon fork is handled correctly (parent exits quickly); under Node it would hang.

## Project layout

```
daemon-0/
  .env.example          # template for MUSE_API_KEY (copy to .env)
  .gitignore            # ignores .env, node_modules, tmp
  bunfig.toml           # preload = ["./coffee-loader.mjs"]
  coffee-loader.mjs     # Bun plugin to compile .coffee → JS (bare)
  bin/d                 # JS wrapper (imports loader + src/d.coffee)
  src/d.coffee          # ← the single microagent file (factory + output_tool + CLI)
  package.json          # bin { d: "./bin/d" }, dependencies: agl-ai, coffeescript
```
