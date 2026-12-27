# Roadmap

Last updated 2026-12-27, at v0.9.0.

Marklet is one maintainer plus a growing set of contributors, working in evenings. That shapes the roadmap more than any feature wish: the list is short, ordered by trust rather than novelty, and things leave it when nobody needs them.

## Principles

1. **Nothing lost, nothing silent.** A clip that disappears, a note overwritten by a sync, or a page that fails to restore a highlight is worse than a missing feature. Reliability work outranks new capability. Known anchoring limit on SPAs: if a re-render deletes the highlighted sentence while leaving a duplicate, or keeps identical 32-character prefixes and suffixes around multiple copies, best-effort quote matching can still land on the wrong copy. Repro fixture: `test/fixtures/spa-rerender.html`.
2. **Local-first is not negotiable.** No account, no Marklet-hosted service, no telemetry. Sync stays an optional pointer to storage the user already owns.
3. **Every permission must be explainable in one sentence.** If a feature needs a new permission, it needs a line in the store listing and in `docs/privacy.md` before it ships.
4. **Small surface, honest limits.** If it does not work on PDFs, say so in the README rather than implying it does.

## Now — 0.9

Shipped: capture-first clips, persistent highlights, CJK-aware search, collections, whole-page and image clips, citation export (GB/T 7714-2015 and APA 7), WebDAV sync with encrypted credentials, a cross-context lock, sync history, daily snapshots with preview/restore/undo, and reviewable card and collection conflicts.

## Next — 1.0, the public release

1.0 is not a feature release. It is "a stranger can install this and trust it":

- [ ] **Public repository and first GitHub Release** with an installable zip.
- [ ] **Store listing assets**: 5 screenshots at 1280×800 (Chinese and English sets), a 440×280 Edge promo tile, and listing copy structured as *what it is / three situations / why local-first / how sync works*.
- [ ] **Public privacy policy at a stable URL** (the store requires a reachable page, not a Markdown file in a repo).
- [ ] **Permission justification** for `storage`, `contextMenus`, `alarms`, the `<all_urls>` content script and the optional host permission — written for a reviewer, with a short screen recording of the sync grant flow.
- [ ] **Quality gate**: clipping succeeds on 10 representative sites (WeChat articles, Zhihu, Xiaohongshu, Bilibili columns, Medium, Wikipedia, GitHub READMEs, BBC Chinese, sspai, Douban) at ≥95%; 10k cards search under 100 ms; first paint of the library under 1 s.
- [ ] **Edge Add-ons submission first** (free registration), then Chrome Web Store once the first round of feedback is fixed.

Store review is where most first submissions die, and the two usual causes are permission scope and a missing privacy URL. Both are on this list on purpose.

## After 1.0

Ordered by expected value per hour, not by excitement:

1. **Incremental search index.** Today the index is rebuilt wholesale; fine at 10k cards, wasteful beyond. Needed before any "big library" claim.
2. **Optional bring-your-own-key AI.** Off by default, per-origin opt-in, key stored locally, no Marklet proxy. Only ships if it can be explained in one permission sentence.
3. **Firefox build.** The content script and storage layer are portable; the service-worker and `optional_host_permissions` differences are the real work.
4. **PDF annotation.** Most requested missing capability, and the largest single piece of work on the list — a viewer, a separate anchor model, and no CSS Custom Highlight API to lean on.
5. **Review loop improvements.** Spaced repetition over clips you already keep, replacing the deterministic daily recall with something you can tune.
6. **More sync targets** (S3-compatible object storage) if WebDAV proves to be the adoption blocker it might be.

## Not planned

- Accounts, a Marklet-hosted sync service, or any server-side component.
- Telemetry, crash reporting, or usage analytics of any kind.
- Mobile apps or a mobile companion.
- Collaborative annotation, shared collections, public reading profiles.
- Monetisation. The licence is MIT and the extension is free; if that changes it will be a new, loudly announced major version, not a quiet paywall.

## How to influence this list

- **Open an issue** describing the task you cannot complete today. Concrete reports move items; feature parity with other products does not.
- **👍 the issues you care about.** Reactions are the only signal used to reorder this list.
- **Ship it yourself.** A focused pull request beats a long comment thread. See [CONTRIBUTING.md](../CONTRIBUTING.md).
