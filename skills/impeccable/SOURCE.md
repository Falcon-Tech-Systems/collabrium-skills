# Source of `impeccable`

- Upstream repository: https://github.com/pbakaus/impeccable
- Upstream path: `.agents/skills/impeccable`
- Upstream commit: `46fe6de8d5e75961bf8c950f2b6126ca9044c7a6` (https://github.com/pbakaus/impeccable/tree/46fe6de8d5e75961bf8c950f2b6126ca9044c7a6/.agents/skills/impeccable)
- Original authors: Paul Bakaus and contributors (Copyright 2025 Paul Bakaus)
- License: Apache-2.0 (full text in `LICENSE`; it governs every file in this folder except this SOURCE.md, apart from the third-party parts named in `NOTICE.md` and below)
- Imported into Falcon-Tech-Systems/collabrium-skills on 2026-12-19

## Which copy

Upstream keeps the skill in many copies (`.agents/skills/impeccable/`, `plugin/skills/impeccable/`, `.claude/skills/impeccable/`, ...). This is the `.agents` copy. It differs from the `plugin` copy in `SKILL.md` and in the hand-off wording of the `reference/` files: the `plugin` and `.claude` copies name Claude Code things (`${CLAUDE_SKILL_DIR}`, `/impeccable` slash commands, `user-invocable`, `argument-hint`), while the `.agents` copy refers to the skill's own folder (`<skill-base-dir>`) and has no harness-specific frontmatter. The `.agents` copy also includes the `agents/` folder (sub-agent definitions for Codex-style harnesses and an `openai.yaml`).

## Changes from upstream

- added `LICENSE`: a copy of the upstream repository's top-level Apache-2.0 LICENSE (Copyright 2025 Paul Bakaus). The skill folder itself has no license file, and upstream's `plugin` copy of SKILL.md says `license: Apache 2.0`; all agree.
- added `NOTICE.md`: a copy of upstream's top-level `NOTICE.md` (third-party notices; upstream has no Apache-2.0 `NOTICE` file). The part that concerns this folder: `reference/ios.md` and `reference/android.md` are distilled from ehmo's `platform-design-skills` (MIT). The notices about the browser extension's fonts and consent rules concern upstream files that are not in this folder.
- frontmatter `license: Apache-2.0 (full text in LICENSE)` added to `SKILL.md` (upstream's `.agents` SKILL.md had no license field). Nothing else in `SKILL.md`, `reference/`, `scripts/` or `agents/` was changed: every other file is byte-identical to the pinned commit.
- this SOURCE.md was added (attribution only)

## Scripts: the owner's explicit exception to CONTRIBUTING step 2

CONTRIBUTING step 2 normally leaves out a skill whose script downloads and runs code, or that carries bundled or minified code. The owner of this catalog asked on 2026-12-19 for the complete upstream folder, "so it works like it would work anywhere else", so all of `scripts/` and `agents/` are kept unchanged. What reading them showed:

### The launcher (`scripts/impeccable`, `scripts/impeccable.cmd`)

A POSIX `sh` script (and its Windows `cmd` twin) that finds and runs the native "engine" binary the skill's commands (`context`, `shot`, `live`, `detect`, `hooks`, ...) need.

- Order it looks in: `$IMPECCABLE_BIN`; a sibling `bin/<os>-<arch>/impeccable` (none is shipped here); `~/.impeccable/bin/impeccable`; the version-pinned cache `$IMPECCABLE_HOME` or `~/.impeccable/bin/<version>/impeccable`; `impeccable` on `PATH`. The home, cache and `PATH` binaries must answer an `engine-probe` handshake with the version in `scripts/VERSION` (0.1.51).
- Last resort, the download: `https://github.com/pbakaus/impeccable/releases/download/engine-v<VERSION>/<asset>` with `<asset>` one of `impeccable-darwin-arm64`, `-darwin-x64`, `-linux-x64`, `-linux-arm64`, `-windows-x64.exe`, fetched with `curl -fsSL --retry 2` (or `wget`). GitHub answers with a redirect to `release-assets.githubusercontent.com`, so two hosts are involved: `github.com` and `release-assets.githubusercontent.com`. The base URL can be overridden only by the operator's environment variable `IMPECCABLE_DOWNLOAD_BASE`; nothing in the skill sets it. There is no other host.
- Verification: the download goes to a staging file `<cache>/bin/<version>/.impeccable.part.<pid>` and its SHA-256 (`shasum -a 256` or `sha256sum`; `certutil` on Windows) must equal the one in `scripts/engine-checksums.txt` for that version and asset, which ships in this folder, never one published beside the binary. No checksum entry, no hash tool, an empty file or a mismatch: it deletes the file and refuses (exit 127). Only then is it made executable and moved to the cache, with a `.verified` stamp (digest and size) that skips re-hashing next time. The cached binary is re-hashed against the manifest if the stamp is missing or stale. The checksums in the manifest are only as trustworthy as this repository: a change to that file is a change to what runs.
- Where it writes: `~/.impeccable/bin/<version>/` (or `$IMPECCABLE_HOME`), and, for the Codex hook-offer commands, `~/.impeccable/codex-plugin-hooks.json`. It sweeps its own stale `.impeccable.part.*` files there. It reads `HOME`, `IMPECCABLE_*`, `OS`, `PROCESSOR_ARCHITECTURE`, `uname`, and (only for its OpenAI/Codex plugin mode, which does not apply here) `CODEX_HOME`, `container`, `KUBERNETES_SERVICE_HOST`, `CODESPACES`, `CHATGPT_SANDBOX`, `OPENAI_SANDBOX` and the presence of `/.dockerenv` and a few paths; it states that it never prints environment values and never reads credential files. Apart from the download it makes no network calls. Its `hooks uninstall-codex` verb edits `~/.codex/hooks.json` (only removing Impeccable's own entries) using `node -e`.
- Falls back to a binary shipped next to it: yes, `bin/<os>-<arch>/impeccable`, but this folder ships none; it would be used if the version matches.
- The engine binary itself is not in this repository and could not be reviewed: it is a native program (a static 30 MB executable) built and released by upstream. It is verified only by the checksum above. On 2026-12-19 the `linux-x64` asset at the release URL was downloaded (not run) and its SHA-256 matched the manifest.

### The browser scripts (`scripts/live-browser*.js`, `scripts/modern-screenshot.umd.js`)

Injected by the engine into the user's own dev page for the `live` and `generate` commands (an overlay to pick an element, request variants and accept one).

- `live-browser.js` (readable, unminified, 13,963 lines), `live-browser-dom.js`, `live-browser-ignores.js`, `live-browser-session.js` (readable helpers). Every network call goes to `http://localhost:<PORT>/...` with a per-session token that the local engine prepends: `/events` (server-sent events and POST), `/source`, `/status`, `/annotation`, `/manual-edit-stash`, `/agent-target-*`, `/design-system*`, and it loads `/detect.js` and `/modern-screenshot.js` from that same local server. The only other fetches are of the page's own stylesheets and font files (to inline fonts into a screenshot). No other host appears in the code. No `eval`, `new Function`, or running of fetched text beyond adding those two local `<script>` tags. Storage use: `localStorage` and `sessionStorage` of the page being worked on, for session bookkeeping (keys prefixed by Impeccable). No cookies, no `sendBeacon`, no WebSocket. They do nothing without the engine's local server, which is what the launcher downloads.
- `modern-screenshot.umd.js` (29 KB, minified): the `modern-screenshot` library (DOM to image), minified as published. It contains no URL besides the SVG namespace; its `fetch` calls load resources of the page being captured. Upstream's file has no license header; that library is published under the MIT license (https://github.com/qq15725/modern-screenshot).
- These are third-party bundles that could not be reviewed line by line; the above is what reading and searching them showed.

### Other files

- `scripts/command-metadata.json`: command names, descriptions and argument hints, read by the engine. `scripts/data/font-index.json` (1.1 MB) and `font-index-failures.json`: a font-metrics index (family, weight, category, glyph features) the engine uses for font suggestions; data only. `scripts/VERSION`: `0.1.51`. `scripts/engine-checksums.txt`: see above.
- `agents/*.toml`, `agents/openai.yaml`: sub-agent definitions (documenter, asset producer, finish reviewer, manual-edit applier, motion reviewer) and a display-name file for Codex-style harnesses. Instruction text only.
- `reference/`: 49 Markdown playbooks (one per command, plus new-work, craft-floor, critique rubric, the `degraded/` fallbacks, iOS and Android references). They name the launcher (`scripts/impeccable <verb>`) and, in `document.md`, link the DESIGN.md format spec at raw.githubusercontent.com (google-labs-code/design.md) and refer to `https://impeccable.style/docs/`; they reference no file outside the folder.

## Sizes

70 files, about 2.3 MiB unpacked; the largest are `scripts/data/font-index.json` (1.1 MB) and `scripts/live-browser.js` (570 KB).

## SHA-256 of the scripts as imported (identical to upstream at the commit)

```
c6dcbeed7f13152205ca022c8f24d08683770835083f0a7325261c1c2d5f215c  scripts/command-metadata.json
1275dec64eee07ff9c39ce8ff3c0a6b8bb44a56d9ce02a6687eede6c758da742  scripts/engine-checksums.txt
daa210c706c4768caf643e2ddcdc72bfca665f1303cb2996a3bc1144a89fedf5  scripts/impeccable
94e4f6d98ee731ecd76ba51975d916ddfd95927f2be08fcad8d60a8dfe74eb6f  scripts/impeccable.cmd
4b379aff87ce0f485008a2b6a0dc711d00a869f5cf0ec2459279d6364fbf0c9e  scripts/live-browser-dom.js
ba8905ab865fde5162e34fc17eb80eba26cc990b319b14a6eed6ca89fd491897  scripts/live-browser-ignores.js
e042339a54d4521fc47555b602013ed5b51410ec9d7d8878d99a526f5f237f68  scripts/live-browser-session.js
0f85488fa680d40dc6274fa64efeadac9281928526fa7136127efee644e46081  scripts/live-browser.js
bb36665889124a0b6e15f16045265737449c3bdcf2712cdb08af3cfa01563e2b  scripts/modern-screenshot.umd.js
2ca68d9843db5641ad1cf7ef92e132f7b78282cb40a8b623d78eb57b1a91f040  scripts/VERSION
835f19a0a3812f3652dd6979a2ce5597f654fd01f26e1b420b92d5f42b997ce4  scripts/data/font-index-failures.json
47edbdfaf27073c47033d1ac7dfee881be49e2dcbda7671d1157300481dde6da  scripts/data/font-index.json
```

Engine binaries the launcher accepts (SHA-256, from `scripts/engine-checksums.txt`, engine 0.1.51): linux-x64 `0354725e3ddf16801514decb27d0a21d41c2451b524608065f07689cfa57c3d8`, linux-arm64 `7e46fd579493d0c9c99af8b86c8efde4dacd423d88597fa4db18847a5bf39177`, darwin-arm64 `4259718ccdbf4152b70dc0fada0e7242479046fc579e5fb3f8f7841db373e1f4`, darwin-x64 `a40aac34a2b8bdfc213b93278bd2301a891729c3514c6f35ab03d855ec505ef2`, windows-x64 `3a1faf4a05ad96092cc7cbe3c3799cf044802f0d2fd743fc2de14f85c8fe6b1a`.
