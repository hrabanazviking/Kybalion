# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

1. README, if tracked as a documentation project: cite the base edition and add a transcription policy, marking the illustrations as editorial additions. Compare sample paragraphs against the edition and check image provenance.

## 2026-12-17

1. JSONL: add a per-release dataset card with origin and role counts; verify totals against each parsed line.
2. README chapter index: snapshot heading IDs before edits and test retrieval by old chapter links.
3. JSONL: keep normalized deduplication as a sidecar index so quotations retain original spelling; test two whitespace variants.

## 2026-12-18

1. Dataset JSONL: attach a release checksum to help distinguish downloads; validate a changed line causes a mismatch.
2. Dataset JSONL: create a small reader fixture for valid Unicode and a truncated last line; return the failed row number without logging dialogue.
3. README data link: offer a release-specific path alongside the rolling link; compare the documented checksum and release ID.

## 2026-12-19

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README source edition: separate transcription conventions from training material notes and verify a static export retains both labels.
2. README Training Dataset link: add instructions for deterministic train/eval assignment by dialogue ID; verify sample conversations remain in one split.

## 2026-12-20

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README Chapter II: assign stable IDs to the seven principle headings before deriving any navigation; verify chapter links survive a display-title punctuation change.
2. README Dedication and Introduction: distinguish front matter from training examples in any future export manifest; check the exporter does not turn dedicatory prose into a fabricated question-and-answer pair.

## 2026-12-21

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README cover and interstitial illustrations: replace URL-shaped alt text with concise meaningful descriptions or empty alt text for decorative images; verify a plain-text accessibility view has no raw asset URLs read aloud as captions.
2. README illustration paths: convert first-party asset links to relative paths so downloaded copies keep illustrations together with the text; check on a pinned checkout with networking disabled.

## 2026-12-22

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README introduction and chapter typography: preserve original typography using a normalized machine-readable transcription fixture separate from presentation markup, so future accessibility edits can be verified without asserting a new source edition; compare paragraph counts and normalized text after inserting a decorative image.

## 2026-12-23

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README chapter text: add a separate concordance of chapter titles and occurrence counts of a small declared term vocabulary, preserving the source text while aiding navigation; verify counts on a short known chapter excerpt and that adding an image does not affect them.
2. README chapter structure: provide a text-first print stylesheet or export option that starts chapters on new pages and excludes interstitial decoration without removing transcription text; inspect a sample export for continuous chapter content and clean page breaks.

## 2026-12-24

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README chapter formatting: add a text-export regression that compares paragraph order with the Markdown source after omitting only decorative assets, ensuring a reader export never drops substantive passages; check on an original short synthetic chapter.
2. README source notes: use explicit editor-added annotation labels in a separate apparatus rather than inserting indistinguishable comments inside the historic text, preserving citation integrity; verify a static export excludes labeled annotations when requested.

## 2026-12-25

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. README image markup: add meaningful short alt text for illustrative artwork rather than presenting the raw image URL as its own description, improving screen-reader navigation; inspect a static accessibility rendering of the first two illustration positions.
2. README chapter headings: add stable explicit chapter identifiers for external bookmarks independent of heading punctuation such as quotation marks, ensuring annotation links remain usable after a typography correction; test a local link to Chapter VII before and after harmless title formatting changes.

## 2026-12-26

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. Book_BT.md table of 22 Trumps: assign stable numeric row keys and a separate display sequence field, permitting Roman numeral and alternate numbering display without losing annotation references; check identifiers remain distinct across the 22 rows.
2. Book_BT.md preliminary remarks: put stated card category counts in a compact machine-readable inventory for readers to reconcile the full collection without modifying the historical interpretation; validate 22 plus 16 plus 40 equals 78.
3. Book_BT.md suit naming alternatives: distinguish preferred display names from aliases in a lookup table, making a literal search for Discs or Sceptres find the same category; test aliases resolve to the expected four canonical suit groups.

## 2026-12-27

Default branch `main` at [`3d967e0ea940`](https://github.com/hrabanazviking/Kybalion/tree/3d967e0ea940c6d07a96d6b2a9a3f0a306187af7); active.

1. Holographic_Emerald_Tablet.md opening illustration: replace URL-shaped alternative text with a descriptive caption supplied by the author, improving screen-reader navigation; check alt text independently of image loading.
2. Holographic_Emerald_Tablet.md numbered sections: add a text-only section contents index and verify its targets against rendered anchors, preserving the original text and enabling direct reading navigation.
3. Holographic_Emerald_Tablet.md opening illustration: use a repository-relative asset reference and verify target existence in the pinned tree, so branch or offline export does not require a moving raw URL; test a detached copy.

## 2026-12-28

Default branch `main` at [`dd5c29e17fdb`](https://github.com/hrabanazviking/Kybalion/tree/dd5c29e17fdb7ea57e0af8599ee7bcabf5c172fa); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: documentation / literary material; no code claimed.

1. Holographic_Emerald_Tablet.md Sections I–XIII: add explicit editorial classification of the holographic interpretation as a modern separately authored interpretive text versus a historic source transcription, preserving both without implying equivalence; check export metadata does not label modern interpretation as original ancient edition.
2. Holographic_Emerald_Tablet.md Sections I–XIII: provide separate glossary cross-references for terms used across multiple sections rather than inserting definitions into the text; resolve each reference against the intended section on a text-only rendering.

Limitations: Read-only pinned source and cumulative proposal comparison; proposals only; no tests run.

## 2026-12-29

Default branch `main` at [`c46d472513e2`](https://github.com/hrabanazviking/Kybalion/tree/c46d472513e2b298e78a46513233ddb3fb83da10); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Non-code: README.md chapter headings and transcription structure.

1. README.md Chapter XIV and Chapter XV: document a chapter-level transcription review status distinct from interpretation, allowing an uncertain transcription to remain visible without silently updating the source; check a fictitious correction receipt.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `main` at [`041bb79e5d98`](https://github.com/hrabanazviking/Kybalion/tree/041bb79e5d98a219b4318ddfaba07d368d0f330e); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: Holographic_Emerald_Tablet.md, LICENSE; cumulative SAGA_IDEAS.md reviewed.

No sufficiently supported new proposals for this sample.

Coverage note: No novel, source-grounded maintenance proposal retained after reviewing the short illustrative text and full cumulative ledger; native text rather than runtime code.



## 2026-12-31

Default branch `main` at [`cabd29913c6f`](https://github.com/hrabanazviking/Kybalion/tree/cabd29913c6f3f453737afb69c4e16960adb7009); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

No new qualifying public proposal in this bounded sample.

Coverage note: 0 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`77e2db3648d9`](https://github.com/hrabanazviking/Kybalion/tree/77e2db3648d93f349fa887ed9f0d894d46fd0722); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

No qualifying new public proposals in this bounded review.

Coverage note: 0 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-02

Default branch `main` at [`f2fe95ed89a8`](https://github.com/hrabanazviking/Kybalion/tree/f2fe95ed89a84c8924fed6af34478cecb8f8b347); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.


Coverage note: 0 qualifying public proposals; bounded sample, no code changes or tests executed.
