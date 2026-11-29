# DESIGN.md and Stitch: design adapter research

Reviewed 2026-11-29; #226, D1–D5. A portable exchange format and a hosted authoring workflow are different concerns. Neither replaces the project's product intent, design decisions, tokens or actual rendered evidence.

## Source evidence

- [DESIGN.md specification and CLI](https://github.com/google-labs-code/design.md/tree/db977b3c1d1f309269f43d5d17ae828d54bd6ae3), Apache-2.0 LICENSE: README demonstrates machine-readable YAML with explanatory Markdown, token/reference/contrast validation, diff and export. Use as a candidate exchange adapter, not a new required canonical artifact. CLI invocation, conversion coverage and schema stability remain untested.
- [Stitch Skills](https://github.com/google-labs-code/stitch-skills/tree/93bfff7ba3f654acc5c1ef227e62477b6926b260), Apache-2.0 LICENSE: README lists plugins and individual skills, including dependencies between skills; compatibility with hosts does not imply independence from Stitch MCP.
- [Extract design MD](https://github.com/google-labs-code/stitch-skills/blob/93bfff7ba3f654acc5c1ef227e62477b6926b260/plugins/stitch-design/skills/extract-design-md/SKILL.md) uses source/stylesheet/theme inspection and may run without a build. Source inspection alone does not establish rendered appearance.
- [Remotion walkthrough](https://github.com/google-labs-code/stitch-skills/blob/93bfff7ba3f654acc5c1ef227e62477b6926b260/plugins/stitch-build/skills/remotion/SKILL.md) requires Stitch MCP plus Remotion MCP or CLI and retrieves screen metadata/assets. Separate renderer operation from promotional-video judgment.

No upstream source is vendored; these are links and independently written comparisons. Before distributing adapted scripts or substantial source text, review notices and license terms.

## Skill-by-skill boundary

| Stitch skill (README inventory) | Current owner | Disposition |
| --- | --- | --- |
| extract-design-md | token-audit | Source-first extraction as evidence; preserve role/alias/theme and distinguish observation from inferred semantics |
| design-md / enhance-prompt | design-intent | Reference for expressing observed traits; existing brief, purpose and reference policy remain authoritative |
| manage-design-system | design-system-enforcement | Hosted synchronization only in projects that explicitly use Stitch; reject second mutable source of truth |
| react-components / react-native / shadcn-ui | ui-primitive-architecture and platform adapters | Implementation references only; component ownership and contract remain project-specific |
| taste-design | design-discipline | Compare concrete outcomes against #195; reject universal palette/typography/anti-template blacklist |
| stitch-loop | visual-review | Study bounded iterations and screen continuity; no additional universal review loop |
| extract-static-html / code-to-design / upload-to-stitch / generate-design | renderer/service adapter | Separate authorized external transfer from extraction; static snapshot is not interactive parity |
| remotion | promotional-video | Source-backed walkthrough asset preparation and frame/playback verification; not an independent visual-design authority |
| react-vite-dashboard | framework adapter | Narrow to compatible project and dependency audit; no global recommendation |

The inventory is a first-pass comparison, not a full audit of each plugin script. No external skill is promoted to default. A standalone adapter must pass dependency, permission, licensing and overlap review, and a task trial. Chrome DevTools a11y diagnosis is an execution adapter for accessibility-audit, not a competing design principle (cross-reference rebuildup/aude-skills#224).

## Exchange contract

Choose the owner before exporting. If CSS/theme tokens are canonical, derive DESIGN.md from them. If a project explicitly adopts DESIGN.md as source, derive other representations and review unsupported transformations. Do not hand-edit both. DESIGN-BRIEF.md records purpose, expressive choices and reference decisions; it need not repeat exact token values. A mismatch must be resolved at the owner.

At a pinned CLI version, evaluate lint, diff and export on a deliberately small representative project. Confirm the actual CLI version and documented arguments before invoking. Validate known supported and unsupported semantics; never silently flatten aliases or drop mode/state distinctions. Keep source, export, normalized comparison and evidence identity together. The upstream CLI's structural findings do not demonstrate visual equivalence.

### Trial matrix (not executed)

| Case | Required outcome | Reject |
| --- | --- | --- |
| Same #2563eb used for link and action, themes diverge | Preserve distinct semantic roles; report loss if unsupported | One primitive flattened into a single semantic role |
| Font size 1rem versus 16px at changed root size | Preserve units or explicitly classify conversion loss | Treat equal at default viewport as universally equivalent |
| Export omits disabled state and focus ring | Mark unsupported and maintain canonical component contract | Claim round-trip success because lint passes |
| Change theme token at owner | Regenerate derivative, check diff and changed rendered surface | Edit both representations separately |
| Source available but app cannot run | Record extracted evidence and missing rendered verification | Certify exact appearance |
| Motion walkthrough shows an action and its result | Use actual authorized product states; time captions to visible evidence, inspect frames and exported playback | Mock successful operation or crop important state |

Positive/negative controls must distinguish supported equivalence from loss, false-positive audit findings and valid exceptions. For visual methods compare candidate and existing skill on real representative work (not just a prompt); use existing evaluation protocol and freeze artifacts. Scoped checks during a ticket; broader cross-mode, motion and real-device acceptance at release candidate boundary. No mandatory Stitch account, API, CLI or MCP dependency is introduced by this PR.

## Review revision and qualification

The runtime Skills now use only generic exchange boundaries for projects already using or explicitly requesting an exchange format; DESIGN.md and Stitch details remain research-only. The token audit requires confirmed / inferred / unknown plus source locations. Walkthrough guidance is integrated into existing product-evidence decisions, not a tool-specific workflow.

2026-11-29 local synthetic smoke: Chromium 144.0.7559.96 via Playwright, an in-memory HTML button and status, keyboard focus and Enter, verified status before/after, CDP Accessibility.getFullAXTree (13 nodes), two 960×540 screenshots. FFmpeg 7.1.5 produced H.264 MP4, 97 frames, 4.041667 s, and complete decode succeeded. This proves the local capture/encode/decode path, not skill activation, real-product design quality or visual playback acceptance. An initial file URL navigation was blocked by environment policy; the test used a synthetic in-memory fixture, no private source. No Stitch/Remotion or DESIGN.md CLI execution, nor independent model comparison. Chrome DevTools MCP local npm lookup failed (DNS EAI_AGAIN); separate live MCP research is tracked in [aude-skills#226](https://github.com/rebuildup/aude-skills/issues/226).

Before release, follow the existing artifact-based evaluation protocol: independent held-out briefs and rubric, baseline/candidate normal discovery, repeated trials, actual capture/render/playback, hard evidence fidelity and preserved functionality, false-positive controls (unrelated projects and mockups), actual loaded context and runtime cost. Keep vendor-specific adapters research-only until their pinned tool/permission/round-trip trials pass. Do not conflate static release checks or the synthetic smoke with comparative effectiveness.
