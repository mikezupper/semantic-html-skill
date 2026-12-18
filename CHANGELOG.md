# Changelog

This project is re-checked against the live web platform and updated when the platform moves. Each entry below records one update:

- **Highlights** — the short version, mirrored in the README's "What's new" section.
- **Platform findings** — what changed in browsers, specs, and reference sites since the previous entry, with the source for each.
- **Changes** — what was edited in this repository in response, grouped as Removed / Added / Changed / Fixed.
- **Verification** — how the result was checked.

Newest entry first. Dates are `YYYY-MM-DD`. The steps for producing a new entry are at the [bottom of this file](#how-to-run-an-update).

---

## 2026-12-18 — Platform review: `<fencedframe>` retired, `<install>` added, script-free modals

### Highlights

- **`<fencedframe>` is retired.** It moved from "frontier element" to "deprecated, do not generate".
- **`<install>` joins the frontier elements**, and the generic `<permission>` watch-list note is replaced by the purpose-specific permission elements.
- **Modal dialogs no longer need script.** The skill's guidance was wrong on this; it now teaches `commandfor` / `command` and `closedby`, and the demo and help-center example open a real modal.
- **`popover="hint"` is Baseline** and demonstrated live.
- **Element coverage recounted** on a stated basis: 117 living elements, 106 live in the demo.
- **README repaired** after the `skills.md` → `SKILL.md` rename.

### Platform findings

Checked on 2026-12-18. Current browser versions at the time: Chrome 159, Firefox 162, Safari 27.3.

| Finding | Since | Source |
|---|---|---|
| `<fencedframe>` is marked deprecated; Chrome 156 began removing the element and `window.fence`; no browser supports it | 2026-10-20 (Chrome 156) | [MDN `<fencedframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe), [blink-dev: Remove FencedFrame element](https://groups.google.com/a/chromium.org/g/blink-dev/c/c9w5uH3eSuo) |
| Protected Audience (`navigator.runAdAuction()`), which supplied fenced-frame content, is being deprecated and removed | Deprecated in Chrome 144 | [blink-dev: Deprecate and Remove Protected Audience](https://groups.google.com/a/chromium.org/g/blink-dev/c/k_nubsMb97g) |
| `<install>` is a new experimental element on MDN's element index | 2026-11-17 (Chrome 158) | [MDN `<install>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/install) |
| MDN groups `<geolocation>` and `<install>` as "permission elements" with a shared guide | — | [MDN Permission elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Permission_elements) |
| `<usermedia>` appears in browser-compat data (Chromium only); no MDN element page yet | 2026-07-28 (Chrome 151) | [browser-compat-data](https://github.com/mdn/browser-compat-data) |
| `<permission>` has no browser-compat entry | — | [browser-compat-data](https://github.com/mdn/browser-compat-data) |
| `<selectedcontent>` ships in Safari; still not Baseline (no Firefox) | 2026-09-14 (Safari 27) | [web-features: customizable-select](https://github.com/web-platform-dx/web-features) |
| `<dialog closedby>` is Baseline newly available | 2026-12-14 (Safari 27.3) | [web-features: dialog-closedby](https://github.com/web-platform-dx/web-features) |
| `popover="hint"` is Baseline newly available | 2026-12-14 (Safari 27.3) | [web-features: popover-hint](https://github.com/web-platform-dx/web-features) |
| `headingoffset` / `headingreset` ship in Firefox 162 and Safari 27.3; Chrome keeps them behind a flag | 2026-12-08 / 2026-12-14 | [MDN `headingoffset`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/headingoffset) |
| html-tags.com serves the demo at `/field-guide` and the examples without `.html` | — | Live site |
| `actions/checkout` latest is v7.0.1 | 2026-07-20 | [actions/checkout releases](https://github.com/actions/checkout/releases) |

Two findings predate the previous entry but had been missed:

| Finding | Since | Source |
|---|---|---|
| Invoker commands (`command` / `commandfor`) are Baseline newly available | 2025-12-12 (Safari 26.2) | [MDN Invoker Commands API](https://developer.mozilla.org/en-US/docs/Web/API/Invoker_Commands_API) |
| Google no longer shows FAQ rich results; `FAQPage` markup remains valid | 2026-05-07 | [Google Search Central documentation updates](https://developers.google.com/search/updates) |

Unchanged: `<geolocation>` is still Chromium-only and experimental, and the skill's code for it still matches the current API. All 24 external reference URLs still resolve.

### Changes

**Removed**

- `SKILL.md`: the `<fencedframe>` frontier section and its `runAdAuction` example.
- `demo.html`: Listing 3 (`<fencedframe>`).
- `SKILL.md`: the `<permission>` "watch list" paragraph, replaced by the watch list described below.

**Added**

- `CHANGELOG.md` (this file), and a "What's new" section in the README that mirrors the latest highlights.
- `SKILL.md`: an `<install>` frontier section (attributes, when to use, fallback content, optional `installresult` listener).
- `SKILL.md`: a support table for the frontier elements with a "last checked" date, and the three authoring rules shared by permission elements.
- `SKILL.md`: a "Retired" note for `<fencedframe>`, and `<fencedframe>`, `<noembed>`, `<noframes>` in the deprecated-elements directive.
- `SKILL.md`: a watch list covering `<usermedia>`, `headingoffset` / `headingreset`, `interestfor`, and `<permission>`.
- `SKILL.md`: `popover="hint"` and `popover="manual"` in the popover guidance.
- `SKILL.md`: MDN's Permission elements guide and Invoker Commands API in the reference set.
- `demo.html`: a modal dialog opened with `commandfor` / `command="show-modal"` and dismissed with `closedby="any"`; a `popover="hint"` example; Listing 3 is now `<install>`; a visible "Updated" date with matching `dateModified` in the JSON-LD.
- `examples/help-center.html`: a modal "What to include in a support request" dialog using the same attributes.

**Changed**

- `SKILL.md`: `<dialog>` guidance. It said to use `<dialog>` "only when scriptable behavior exists"; it now describes the script-free non-modal and modal forms.
- `SKILL.md`: the frontier section no longer calls the elements "Chromium-first" or says they all require JavaScript. `<selectedcontent>` is described as safe progressive enhancement now that Safari supports it.
- `SKILL.md`: structured-data guidance now says to mark up what the page contains rather than chase rich results, citing the FAQ change.
- Element count: 113 → **117**, on a stated basis (MDN's element index minus elements MDN marks deprecated, `<h1>`–`<h6>` counted as six, plus `<svg>` and `<math>`). Updated in the README badge and text, the demo's coverage meter (was "104 of 112", now "106 of 117"), and `examples/product-order.html`.
- `demo.html`: the "Modern era" table row lists `install` in place of `fencedframe`; the "deliberately absent" aside now accounts for `<style>` and names `<fencedframe>` among the deprecated elements.
- Canonical URLs now match the live site: `demo.html` → `https://html-tags.com/field-guide` (canonical, `hreflang` alternates, `og:url`); the eight example pages drop the `.html` suffix.
- `README.md`: frontier-elements paragraph, help-center row in the examples table, and the "full coverage" breakdown (106 live, 3 listings, 8 justified omissions).
- `.github/workflows/validate.yml`: `actions/checkout@v5` → `@v7`. The v7 breaking change concerns `pull_request_target`, which this workflow does not use.

**Fixed**

- `README.md`: six references to `skills.md` now point at `SKILL.md`, including the two `cp` install commands, which had been failing since the rename.
- `demo.html`: the "Filed under" link used `href="#"`, which the skill forbids. It now links to `https://html-tags.com/tags/`.
- `demo.html`: the claim that modal dialogs need JavaScript.

### Verification

- All ten HTML pages validate with **0 errors and 0 warnings** against the Nu HTML Checker image published 2026-12-17 (`ghcr.io/validator/validator:latest`), run locally.
- The same checker accepts `commandfor`, `command`, `closedby`, `popover="hint"` and `<selectedcontent>`, and rejects `<geolocation>`, `<install>`, `<usermedia>` and `<fencedframe>` as unknown elements — which is why the frontier elements stay as code listings.
- Element coverage recounted by script against MDN's element index: 117 living, 106 live in `demo.html`, 11 listed or justified, 0 unaccounted.

### Left as is

- Fictional dates in the examples that are now in the past (the October 8 conference, the July 26 maintenance notice). They are sample content, and moving them forward only postpones the same staleness.
- `FAQPage` JSON-LD in `examples/help-center.html`. It is still valid markup and still describes the page.
- The live site's field guide still carries the `href="#"` tag link. That page lives in the [html-tags-com](https://github.com/mikezupper/html-tags-com) repository.

---

## 2026-10-13 — Skill file renamed

### Changes

**Changed**

- `skills.md` renamed to `SKILL.md`, the filename agent-skill loaders expect.

The README was not updated in this change; that was corrected on 2026-12-18.

---

## 2026-07-23 — Initial release

### Changes

**Added**

- The skill file: six prime directives, the element vocabulary with when-to-use tables, page-architecture rules, SEO / ARIA / internationalization / performance guidance, frontier-element reference (`<geolocation>`, `<selectedcontent>`, `<fencedframe>`), and a self-review checklist.
- `demo.html`: a CSS-free field guide exercising the vocabulary on one page.
- `examples/`: eight CSS-free showcase pages, each built around one element cluster, plus an index.
- `.github/workflows/validate.yml`: Nu HTML Checker in CI; any message fails the build.
- Later the same day: the help-center example's search form moved into the article, with a note that it is a demonstration.

---

## How to run an update

1. **Sync first.** `git fetch` and compare with `origin/main`.
2. **Element index.** Compare [MDN's element index](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) with the previous count. Look for new elements and for elements newly marked deprecated.
3. **Support status.** For every frontier and watch-list item, read its entry in [browser-compat-data](https://github.com/mdn/browser-compat-data) (`html/elements/*.json`, `html/global_attributes.json`) and its Baseline status in [web-features](https://github.com/web-platform-dx/web-features) (`features/*.yml.dist`). Anything that reached Baseline graduates out of the frontier section; anything deprecated is retired.
4. **Reference links.** Confirm every URL in `SKILL.md` and `README.md` still resolves, and that the canonical URLs in the HTML pages are not redirecting.
5. **Search features.** Check [Google's documentation updates](https://developers.google.com/search/updates) for structured-data types that were added or retired.
6. **Tooling.** Check the latest `actions/checkout` major version.
7. **Validate.** Run every page through the latest Nu checker. Zero messages is the bar.
8. **Recount coverage** on the basis stated in the README, and update the badge, the README text, and the demo's meter together.
9. **Record it.** Add an entry at the top of this file, then refresh the README's "What's new" section from its Highlights.
