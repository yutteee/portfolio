# design-sync notes — purple-proxima (yutteee Portfolio UI)

This repo is a portfolio app (Astro + React), not a packaged component library, so
the sync uses a few adaptations beyond the converter defaults.

> **2026-12-19 — 公開先が変わった。** 単独の claude.ai/design は 2026-12-14 に終了し、
> `config.json` の `projectId` が指す旧プロジェクトには同期できない。現在の公開先は Claude の
> アーティファクト <https://claude.ai/artifact/5aGu53KuNir3jPTUV9kQxz>（本人のみ閲覧可）。
> `/design-sync` は Claude Code 2.1.329 以降をローカルで使い、リンクを聞かれたら上の URL を渡す。
> 2026-12-19 の更新は `/design-sync` ではなく、このリポジトリの `main` から新形式
> （`tokens.json` / `components/bundle.js` / `components/<Name>/preview.html`）で直接生成した。
>
> 以下の手順のうち `localize.mjs`・Footer 画像の手動コピー・`@kind` コメントは旧形式の出力が
> 前提。新形式では不要だったが、新しい `/design-sync` の出力では未確認。初回の実行時に確認し、
> 不要なら削除する。

## How this repo is wired for design-sync

- **Runtime entry**: `.design-sync/entry.tsx` — a barrel re-exporting the 11 storied
  React components. Passed via `--entry`; esbuild bundles it into `window.PurpleProxima`.
- **Types entry**: `.design-sync/ds-types.d.ts` — a declaration barrel re-exporting the
  components + their `*Props`. `package.json` `"types"` points at it. **Required**: the
  storybook-shape converter discovers the exported component surface and extracts props
  from this file (it has no built `dist/.d.ts` to read otherwise). Keep both barrels in
  sync with the storied components.
- **CSS**: `cfg.cssEntry = src/styles/global.css` (design tokens, appended into
  `_ds_bundle.css`). `cfg.tokensPkg/tokensGlob = destyle.css` ships the CSS reset first
  in the `styles.css` closure — **without it, native `<button>`/`<a>` styles leak**
  (IconButton showed a UA border + black icon until destyle was shipped).
- **Font**: BIZ UDPGothic is a Google Fonts webfont loaded at runtime. It is NOT in
  Storybook by default, so `.storybook/preview-head.html` was added to load it — this
  makes the reference render with the real font AND gets the `<link>` scraped into
  `styles.css` (`[FONT_REMOTE]`).

## Repo fixes made during the sync (review / keep)

- **`.storybook/main.ts`**: removed `@storybook/addon-viewport` — it was pinned at
  `^9.0.8` while the rest of Storybook is `10.4.1`, and it no longer exists in SB 9+.
  It crashed the preview runtime on EVERY story (your `pnpm storybook` was broken too).
  Viewport is built into SB10 core, so the `Header > SpMenu` `globals.viewport` story
  still works. Consider removing the `@storybook/addon-viewport` devDependency too.
- **`.storybook/preview-head.html`**: added (brand font, see above).
- **`package.json`**: added `"types": ".design-sync/ds-types.d.ts"` (see above).
- Local `node_modules` was reinstalled for darwin (it had been installed for
  linux-arm64 in a devcontainer; native bindings like oxc-parser were missing).

## Overrides / skips

- `Header`: `cardMode: single`, `viewport: 1200x100` (full-width fixed nav). Skipped the
  3 interaction-test stories (SpMenu / ThemeToggle / DarkMode) — they run play-functions
  that diverge from a static render.
- `AnimationIcon`: `cardMode: single`. Skipped `ToggleInteraction` (play-function test).

## Re-sync risks (watch these)

- **Footer social icons are NOT produced by the build.** `Footer` renders
  `<img src="/github.png">` etc. — absolute paths to `public/`. They are copied into the
  bundle root manually so the preview/designs resolve them. Every build (incl. the driver)
  WIPES `ds-bundle/`, so **after each build, before upload, re-run**:
  `cp public/github.png public/github_dark.png public/qiita.png public/zenn.svg public/wantedly.png public/wantedly_dark.png ds-bundle/`
  and ensure they're in the upload plan's writes/deletes. If skipped, the Footer card and
  any design using `<Footer/>` show broken images.
- **ガイドラインの日本語化は後処理（`emit.mjs` がフォーク禁止のため）。** 変換ツールは
  README 本文と各 `.prompt.md` の定型文（"X from purple-proxima. Use via …" / `## Props`）を
  毎ビルド英語で生成する。owner の方針で全ガイドラインを日本語に統一しているため、**毎ビルド後・
  upload 前に必ず**: `node .design-sync/localize.mjs --out ./ds-bundle` を実行し、書き換わる
  `README.md` と全 `components/**/<Name>.prompt.md` を upload に含める（冪等）。スキップすると
  英語の定型文が再び出る。`localize.mjs` は構造（`# <Global> (` 見出し・1行目定型・`## Props`）に
  アンカーしているので、変換ツール側の文言が大きく変わったら要追従。`_ds_sync.json` は英語ビルドの
  ハッシュで安定するため（build=英語→localize=日本語→upload の順が前提）、アンカーは触らない。
