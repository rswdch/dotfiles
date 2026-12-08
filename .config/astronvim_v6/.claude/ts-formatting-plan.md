# TS/JS formatting: eslint now, oxfmt later

## Context
- Repos (node-api-gateway/base, bff2) format TS via eslint + `eslint-plugin-prettier` (banno-prism config, 80 cols). CI: `eslint src/ test/`.
- oxfmt (terminus-configs) is used for json/jsonc/yaml/md only today. Default print width differs (100), so oxfmt on TS would disagree with eslint/prettier.
- Repos moving to oxfmt for TS soon.

## Current state (done)
- `mason.lua`: installs only `eslint-lsp`.
- `astrolsp.lua`: eslint `on_attach` defines `:LspEslintFixAll` and runs it on `BufWritePre`. (Old `:EslintFixAll` no longer exists in current nvim-lspconfig; overriding `on_attach` drops the default that defines the new one.)
- `ts_formatter = "eslint"` flag at top of `astrolsp.lua`; drives oxfmt `filetypes`, `ignore_filetypes`, and whether the eslint save hook registers.
- `format_on_save`: enabled globally; while flag is `"eslint"`, `ignore_filetypes` = typescript, typescriptreact, javascript, javascriptreact (eslint owns TS/JS). `yaml` is no longer ignored (oxfmt formats it).
- `servers = { "eslint", "oxfmt" }`; oxfmt `filetypes` = json, jsonc, yaml, markdown.
- `snacks.lua` migrated from v5.

## oxfmt LSP facts
- `oxfmt --lsp`; nvim-lspconfig ships `lsp/oxfmt.lua`.
- Prefers `<root>/node_modules/.bin/oxfmt` (no Mason install needed).
- Attaches wherever `oxfmt.config.ts` / `.oxfmtrc.json(c)` exists above the buffer. Default filetypes include TS/JS, so it MUST be restricted while eslint owns TS.

## Plan: now (DONE, see Current state)
1. Add `ts_formatter = "eslint"` flag at top of `astrolsp.lua` (`"eslint" | "oxfmt"`).
2. Enable `oxfmt` server with `filetypes` overridden to `json`, `jsonc`, `yaml`, `markdown`.
3. Remove `yaml` from `ignore_filetypes` so oxfmt formats it on save.
4. Keep `typescript`/`javascript` in `ignore_filetypes`; keep eslint fix-on-save.

## Plan: when repos move to oxfmt
1. Set `ts_formatter = "oxfmt"` (one-line change). The flag then:
   - adds typescript, typescriptreact, javascript, javascriptreact to the oxfmt `filetypes`
   - skips registering the eslint fix-on-save hook
   - clears the TS/JS `ignore_filetypes`
2. Optional: drop `eslint-lsp` from `mason.lua` if eslint is no longer used for linting.

## Mixed period
Use the single flag; flip when most repos have migrated. Per-repo auto-detect is unreliable (oxfmt.config.ts already exists in eslint repos). If wanted: key on `package.json` containing `eslint-plugin-banno-prism`.

## Open items
- Consider `markdown` in `ignore_filetypes` if oxfmt isn't wanted on md (repos use oxfmt + markdownlint-cli2).
- `.neoconf.json` (`Lua.format.enable=false` for lua_ls) is likely ignored in v6; set in `lsp/lua_ls.lua` if stylua should be sole Lua formatter.

## Notes from implementation
- `"eslint"` is in `servers` even though Mason installs it; otherwise mason-lspconfig enables it after the first buffer's FileType and it doesn't attach to the file nvim was opened with. Keep it when dropping/keeping Mason.
- Verified headless in bff2: TS -> eslint only (`:LspEslintFixAll` defined, no oxfmt); json/markdown -> oxfmt.
- Not verified: an interactive save on a real TS file (eslint fix only applies once the server has produced diagnostics, so a very fast save after open may not format).
- Earlier scratch-copy test confirmed `:LspEslintFixAll` reformats to the repo's prettier output.
