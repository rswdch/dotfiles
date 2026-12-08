# TS/JS formatting: eslint now, oxfmt later

## Context
- Repos (node-api-gateway/base, bff2) format TS via eslint + `eslint-plugin-prettier` (banno-prism config, 80 cols). CI: `eslint src/ test/`.
- oxfmt (terminus-configs) is used for json/jsonc/yaml/md only today. Default print width differs (100), so oxfmt on TS would disagree with eslint/prettier.
- Repos moving to oxfmt for TS soon.

## Current state (done)
- `mason.lua`: installs only `eslint-lsp`.
- `astrolsp.lua`: eslint `on_attach` defines `:LspEslintFixAll` and runs it on `BufWritePre`. (Old `:EslintFixAll` no longer exists in current nvim-lspconfig; overriding `on_attach` drops the default that defines the new one.)
- `format_on_save`: enabled globally; `ignore_filetypes` = yaml, typescript, javascript (eslint owns TS/JS).
- `snacks.lua` migrated from v5.

## oxfmt LSP facts
- `oxfmt --lsp`; nvim-lspconfig ships `lsp/oxfmt.lua`.
- Prefers `<root>/node_modules/.bin/oxfmt` (no Mason install needed).
- Attaches wherever `oxfmt.config.ts` / `.oxfmtrc.json(c)` exists above the buffer. Default filetypes include TS/JS, so it MUST be restricted while eslint owns TS.

## Plan: now
1. Add `ts_formatter = "eslint"` flag at top of `astrolsp.lua` (`"eslint" | "oxfmt"`).
2. Enable `oxfmt` server with `filetypes` overridden to `json`, `jsonc`, `yaml`, `markdown`.
3. Remove `yaml` from `ignore_filetypes` so oxfmt formats it on save.
4. Keep `typescript`/`javascript` in `ignore_filetypes`; keep eslint fix-on-save.

## Plan: when repos move to oxfmt
1. Flip `ts_formatter = "oxfmt"`: add typescript, typescriptreact, javascript, javascriptreact to the oxfmt `filetypes`.
2. Skip registering the eslint fix-on-save hook.
3. Remove typescript/javascript from `ignore_filetypes`.
4. Optional: drop `eslint-lsp` from `mason.lua` if eslint is no longer used for linting.

## Mixed period
Use the single flag; flip when most repos have migrated. Per-repo auto-detect is unreliable (oxfmt.config.ts already exists in eslint repos). If wanted: key on `package.json` containing `eslint-plugin-banno-prism`.

## Open items
- Consider `markdown` in `ignore_filetypes` if oxfmt isn't wanted on md (repos use oxfmt + markdownlint-cli2).
- `.neoconf.json` (`Lua.format.enable=false` for lua_ls) is likely ignored in v6; set in `lsp/lua_ls.lua` if stylua should be sole Lua formatter.