- **Header / AnimationIcon-Stopped graded by manual capture.** The compare harness can't
  auto-capture `position:fixed;height:0` (Header) or the `html.stop` class-toggled button
  (AnimationIcon Stopped) — `waitForSelector` visibility fails → `sb-error`. Both were
  verified by manually screenshotting each side at full viewport (identical). If their
  source changes, re-verify manually; the auto-compare will still report `sb-error`.
- **Brand font is CDN-fetched** (Google Fonts). Designs render BIZ UDPGothic only with
  network egress; offline, they fall back. `[RENDER_THIN]`/`[RENDER_BLANK]` warnings on
  IconButton / AnimationIcon / Header are heuristic false-positives (small icon-only or
  fixed-position renders) — confirmed rendering correctly.
- **Header/Footer/AnimationIcon are app-specific** (own nav routes, hardcoded social
  links, animation toggle) — useful as references but not generic building blocks.
- **`@kind` comments in `src/styles/global.css` are load-bearing for claude.ai/design's
  token classification** (`check_design_system`). The converter passes CSS comments through
  to `_ds_bundle.css` verbatim (it doesn't process `@kind` — the app-side checker reads
  them), so **never strip these trailing comments**; without them the design panel re-flags
  the tokens as unclassified.
  - Current kinds: ALL 15 classified tokens carry `/* @kind other */` — the 9 `--step-*`,
    `--text-max-width`, and the 5 `--z-index-*`.
  - **Why not `@kind font`:** with `@kind font` (and with NO annotation), the panel parsed
    each `clamp()` token's middle term (`min + Nvw`, e.g. `+ 0.1508vw`) as a font-family and
    raised a recurring false **"Missing brand fonts"** warning listing those fragments. There
    is no real missing font (BIZ UDPGothic loads via `styles.css`'s remote `@import`).
  - **History 2026-06-27:** briefly tried `@kind font-size` (steps) / `@kind size`
    (`--text-max-width`), then the owner chose to settle on `/* @kind other */` for all 10
    fluid-type tokens. `other` is the proven-valid kind — the `--z-index-*` tokens always
    used it and never trip the warning — so it reliably clears the false font warning.
    Trade-off: these show under "other" in the panel, not a typography group. Stick with
    `other` unless a future run confirms a real size-kind in the panel.
  - **The checker also reads NEARBY comment TEXT, not just `@kind` (confirmed 2026-06-27):**
    after switching all 10 tokens to `@kind other`, the 9 `--step-*` cleared but
    `--text-max-width` STILL flagged — its preceding descriptive comment contained the literal
    string **`font-size`** (and a `step-0` reference). The `--step-*` block's preceding comment
    says `font` (e.g. "Min font: 16px") and was harmless, but the hyphenated `font-size` was
    picked up as a font signal. Removing `font-size`/`step` wording from that comment cleared
    it (owner-verified in the panel). **Keep `font`/`font-size`/`font-family` out of comments
    sitting directly above a `clamp()` token** — the trailing `@kind other` alone isn't enough
    if the preceding prose names a font property.
- **`Button` is the generic action/link component.** `Button` (ui) renders `<a>` when given
  `href`, else `<button>` (discriminated union), with `startIcon`/`endIcon` (react-icons).
  The old `LinkButton` wrapper was REMOVED (it only forwarded `aria-label` + a fixed right
  arrow — no value over `Button` directly); "一覧/詳細" list links now compose `Button`
  inline (`<Button href aria-label endIcon={FiArrowRight}>`) in the app `.astro` files.
  The synced project still carried `components/ui/LinkButton/**` + `_preview/LinkButton.js`
  from the prior sync — the next driver run reports it as `removed`; let the upload delete
  those paths (don't hand-keep them).
- A `reference_drift` canary fires on every driver run after a full `sb-reference` rebuild
  (the remote anchor predates it) and clears only on upload — confirm the spot-check sheets
  match and proceed; it is not a real grade gap.
- **Re-sync 2026-06-28:** Scrap was already storied/uploaded; this run added the missing
  `.design-sync/docs/Scrap.md` (cleared `[DOCS_UNMAPPED] Scrap`) and added Scrap to the
  `conventions.md` ui/ group list. `Header` showed as `changed` because its story file moved
  (commit 60b1782 added a スクラップ tab assertion to the **skipped** SpMenu focus-trap play
  function) — the visual `Default` render is unaffected. Header's desktop nav now legitimately
  includes a スクラップ link; manual full-viewport capture confirmed preview == storybook
  (auto-compare still `sb-error`s on the fixed/0-height header, as documented above). Token
  `@kind` edits + Scrap CSS changed `styleSha` (styling re-shipped, grades carried).
