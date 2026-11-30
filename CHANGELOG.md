# Changelog

All notable changes to Nodepact are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-01

The anchor identity is made honest. v0.1 shipped a fingerprint grammar with unescaped separators
and a five-level selector suffix, so an anchor could name the wrong node — or none at all — while
`check` still reported a verdict. Every fix below was reproduced against the v0.1.0 build before it
was changed; nothing on the verdict path gained a model and no assertion kind changed.

### Fixed

**m4 — fingerprint grammar**

- A `|`, `>`, `[` or `]` inside a node id or a stable attribute value (`placeholder="搜索 | 过滤"`,
  `title="a > b"`) used to be re-read as the fingerprint's own structure: the self segment was
  truncated, the ancestor chain absorbed the rest of the value and the text hash was compared
  against that chain. Such an anchor could never be re-located once its selector drifted, so
  `check` reported `anchor_not_found` for a node that was still on the page. The payload is now
  scrubbed where it is written, in `segment()`.

**m5 — node-specific selectors**

- `cssPath` stopped five ancestors up, so a node with no stable id in that window stored a suffix
  (`div > article > div > form > button`) that every structurally identical subtree matches. With
  two same-shaped panels, anchoring the second one and re-reading the selector returned the first
  one's node, and the verdict was computed on it. The path now runs to the document root (or the
  nearest stable id) with the existing `:nth-of-type` step, which makes it name exactly one node.
  Id-bearing nodes keep the short `#id` selector, so the recorded demo anchor is unchanged.

**m6 — check artifacts**

- `Store.writeBaseline` / `Store.writeDiff` wrote the PNG without creating `.nodepact/baseline/`
  or `.nodepact/diffs/`. With `steer.yaml` present and `diffs/` gone, `writeDiff` threw `ENOENT` —
  at the last step of `check`, after the measurement had already succeeded, so the verdict was
  lost. Both writers now recreate their directory.

**m7 — label**

- `nodepact label --text "..."` without a node printed the anchor table, exited 0 and stored
  nothing. It now fails with exit 2 and names the form `nodepact label <node> --text "..."`.

**m8 — release contract**

- `test/release.test.js` asserted the changelog contains `## [0.1.0]`, which stays true forever and
  never looked at the release being cut. The check now derives the version from `VERSION`, so a
  tag without a changelog entry fails the suite.

### Notes

- No schema, DSL or CLI-output change: `gap` / `style` / `changed`, `DONE` / `NOT_DONE` /
  `UNSTABLE` and the exit codes are exactly what v0.1.0 documents.
- A node whose own id or stable attribute values contain `|`, `>`, `[` or `]` gets a new
  fingerprint once (the characters are carried as `_`), so re-run `nodepact annotate` for those
  anchors. A `steer.yaml` without such values keeps working untouched.

## [0.1.0] - 2026-10-26

The first release: the element-anchored steering pair, end to end. A human points at a node and
writes one annotation; `check` returns the node's before/after render diff and a verdict, and the
verdict path contains no model.

### Added

**m1 — anchor and check**

- `nodepact init` attaches to the Chrome the developer already has open, over CDP
  (`--remote-debugging-port`), and creates `nodepact.yaml` plus `.nodepact/`.
- `nodepact annotate` injects a plain-JS overlay, records the clicked node, and stores an anchor:
  a CSS selector, a structural fingerprint (tag + stable attributes + nearest ancestor chain +
  text hash), the node's box, and a baseline crop captured through `Page.captureScreenshot`.
- `nodepact check` re-locates the anchor, captures the node again, diffs the two crops with
  pixelmatch, evaluates the assertion, and returns `PASS`/`FAIL` with the measured value, the
  changed pixel count and the diff PNG.
- The crop is widened by `oracle.capture_margin` (16px by default) around the node: a crop tight to
  the node travels with it, so a fix that only *moves* the node would show a zero pixel diff.
- `nodepact label` lists the stored anchors, or replaces the annotation on one of them.

**m2 — assertion and draft**

- The assertion DSL: `gap(<selectorA>, <selectorB>) >= 12px`, `style(<property>) == <value>` and
  `changed()`, validated with zod and evaluated deterministically in `src/oracle/assert.ts`.
- `steer.yaml` stores the assertion as a structured block (`kind`/`a`/`b`/`op`/`px`) instead of one
  line of DSL text, because YAML ends a plain scalar at `" #"` and
  `assertion: gap(#email, #submit) >= 12px` would silently parse as `gap(#email,`.
- `annotate` drafts an assertion from the Chinese annotation with a domestic model over an
  OpenAI-compatible endpoint (DeepSeek / Qwen / GLM / Kimi, configured in `nodepact.yaml`). The
  draft is a suggestion the human confirms or rewrites; with no key or no network the assertion is
  typed by hand and `check` behaves identically.
- `nodepact.yaml` holds the CDP target, the oracle thresholds and the provider table; `init`
  persists the chosen URL prefix and port without rewriting hand-written comments.

**m3 — MCP and verdict**

- `nodepact mcp` serves the stdio MCP server with `nodepact.check` and `nodepact.list`, so a coding
  agent can call `check` itself and read the verdict JSON with the artifact paths.
- The verdict is `DONE` when the assertion holds *and* the render diff clears `oracle.epsilon`,
  `NOT_DONE` otherwise, and `UNSTABLE` when two back-to-back captures of the unchanged node differ
  by more than `oracle.stability_floor` — an honest "cannot tell" instead of a false `DONE`.
- `docs/demo.cast` records the ten-minute path: `init`, `annotate`, `check` returning `NOT_DONE` at
  a 4px gap, the one-line CSS fix, `check` returning `DONE`.

### Notes

- v0.1 attaches to Chromium only, only judges (it never edits the DOM or the code), and has no CI
  or headless mode: it screenshots the developer's own browser.
- The recorded run in `docs/demo-results.json` (anchor fp `99ceb4`, baseline 68x46, gap 4px -> 14px,
  165 changed pixels of 7900, ratio 0.0209, epsilon 0.01) is the source for the numbers quoted in
  the README.
