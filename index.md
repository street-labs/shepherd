# Traceability Index

This file maps every requirement slug to all the places it's referenced across the project. When a requirement changes, look it up here to find everything that needs updating.

**Every agent must keep this file up to date when creating or referencing requirement slugs.**

## How to Read This Index

Each entry lists a requirement slug and every artifact that references it:

- **Defined in**: The product spec where the requirement lives
- **Design**: Design spec(s) that address it
- **Engineering**: Engineering spec(s) and code file(s) that implement it
- **QA**: Test case(s) that cover it

## Index

### `FR-crp-file-load`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-paste-happy`, `TC-crp-macos-load-open-panel-single`, `TC-crp-macos-load-drag-drop-single`, `TC-crp-macos-binary-rejected-open-panel`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-display`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-display-line-numbers`, `TC-crp-macos-file-display-preserves-whitespace`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-syntax-highlight`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-syntax-highlight-detected`, `TC-crp-macos-syntax-highlight-all-languages`, `TC-crp-macos-syntax-highlight-fallback`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-line-comment-create`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-add-comment-single-line`, `TC-crp-macos-add-comment-gutter-indicator`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-line-comment-edit`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-edit-comment-happy`, `TC-crp-macos-edit-comment-stays-on-line`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-line-comment-delete`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-delete-comment-happy`, `TC-crp-macos-delete-comment-gutter-clears`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-comment-indicator`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-add-comment-gutter-indicator`, `TC-crp-macos-delete-comment-gutter-clears`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-comment-count`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-comment-count-global`, `TC-crp-macos-comment-count-increments`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-preamble`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-overall-comment-label`, `TC-crp-macos-overall-comment-in-prompt`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-generate`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-structure-happy`, `TC-crp-macos-prompt-auto-regenerates`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-preview`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-preview-live`, `TC-crp-macos-prompt-no-comments-placeholder`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-copy`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-copy-clipboard-happy`, `TC-crp-macos-copy-toolbar-animation`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-format`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-structure-happy`, `TC-crp-macos-prompt-structure-no-preamble`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-clear-session`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-clear-confirmation-dialog`, `TC-crp-macos-clear-no-confirm-empty`, `TC-crp-macos-multi-file-clear-all`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-filename-display`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-line-range-comment`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-add-comment-line-range`, `TC-crp-macos-add-comment-line-range-gutter`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-comment-navigation`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-nav-next`, `TC-crp-macos-comment-nav-prev`, `TC-crp-macos-comment-nav-wrap`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-large-file-perf`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-large-file-scroll-smooth`, `TC-crp-macos-large-file-load-time`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-render-time`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-render-time-under-500ms`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-prompt-gen-time`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-gen-time-under-300ms`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-client-only`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-no-network-traffic`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-browser-support`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-responsive-layout`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-accessibility-keyboard`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-keyboard-add-comment`, `TC-crp-macos-keyboard-open-file`, `TC-crp-macos-keyboard-copy-prompt`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `NFR-crp-no-data-persistence`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-load-paste`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-paste-happy`, `TC-crp-macos-load-paste-empty-clipboard`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-load-upload`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-open-panel-single`, `TC-crp-macos-load-open-panel-multi`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-load-drag-drop`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-drag-drop-single`, `TC-crp-macos-load-drag-drop-multi`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-syntax-highlight-detected`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-syntax-highlight-detected`, `TC-crp-macos-syntax-highlight-fallback`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-add-comment-single-line`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-add-comment-single-line`, `TC-crp-macos-add-comment-gutter-indicator`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-add-comment-line-range`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-add-comment-line-range`, `TC-crp-macos-add-comment-line-range-gutter`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-edit-comment`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-edit-comment-happy`, `TC-crp-macos-edit-comment-stays-on-line`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-delete-comment`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-delete-comment-happy`, `TC-crp-macos-delete-comment-gutter-clears`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-generate-prompt-structure`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-structure-happy`, `TC-crp-macos-prompt-structure-no-preamble`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-generate-prompt-no-comments`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-prompt-no-comments-placeholder`, `TC-crp-macos-prompt-clears-after-delete-all`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-copy-clipboard`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-copy-clipboard-happy`, `TC-crp-macos-copy-toolbar-animation`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-preview-matches-copy`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-preview-matches-copy`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-clear-confirmation`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-clear-confirmation-dialog`, `TC-crp-macos-clear-cancel-preserves`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-clear-no-confirm-empty`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-clear-no-confirm-empty`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-empty-state`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-empty-state-instructions`, `TC-crp-macos-empty-state-buttons-disabled`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-large-file-scroll`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-large-file-scroll-smooth`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-comment-navigation-next`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-nav-next`, `TC-crp-macos-comment-nav-prev`, `TC-crp-macos-comment-nav-wrap`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-keyboard-add-comment`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-keyboard-add-comment`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-binary-file-rejected`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-binary-rejected-open-panel`, `TC-crp-macos-binary-rejected-drag-drop`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sc-invoke-command`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-file-resolution`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-file-validation`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-app-serve`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-browser-open`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-auto-load-file`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-file-api`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sc-install`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: `scripts/install-command.sh`
- **QA**: —

### `FR-sc-server-shutdown`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-output-feedback`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-launcher-script`
- **Defined in**: `product/slash-command.md`
- **Design**: N/A (no visual changes)
- **Engineering**: —
- **QA**: —

### `NFR-sc-launch-speed`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-no-global-deps`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-cross-platform`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-localhost-only`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-no-telemetry`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-minimal-footprint`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-launch-happy-path`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-absolute-path`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-file-not-found`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-binary-file-rejected`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-permission-denied`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-directory-rejected`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-no-args-usage`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-large-file-warning`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-server-reuse`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-server-manual-stop`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-install-global`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: `scripts/install-command.sh`
- **QA**: —

### `AC-sc-install-symlink`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-session-clear-on-new-file`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-cross-platform-open`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-standalone-window`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-warm-launch-2s`
- **Defined in**: `product/slash-command.md`
- **Design**: N/A (no visual changes)
- **Engineering**: —
- **QA**: —

### `AC-sc-cold-launch-8s`
- **Defined in**: `product/slash-command.md`
- **Design**: N/A (no visual changes)
- **Engineering**: —
- **QA**: —

### `AC-sc-single-tool-call`
- **Defined in**: `product/slash-command.md`
- **Design**: N/A (no visual changes)
- **Engineering**: —
- **QA**: —

### `FR-sc-mac-invoke-command`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A (reuses existing macOS CRPG window)
- **Engineering**: `engineering/macos/slash-command.md` -> `.claude/commands/shepherd.md`, `.config/opencode/skills/shepherd/SKILL.md`
- **QA**: TBD

### `FR-sc-mac-launch`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/shepherd-launch.sh`, `engineering/apps/macos/ShepherdApp/ShepherdApp.swift`
- **QA**: TBD

### `FR-sc-mac-session-handoff`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/shepherd-launch.sh`, `engineering/apps/macos/Sources/Dependencies/SessionClient.swift`
- **QA**: TBD

### `FR-sc-mac-prebuild`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/install-command.sh`, `scripts/install-app.sh`
- **QA**: TBD

### `AC-sc-mac-launches-app`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/shepherd-launch.sh`
- **QA**: TBD

### `AC-sc-mac-no-server`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/shepherd-launch.sh`
- **QA**: TBD

### `AC-sc-mac-prompt-roundtrip`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `engineering/apps/macos/Sources/Dependencies/SessionClient.swift`, `.claude/commands/shepherd.md`
- **QA**: TBD

### `AC-sc-mac-coexists`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/install-command.sh`, `.claude/commands/shepherd.md`
- **QA**: TBD

### `AC-sc-mac-prebuild-fast`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/install-command.sh`
- **QA**: TBD

### `AC-sc-mac-prebuild`
- **Defined in**: `product/macos/slash-command.md`
- **Design**: N/A
- **Engineering**: `engineering/macos/slash-command.md` -> `scripts/install-command.sh`
- **QA**: TBD


### `FR-diff-baseline-ref`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-working-scope`, `TC-diff-commit-scope`

### `FR-diff-compute`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-tracked-file`, `TC-diff-untracked-file`

### `FR-diff-display`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-line-kinds`, `TC-diff-is-diff-detection`, `TC-diff-tint`

### `FR-diff-comment-create`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-comment-added-line`

### `FR-diff-prompt-format`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-prompt-notation`

### `FR-diff-empty-state`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-unchanged-file`

### `NFR-diff-compute-perf`
- **Defined in**: `product/diff-view.md`
- **Design**: —
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: —

### `NFR-diff-render-perf`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: —

### `NFR-diff-accessibility`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-prefix-present`

### `AC-diff-launch-shows-diff`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-working-scope`

### `AC-diff-added-removed-tint`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-tint`

### `AC-diff-untracked-all-added`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-untracked-file`

### `AC-diff-commit-scope-baseline`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-commit-scope`

### `AC-diff-comment-on-added-line`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-comment-added-line`

### `AC-diff-prompt-includes-diff`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-prompt-notation`

### `AC-diff-unchanged-file-full-content`
- **Defined in**: `product/diff-view.md`
- **Design**: `design/macos/diff-view.md`
- **Engineering**: `engineering/macos/diff-view.md`
- **QA**: `qa/macos/diff-view.md` -> `TC-diff-unchanged-file`

### `FR-sr-changeset-detection`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-file-filtering`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-file-list-display`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-iteration-loop`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-interactive-prompt-options`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-completion-summary`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-command-file`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-coexistence`, `TC-srm-install-symlink`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-install`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-symlink`, `TC-srm-install-degraded-no-swift`, `TC-srm-install-git-pull`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-scope-argument`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-multi-file-launch`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-launcher-context-flag`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-per-file-context`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-context-in-app`, `TC-srm-context-tab-switch`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-changeset-overview`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-context-in-app`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-priority-ordering`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-priority-tab-order`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-feedback-collection`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-interactive-prompt-options`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-git-required`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-not-git-repo`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `NFR-sr-startup-speed`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `NFR-sr-no-dependencies`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: —

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `NFR-sr-agent-native`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `NFR-sr-cross-platform`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: —

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-happy-path`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-filters-lockfiles`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-filters-generated`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-filters-binary`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-includes-config`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-excludes-deleted`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-skip-file`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-skip-file`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-quit-early`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-quit-early`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-no-changes`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-no-changes`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-all-filtered`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-all-filtered`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-not-git-repo`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-not-git-repo`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-invokes-shepherd`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-list-command`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-context-in-app`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-completion-summary`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-sorted-file-list`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-priority-tab-order`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-batch-open`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-priority-tab-order`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-unified-prompt`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-skip-file`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-install-global`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-symlink`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-crp-done-action`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-sends-prompt`, `TC-crp-macos-done-auto-close-reliable`, `TC-crp-macos-done-disabled-no-comments`, `TC-crp-macos-done-hidden-standalone`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-prompt-handoff`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-sends-prompt`, `TC-crp-macos-done-fallback-clipboard`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-sends-prompt`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-sends-prompt`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-confirmation`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-sends-prompt`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-auto-close`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-auto-close-reliable`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-fallback-clipboard`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-fallback-clipboard`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-disabled-no-comments`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-disabled-no-comments`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-done-standalone-hidden`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-hidden-standalone`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sc-prompt-receive`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-prompt-output-api`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-prompt-cleanup`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-sc-watcher-low-overhead`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-prompt-received`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-prompt-watcher-timeout`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-prompt-cleanup-stale`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-prompt-output-api-success`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-prompt-output-api-localhost-only`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-detect-markdown`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-render-toggle`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-render-commonmark`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-render-styling`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-element-id`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-rendered-comment-create`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-rendered-comment-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-switch-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-raw-diff-unchanged`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-rendered-diff-display`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-rendered-diff-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-mdr-rendered-diff-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-render-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-render-scroll-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-rendered-diff-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-xss-safety`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-client-only`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-mdr-accessibility`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-toggle-appears`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-toggle-hidden-non-md`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-render-basic`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-render-gfm`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-render-code-blocks`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-raw-unchanged`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-comment-rendered-element`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-comment-heading`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-comment-prompt-format`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-switch-clears-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-switch-no-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-rendered-diff-additions`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-rendered-diff-removals`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-rendered-diff-modifications`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-rendered-diff-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-rendered-diff-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-html-sanitized`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-large-file-renders`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-keyboard-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-mdr-diff-fallback`
- **Defined in**: `product/markdown-render.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-system-preference`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-manual-toggle`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-persistence`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-realtime-tracking`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-full-surface-coverage`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-dm-css-custom-properties`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-dm-no-fouc`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-dm-smooth-transition`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-dm-syntax-highlight-both-themes`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-dm-contrast-ratios`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `NFR-dm-no-performance-impact`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-default-respects-system`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-default-light-system`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-toggle-to-dark`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-toggle-to-light`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-toggle-to-system`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-persistence-survives-reload`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-persistence-system-survives-reload`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-realtime-os-change`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-manual-ignores-os`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-syntax-highlight-dark`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-syntax-highlight-light`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-all-surfaces-themed`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-diff-view-themed`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-drop-zone-themed`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-dialog-themed`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-no-fouc`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-localstorage-unavailable`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-dm-keyboard-toggle`
- **Defined in**: `product/dark-mode.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-crp-multi-file-load`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-load-adds`, `TC-crp-macos-multi-file-drop-multiple`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-multi-file-nav`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-switch-preserves`, `TC-crp-macos-file-tree-disambiguates-same-name`, `TC-crp-macos-file-tree-collapse-expand`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-multi-file-remove`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-remove-with-comments`, `TC-crp-macos-multi-file-remove-no-comments`, `TC-crp-macos-multi-file-remove-last-empty`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-multi-file-prompt`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-prompt-structure`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-multi-file-prompt-format`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-prompt-structure`, `TC-crp-macos-multi-file-prompt-omits-uncommented`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-load-adds`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-load-adds`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-drop-multiple`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-drop-multiple`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-nav-preserves-state`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-switch-preserves`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-remove-with-comments`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-remove-with-comments`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-remove-no-comments`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-remove-no-comments`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-prompt-structure`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-prompt-structure`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-prompt-omits-uncommented`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-prompt-omits-uncommented`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-comment-count`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-comment-count-global`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-clear-all`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-clear-all`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-multi-file-empty-after-remove-last`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-file-remove-last-empty`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-path-display`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-tree-disambiguates-same-name`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-path-single-dir`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-tree-single-dir`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sr-context-handoff`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-launcher-context-flag`, `TC-srm-launcher-no-context-flag`, `TC-srm-context-in-app`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-context-in-crpg`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-context-in-app`, `TC-srm-context-tab-switch`, `TC-srm-context-graceful-missing`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-auto-open`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-interactive-prompt`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-interactive-prompt-options`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-crp-review-context-receive`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-overall-visible`, `TC-crp-macos-context-graceful-missing`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-review-context-display`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-overall-visible`, `TC-crp-macos-context-per-file-visible`, `TC-crp-macos-context-neutral-vs-review`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-review-context-overall`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-overall-visible`, `TC-crp-macos-context-sidebar-collapse`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-review-context-per-file`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-per-file-visible`, `TC-crp-macos-context-per-file-initial`, `TC-crp-macos-context-per-file-switches`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-overall-visible`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-overall-visible`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-per-file-visible`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-per-file-visible`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-per-file-switches`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-per-file-switches`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-neutral-vs-review`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-neutral-vs-review`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-graceful-missing`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-graceful-missing`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-readonly`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-readonly`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-reviewed-toggle`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-mark-reviewed-happy`, `TC-crp-macos-unmark-reviewed-happy`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-reviewed-visual`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-mark-reviewed-happy`, `TC-crp-macos-unmark-reviewed-happy`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-reviewed-grouping`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-grouping-tree`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-reviewed-progress`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-progress-count`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-reviewed-persistence`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-survives-tab-switch`, `TC-crp-macos-reviewed-clear-session-resets`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-mark-reviewed`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-mark-reviewed-happy`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-unmark-reviewed`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-unmark-reviewed-happy`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-reviewed-grouping`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-grouping-tree`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-reviewed-progress-count`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-progress-count`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-reviewed-survives-tab-switch`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-survives-tab-switch`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-reviewed-with-comments`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-independent-of-comments`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-reviewed-clear-session`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-reviewed-clear-session-resets`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-review-context-collapsible`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-sidebar-collapse`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-context-sidebar-collapse`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-context-sidebar-collapse`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-overall-comment-label`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-overall-comment-label`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-overall-comment-in-prompt`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-overall-comment-in-prompt`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-comment-summary`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-summary-shows-all`, `TC-crp-macos-comment-summary-realtime`, `TC-crp-macos-comment-summary-empty`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-comment-summary-shows-all`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-summary-shows-all`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-comment-summary-realtime`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-summary-realtime`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-comment-summary-empty`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-comment-summary-empty`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-line-wrap`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-toggle-on`, `TC-crp-macos-line-wrap-toggle-off`, `TC-crp-macos-line-wrap-default-on`, `TC-crp-macos-line-wrap-persists-session`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-line-wrap-toggle`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-toggle-on`, `TC-crp-macos-line-wrap-toggle-off`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-line-wrap-preserves-line-numbers`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-preserves-line-numbers`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-line-wrap-comment-target`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-comment-target`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-line-wrap-default-on`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-default-on`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-line-wrap-persists-session`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-line-wrap-persists-session`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sc-session-id`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

- **Product**: `product/ios/code-review-prompt.md`
- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-sc-dynamic-port`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-session-scoped-output`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sc-concurrent-windows`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-sc-session-cleanup`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-crp-session-identity`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-session-identity-title`, `TC-crp-macos-session-identity-standalone`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-sc-concurrent-sessions`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `AC-sc-session-output-isolation`
- **Defined in**: `product/slash-command.md`
- **Design**: —
- **Engineering**: —
- **QA**: —

### `FR-crp-panel-resize`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-panel-resize-drag`, `TC-crp-macos-panel-resize-min-max`, `TC-crp-macos-panel-resize-double-click-reset`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-active-file-path`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-active-file-path-visible`, `TC-crp-macos-active-file-path-switches`, `TC-crp-macos-active-file-path-hidden-single`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-file-tooltip`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-tooltip-full-path`, `TC-crp-macos-file-tooltip-reviewed-status`

- **Product**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-panel-resize-drag`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-panel-resize-drag`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-panel-resize-bounds`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-panel-resize-min-max`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-panel-resize-double-click`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-panel-resize-double-click-reset`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-panel-resize-persists`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-panel-resize-persists-file-switch`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-panel-resize-keyboard`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: —
- **Engineering**: —
- **QA**: _coverage TBD_

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-active-file-path-visible`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-active-file-path-visible`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-active-file-path-switches`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-active-file-path-switches`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-active-file-path-single-file`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-active-file-path-hidden-single`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-tooltip-full-path`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-tooltip-full-path`

- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `AC-crp-file-tooltip-reviewed`
- **Defined in**: `product/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-tooltip-reviewed-status`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`
### `FR-crp-macos-window-management`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-window-multi-session`, `TC-crp-macos-window-restore-geometry`, `TC-crp-macos-window-min-size`, `TC-crp-macos-window-fits-screen`, `TC-crp-macos-close-last-window-keeps-running`

### `FR-crp-macos-menu-bar`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-menu-copy-disabled`, `TC-crp-macos-menu-shortcuts-displayed`, `TC-crp-macos-menu-standard-items`

### `FR-crp-macos-keyboard-shortcuts`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-keyboard-open-file`, `TC-crp-macos-keyboard-copy-prompt`, `TC-crp-macos-keyboard-close-window`, `TC-crp-macos-keyboard-undo-redo`

### `FR-crp-macos-file-open-panel`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-open-panel-single`, `TC-crp-macos-load-open-panel-multi`

### `FR-crp-macos-drag-drop-finder`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-drag-drop-single`, `TC-crp-macos-load-drag-drop-multi`, `TC-crp-macos-drag-drop-finder-path`

### `FR-crp-macos-clipboard`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-copy-clipboard-happy`

### `FR-crp-macos-system-appearance`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-appearance-follows-system`, `TC-crp-macos-no-appearance-toggle`

### `FR-crp-macos-auto-close`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-auto-close-reliable`

### `FR-crp-macos-slash-command-launch`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-slash-command-launch-session`, `TC-crp-macos-window-deduplicate`

### `FR-crp-macos-standalone-mode`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-hidden-standalone`, `TC-crp-macos-standalone-open-panel`

### `FR-crp-macos-sandboxed-file-access`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-permission-error`

### `FR-crp-macos-distribution`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-signed-notarized`

### `NFR-crp-macos-launch-time`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-launch-cold-time`

### `NFR-crp-macos-memory`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-memory-typical-session`, `TC-crp-macos-memory-idle`

### `NFR-crp-macos-min-version`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-min-version-enforced`

### `AC-crp-macos-window-open`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-window-multi-session`

### `AC-crp-macos-window-restore`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-window-restore-geometry`

### `AC-crp-macos-window-deduplicate`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-window-deduplicate`

### `AC-crp-macos-menu-copy-disabled`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-menu-copy-disabled`

### `AC-crp-macos-menu-shortcuts`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-menu-shortcuts-displayed`

### `AC-crp-macos-open-panel-multi`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-load-open-panel-multi`

### `AC-crp-macos-drag-drop-finder-path`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-drag-drop-finder-path`

### `AC-crp-macos-appearance-follows-system`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-appearance-follows-system`

### `AC-crp-macos-no-appearance-toggle`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-no-appearance-toggle`

### `AC-crp-macos-auto-close-reliable`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-auto-close-reliable`

### `AC-crp-macos-slash-command-launch-session`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-slash-command-launch-session`

### `AC-crp-macos-standalone-no-done`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-done-hidden-standalone`

### `AC-crp-macos-standalone-open-panel`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-standalone-open-panel`

### `AC-crp-macos-file-permission-error`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-file-permission-error`

### `AC-crp-macos-signed-notarized`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-signed-notarized`

### `AC-crp-macos-launch-cold`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-launch-cold-time`

### `AC-crp-macos-memory-typical`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-memory-typical-session`

### `AC-crp-macos-min-version-enforced`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-min-version-enforced`

### `AC-crp-macos-multi-window-independent`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-multi-window-independent`

### `AC-crp-macos-close-last-window`
- **Defined in**: `product/macos/code-review-prompt.md`
- **Design**: `design/macos/code-review-prompt.md`
- **Engineering**: `engineering/macos/code-review-prompt.md`
- **QA**: `qa/macos/code-review-prompt.md` -> `TC-crp-macos-close-last-window-keeps-running`

### `FR-srm-coexists`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `scripts/install-command.sh`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-coexistence`

### `FR-srm-command-file`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-coexistence`, `TC-srm-install-symlink`

### `FR-srm-multi-file-launch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `scripts/shepherd-launch.sh`, `.claude/commands/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-launcher-context-flag`

### `FR-srm-context-handoff`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `scripts/shepherd-launch.sh`, `.claude/commands/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-launcher-context-flag`, `TC-srm-launcher-no-context-flag`, `TC-srm-context-in-app`

### `FR-srm-install`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `scripts/install-command.sh`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-symlink`, `TC-srm-install-degraded-no-swift`, `TC-srm-install-git-pull`

### `NFR-srm-launch-budget`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

### `NFR-srm-no-server`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-no-server`

### `NFR-srm-platform-restriction`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-binary-missing-error`, `TC-srm-install-degraded-no-swift`

### `AC-srm-coexists`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-coexistence`

### `AC-srm-batch-open-native`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-priority-tab-order`

### `AC-srm-no-server`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-no-server`

### `AC-srm-context-in-app`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`, `TC-srm-context-in-app`, `TC-srm-context-tab-switch`, `TC-srm-context-graceful-missing`

### `AC-srm-session-isolation`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-session-isolation`

### `AC-srm-prompt-roundtrip`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-happy-path`

### `AC-srm-cancel`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-cancel-keeps-window`, `TC-srm-interactive-prompt-options`

### `AC-srm-install-symlink`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-symlink`

### `AC-srm-install-degraded`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-degraded-no-swift`

### `AC-srm-install-git-pull`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-install-git-pull`

### `FR-srm-scope-modes`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-default-scope`, `TC-srm-scope-invalid`, `TC-srm-branch-scope`, `TC-srm-commit-scope`, `TC-srm-range-scope`

### `FR-srm-branch-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-branch-scope`

### `FR-srm-commit-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-commit-scope`

### `FR-srm-range-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-range-scope`

### `FR-srm-commit-mode-no-untracked`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-branch-scope`, `TC-srm-commit-scope`, `TC-srm-range-scope`

### `FR-srm-no-blank-window`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`, `.claude/commands/shepherd-review.md`, `.config/opencode/skills/shepherd-review/SKILL.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-empty-no-launch`, `TC-srm-no-changes`

### `AC-srm-default-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-default-scope`

### `AC-srm-branch-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-branch-scope`

### `AC-srm-commit-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-commit-scope`

### `AC-srm-range-scope`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-range-scope`

### `AC-srm-commit-excludes-untracked`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-branch-scope`, `TC-srm-commit-scope`, `TC-srm-range-scope`

### `AC-srm-empty-no-launch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-empty-no-launch`, `TC-srm-no-changes`

### `FR-srm-identity-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-identity-load`, `TC-srm-identity-no-key`, `TC-srm-bunker-uri-malformed`

### `FR-srm-relay-settings`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-relay-settings`

### `FR-srm-event-sign`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-comment-publish`, `TC-srm-signer-unit`, `TC-srm-bunker-sign`

### `FR-srm-event-publish`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-comment-publish`, `TC-srm-publish-relay-failure`

### `FR-srm-comment-publish-on-submit`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-comment-publish`, `TC-srm-comment-publish-no-identity`

### `FR-srm-reply-to-reply`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-reply-to-reply`, `TC-sr-patch-reply-respond`

### `FR-srm-identity-indicator`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-identity-indicator`, `TC-srm-identity-no-key`, `TC-srm-bunker-identity-indicator`

### `AC-srm-identity-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-identity-load`, `TC-srm-identity-no-key`

### `AC-srm-relay-settings`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-relay-settings`

### `AC-srm-comment-publish`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-comment-publish`, `TC-srm-comment-publish-no-identity`

### `AC-srm-reply-to-reply`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-reply-to-reply`

### `AC-srm-publish-no-dup`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-publish-no-dup`

### `AC-srm-publish-relay-failure`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-publish-relay-failure`

### `FR-srm-bunker-connect`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-connect`, `TC-srm-bunker-uri-malformed`, `TC-srm-nip44-unit`

### `FR-srm-bunker-sign-failure`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-sign-failure`

### `AC-srm-bunker-connect`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-connect`, `TC-srm-bunker-uri-malformed`

### `AC-srm-bunker-sign`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-sign`

### `AC-srm-bunker-sign-failure`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-sign-failure`

### `FR-srm-patch-open-entry`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/FileDropZoneView.swift`, `engineering/apps/macos/Sources/OpenPatchFeature/OpenPatchView.swift` (implemented)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-happy`

### `FR-srm-patch-open-input`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/OpenPatchFeature/OpenPatchFeature.swift`, `engineering/apps/macos/Sources/Dependencies/NIP19Decode.swift` (implemented)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-nevent`, `TC-srm-patch-open-invalid-id`

### `FR-srm-patch-open-fetch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/OpenPatchFeature/OpenPatchFeature.swift`, `engineering/apps/macos/Sources/Dependencies/RelayClient.swift` (implemented)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-not-found`, `TC-srm-patch-open-wrong-kind`, `TC-srm-patch-open-bad-diff`, `TC-srm-patch-open-no-relays`

### `FR-srm-patch-open-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift`, `engineering/apps/macos/Sources/SharedModels/PatchDiffSplitter.swift` (implemented)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-happy`, `TC-srm-patch-open-splitter-unit`

### `AC-srm-patch-open-happy`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-happy`, `TC-srm-patch-open-splitter-unit`

### `AC-srm-patch-open-nevent`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-nevent`

### `AC-srm-patch-open-invalid-id`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-invalid-id`

### `AC-srm-patch-open-not-found`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-not-found`

### `AC-srm-patch-open-wrong-kind`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-wrong-kind`

### `AC-srm-patch-open-bad-diff`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-bad-diff`

### `AC-srm-patch-open-no-relays`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-no-relays`

### `AC-srm-patch-open-activates-thread`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-patch-open-activates-thread`

### `FR-srm-deeplink-scheme`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/ShepherdApp/Resources/Info.plist`, `engineering/apps/macos/ShepherdApp/ShepherdApp.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-scheme`

### `FR-srm-deeplink-patch-format`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/ShepherdApp/ShepherdApp.swift`, `engineering/apps/macos/Sources/Dependencies/RelayClient.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-parse-unit`, `TC-srm-deeplink-nevent`

### `FR-srm-deeplink-route`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift`, `engineering/apps/macos/Sources/Dependencies/PatchFetcher.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-patch-load`, `TC-srm-deeplink-fetcher-unit`

### `FR-srm-deeplink-cold-launch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/ShepherdApp/ShepherdApp.swift`, `engineering/apps/macos/Sources/AppFeature/AppFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-cold-launch`

### `FR-srm-deeplink-warm-empty`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-warm-empty`

### `FR-srm-deeplink-warm-in-progress`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-warm-in-progress-replace`, `TC-srm-deeplink-warm-in-progress-cancel`, `TC-srm-deeplink-warm-no-comments`

### `FR-srm-deeplink-malformed`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/ShepherdApp/ShepherdApp.swift`, `engineering/apps/macos/Sources/AppFeature/AppFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-malformed`, `TC-srm-deeplink-parse-unit`

### `FR-srm-deeplink-errors`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift`, `engineering/apps/macos/Sources/Dependencies/PatchFetcher.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-not-found`, `TC-srm-deeplink-wrong-kind`, `TC-srm-deeplink-bad-diff`, `TC-srm-deeplink-no-relays`

### `NFR-srm-deeplink-latency`
- **Defined in**: `product/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-cold-launch`

### `AC-srm-deeplink-scheme`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-scheme`

### `AC-srm-deeplink-patch-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-patch-load`, `TC-srm-deeplink-fetcher-unit`

### `AC-srm-deeplink-nevent`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-nevent`

### `AC-srm-deeplink-cold-launch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-cold-launch`

### `AC-srm-deeplink-warm-empty`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-warm-empty`

### `AC-srm-deeplink-warm-in-progress`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-warm-in-progress-replace`, `TC-srm-deeplink-warm-in-progress-cancel`, `TC-srm-deeplink-warm-no-comments`

### `AC-srm-deeplink-malformed`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-malformed`, `TC-srm-deeplink-parse-unit`

### `AC-srm-deeplink-not-found`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-not-found`

### `AC-srm-deeplink-wrong-kind`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-wrong-kind`

### `AC-srm-deeplink-bad-diff`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-bad-diff`

### `AC-srm-deeplink-no-relays`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-no-relays`

### `AC-srm-deeplink-activates-thread`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-activates-thread`

### `FR-srm-deeplink-pr-format`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/ShepherdApp/ShepherdApp.swift`, `engineering/apps/macos/Sources/Dependencies/RelayClient.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-pr-load`, `TC-srm-deeplink-parse-unit`

### `FR-srm-pr-open-fetch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/Dependencies/PatchFetcher.swift`, `engineering/apps/macos/Sources/OpenPatchFeature/OpenPatchFeature.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-happy`, `TC-srm-pr-open-no-clone`, `TC-srm-pr-open-no-commit`, `TC-srm-pr-open-fetcher-unit`

### `FR-srm-pr-open-clone`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/Dependencies/GitClient.swift`, `engineering/apps/macos/Sources/Dependencies/PatchFetcher.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-happy`, `TC-srm-pr-open-merge-base`, `TC-srm-pr-open-no-merge-base`, `TC-srm-pr-open-clone-failure`, `TC-srm-pr-open-commit-not-found`, `TC-srm-pr-open-fetcher-unit`

### `FR-srm-pr-open-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/AppFeature/AppFeature.swift`, `engineering/apps/macos/Sources/SharedModels/PatchDiffSplitter.swift`, `engineering/apps/macos/Sources/SharedModels/ReviewContext.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-happy`, `TC-srm-pr-open-activates-thread`

### `NFR-srm-pr-open-git-required`
- **Defined in**: `product/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`; `engineering/apps/macos/Sources/Dependencies/GitClient.swift` (planned)
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-git-required`

### `AC-srm-pr-open-happy`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-happy`, `TC-srm-pr-open-fetcher-unit`

### `AC-srm-pr-open-merge-base`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-merge-base`

### `AC-srm-pr-open-no-merge-base`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-no-merge-base`

### `AC-srm-pr-open-no-clone`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-no-clone`

### `AC-srm-pr-open-no-commit`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-no-commit`

### `AC-srm-pr-open-clone-failure`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-clone-failure`

### `AC-srm-pr-open-commit-not-found`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-commit-not-found`

### `AC-srm-pr-open-empty-diff`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-empty-diff`

### `AC-srm-pr-open-git-required`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-git-required`

### `AC-srm-pr-open-activates-thread`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-pr-open-activates-thread`

### `AC-srm-deeplink-pr-load`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-pr-load`

### `AC-srm-deeplink-pr-cold-launch`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-pr-cold-launch`

### `AC-srm-deeplink-pr-clone-failure`
- **Defined in**: `product/macos/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-deeplink-pr-clone-failure`

### `FR-mdr-detect-markdown`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-toggle-appears-markdown`, `TC-mdr-toggle-hidden-typescript`

### `FR-mdr-render-toggle`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-toggle-appears-markdown`, `TC-mdr-switch-no-comments-immediate`

### `FR-mdr-render-commonmark`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-render-basic-commonmark`, `TC-mdr-render-gfm-tables`, `TC-mdr-render-gfm-task-lists`, `TC-mdr-render-gfm-strikethrough`, `TC-mdr-render-code-blocks-syntax`

### `FR-mdr-render-styling`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-render-basic-commonmark`, `TC-mdr-render-code-blocks-syntax`

### `FR-mdr-element-id`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-heading-anchors-line`

### `FR-mdr-rendered-comment-create`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-paragraph-hover`, `TC-mdr-comment-paragraph-submit`

### `FR-mdr-rendered-comment-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-heading-anchors-line`, `TC-mdr-comment-prompt-raw-source`

### `FR-mdr-switch-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-switch-rendered-to-raw-confirm`, `TC-mdr-switch-no-comments-immediate`

### `FR-mdr-raw-diff-unchanged`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-raw-unchanged-syntax-highlight`

### `FR-mdr-rendered-diff-display`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-added-paragraph-green`, `TC-mdr-diff-removed-paragraph-strikethrough`, `TC-mdr-diff-modified-word-level`, `TC-mdr-diff-fallback-80-percent-changed`

### `FR-mdr-rendered-diff-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-comment-modified-element`

### `FR-mdr-rendered-diff-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-prompt-old-new-source`

### `NFR-mdr-render-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-perf-5k-lines-render`

### `NFR-mdr-render-scroll-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-perf-scroll-smooth`

### `NFR-mdr-rendered-diff-perf`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-perf-diff-5k`

### `NFR-mdr-xss-safety`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-xss-script-stripped`, `TC-mdr-xss-onerror-stripped`

### `NFR-mdr-client-only`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: —

### `NFR-mdr-accessibility`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-keyboard-tab-focus`, `TC-mdr-keyboard-enter-comment`, `TC-mdr-voiceover-diff-annotations`

### `AC-mdr-toggle-appears`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-toggle-appears-markdown`

### `AC-mdr-toggle-hidden-non-md`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-toggle-hidden-typescript`

### `AC-mdr-render-basic`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-render-basic-commonmark`

### `AC-mdr-render-gfm`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-render-gfm-tables`, `TC-mdr-render-gfm-task-lists`, `TC-mdr-render-gfm-strikethrough`

### `AC-mdr-render-code-blocks`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-render-code-blocks-syntax`

### `AC-mdr-raw-unchanged`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-raw-unchanged-syntax-highlight`

### `AC-mdr-comment-rendered-element`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-paragraph-hover`, `TC-mdr-comment-paragraph-submit`

### `AC-mdr-comment-heading`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-heading-anchors-line`

### `AC-mdr-comment-prompt-format`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-comment-prompt-raw-source`

### `AC-mdr-switch-clears-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-switch-raw-to-rendered-confirm`, `TC-mdr-switch-rendered-to-raw-confirm`

### `AC-mdr-switch-no-comments`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-switch-no-comments-immediate`

### `AC-mdr-rendered-diff-additions`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-added-paragraph-green`

### `AC-mdr-rendered-diff-removals`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-removed-paragraph-strikethrough`

### `AC-mdr-rendered-diff-modifications`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-modified-word-level`

### `AC-mdr-rendered-diff-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-comment-modified-element`

### `AC-mdr-rendered-diff-prompt`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-prompt-old-new-source`

### `AC-mdr-html-sanitized`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-xss-script-stripped`, `TC-mdr-xss-onerror-stripped`

### `AC-mdr-large-file-renders`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-perf-5k-lines-render`, `TC-mdr-perf-scroll-smooth`

### `AC-mdr-keyboard-comment`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-keyboard-tab-focus`, `TC-mdr-keyboard-enter-comment`

### `AC-mdr-diff-fallback`
- **Defined in**: `product/markdown-render.md`
- **Design**: `design/macos/markdown-render.md`
- **Engineering**: `engineering/macos/markdown-render.md`
- **QA**: `qa/macos/markdown-render.md` -> `TC-mdr-diff-fallback-80-percent-changed`

### `FR-sr-patch-source`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-happy-path`, `TC-sr-patch-event-not-found`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-fetch`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-happy-path`, `TC-sr-patch-event-not-found`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-validation`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-invalid-diff`, `TC-sr-patch-invalid-event-id`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-application`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-application-conflicts`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-metadata-display`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-metadata-displayed`

- **Product**: `product/ios/code-review-prompt.md`
- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-replies-display`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-replies-displayed`, `TC-sr-patch-replies-empty`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-replies-live`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-replies-live`, `TC-sr-patch-replies-live-no-relays`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-relay-client`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-replies-live`, `TC-sr-patch-replies-live-no-relays`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-pr-source`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-happy-path`, `TC-sr-pr-event-not-found`

### `FR-sr-pr-fetch`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-happy-path`, `TC-sr-pr-wrong-kind`, `TC-sr-pr-missing-tags`

### `FR-sr-pr-diff-acquisition`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-fetch-fails`, `TC-sr-pr-missing-tags`

### `FR-sr-pr-metadata-display`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-metadata-displayed`

### `AC-sr-pr-happy-path`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-happy-path`

### `AC-sr-pr-event-not-found`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-event-not-found`

### `AC-sr-pr-wrong-kind`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-wrong-kind`

### `AC-sr-pr-missing-tags`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-missing-tags`

### `AC-sr-pr-fetch-fails`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-fetch-fails`

### `AC-sr-pr-metadata-displayed`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-metadata-displayed`

### `AC-sr-pr-conflicting-args`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-pr-conflicting-args`

### `FR-sr-patch-reply-publish`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-reply-publish`, `TC-srm-comment-publish`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-reviewer-identity`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-identity-load`, `TC-srm-identity-indicator`, `TC-srm-bunker-connect`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-bunker-signing`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-sign`, `TC-srm-bunker-sign-failure`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-sr-patch-reply-respond`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-reply-respond`, `TC-srm-reply-to-reply`

- **Product**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-happy-path`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-happy-path`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-event-not-found`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-event-not-found`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-invalid-diff`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-invalid-diff`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-application-conflicts`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-application-conflicts`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-metadata-displayed`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-metadata-displayed`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-invalid-event-id`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-invalid-event-id`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-conflicting-args`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-conflicting-args`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-reply-publish`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-reply-publish`, `TC-srm-comment-publish`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-patch-reply-respond`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-sr-patch-reply-respond`, `TC-srm-reply-to-reply`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-reviewer-identity`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-identity-load`, `TC-srm-identity-no-key`, `TC-srm-identity-indicator`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `AC-sr-bunker-signing`
- **Defined in**: `product/shepherd-review.md`
- **Design**: `design/macos/shepherd-review.md`
- **Engineering**: `engineering/macos/shepherd-review.md`
- **QA**: `qa/macos/shepherd-review.md` -> `TC-srm-bunker-sign`, `TC-srm-bunker-sign-failure`

- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
### `FR-id-nsec-login`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-login-valid`, `TC-id-login-persists`, `TC-id-login-invalid-format`, `TC-id-login-invalid-checksum`, `TC-id-login-invalid-length`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-create-new`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-create-new`, `TC-id-create-shows-nsec`, `TC-id-create-confirm-required`, `TC-id-generated-key-valid`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-persistence`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-login-persists`, `TC-id-create-persists`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-show-new-nsec`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-create-shows-nsec`, `TC-id-create-confirm-required`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-active-indicator`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-active-indicator`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-logout`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-logout`, `TC-id-logout-then-relaunch`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-out-of-band-honored`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-out-of-band-skips`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-no-silent-override`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-precedence-inapp-over-env`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-screen-when-no-identity`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-skip-read-only`, `TC-id-logout-then-relaunch`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-optional-reentry`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-switch-identity`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `NFR-id-no-plaintext-key`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-no-plaintext-disk`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `NFR-id-key-stays-local`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-no-plaintext-disk`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `NFR-id-login-latency`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-login-latency`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `NFR-id-key-validity`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-generated-key-valid`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-login-valid`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-login-valid`, `TC-id-login-persists`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-login-invalid`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-login-invalid-format`, `TC-id-login-invalid-checksum`, `TC-id-login-invalid-length`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-create-new`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-create-new`, `TC-id-create-shows-nsec`, `TC-id-create-confirm-required`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-create-persists`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-create-persists`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-created-can-publish`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-created-publishes`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-logout`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-logout`, `TC-id-logout-then-relaunch`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-out-of-band-skips`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-out-of-band-skips`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-no-launch-prompt`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`, `design/ios/identity.md`
- **Engineering**: `engineering/macos/identity.md`, `engineering/ios/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-no-launch-prompt`; `qa/ios/identity.md` -> `TC-id-ios-no-launch-prompt`

### `AC-id-dismiss-read-only`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-skip-read-only`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-active-shown`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-active-indicator`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-no-plaintext`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-no-plaintext-disk`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-switch`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-switch-identity`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-bunker-login`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-login-valid`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-bunker-persist`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-persists`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-id-bunker-connect-failure`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-connect-failure`, `TC-id-bunker-connect-latency`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `NFR-id-bunker-connect-latency`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-connect-latency`

- **Product**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-login-valid`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-login-valid`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-login-invalid-uri`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-login-invalid-uri`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-connect-failure`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-connect-failure`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-persists`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-persists`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-can-publish`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-can-publish`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-logout`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-logout`

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `AC-id-bunker-no-host-key`
- **Defined in**: `product/identity.md`
- **Design**: `design/macos/identity.md`
- **Engineering**: `engineering/macos/identity.md`
- **QA**: `qa/macos/identity.md` -> `TC-id-bunker-no-host-key`

<!-- iOS platform entries (pdeq-kickoff: add ios platform) -->

- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md`
### `FR-crp-ios-patch-only-entry`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-patch-only-entry`

### `FR-crp-ios-adaptive-layout`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-adaptive-iphone`, `TC-crp-ios-adaptive-ipad`, `TC-crp-ios-adaptive-rotation`

### `FR-crp-ios-system-appearance`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-appearance-system`, `TC-crp-ios-no-appearance-toggle`

### `FR-crp-ios-clipboard`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-copy-clipboard`

### `FR-crp-ios-background-handoff`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-background-resume`

### `NFR-crp-ios-min-version`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-min-version`

### `NFR-crp-ios-launch-time`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`

### `NFR-crp-ios-memory`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md`

### `AC-crp-ios-patch-only-entry`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-patch-only-entry`

### `AC-crp-ios-adaptive-layout`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-adaptive-iphone`, `TC-crp-ios-adaptive-ipad`, `TC-crp-ios-adaptive-rotation`

### `AC-crp-ios-system-appearance`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-appearance-system`, `TC-crp-ios-no-appearance-toggle`

### `AC-crp-ios-clipboard`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-copy-clipboard`

### `AC-crp-ios-background-handoff`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-background-resume`

### `AC-crp-ios-min-version`
- **Defined in**: `product/ios/code-review-prompt.md`
- **Design**: `design/ios/code-review-prompt.md`
- **Engineering**: `engineering/ios/code-review-prompt.md`
- **QA**: `qa/ios/code-review-prompt.md` -> `TC-crp-ios-min-version`

### `FR-sri-patch-open-entry`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-happy`

### `FR-sri-patch-open-input`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-happy`, `TC-sri-patch-open-invalid-id`, `TC-sri-patch-open-nevent`

### `FR-sri-patch-open-fetch`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-happy`, `TC-sri-patch-open-not-found`, `TC-sri-patch-open-wrong-kind`, `TC-sri-patch-open-bad-diff`, `TC-sri-patch-open-no-relays`, `TC-sri-patch-parser-unit`

### `FR-sri-patch-open-load`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-happy`, `TC-sri-patch-parser-unit`

### `FR-sri-identity-load`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-identity-load-local`, `TC-sri-identity-load-bunker`, `TC-sri-identity-none`

### `FR-sri-bunker-connect`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-connect-happy`, `TC-sri-bunker-connect-fails`

### `FR-sri-event-sign`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-sign`, `TC-sri-comment-publish`

### `FR-sri-bunker-sign-failure`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-sign-failure`

### `FR-sri-event-publish`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-comment-publish`, `TC-sri-publish-relay-failure`

### `FR-sri-relay-settings`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-relay-defaults`, `TC-sri-relay-custom`, `TC-sri-relay-invalid`, `TC-sri-relay-persist`

### `FR-sri-comment-publish-on-submit`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-comment-publish`, `TC-sri-comment-publish-no-identity`

### `FR-sri-reply-to-reply`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-reply-to-reply`

### `FR-sri-identity-indicator`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-identity-load-local`, `TC-sri-identity-load-bunker`, `TC-sri-identity-none`, `TC-sri-bunker-connect-fails`

### `NFR-sri-no-server`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md`

### `NFR-sri-no-git`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md`

### `NFR-sri-platform-restriction`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md`

### `AC-sri-relay-defaults`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-relay-defaults`

### `AC-sri-relay-custom`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-relay-custom`

### `AC-sri-relay-invalid`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-relay-invalid`

### `AC-sri-relay-persist`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-relay-persist`

### `AC-sri-patch-open-happy`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-happy`, `TC-sri-patch-parser-unit`

### `AC-sri-patch-open-nevent`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-nevent`

### `AC-sri-patch-open-invalid-id`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-invalid-id`

### `AC-sri-patch-open-not-found`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-not-found`

### `AC-sri-patch-open-wrong-kind`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-wrong-kind`

### `AC-sri-patch-open-bad-diff`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-bad-diff`

### `AC-sri-patch-open-no-relays`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-patch-open-no-relays`

### `AC-sri-identity-load`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-identity-load-local`, `TC-sri-identity-load-bunker`, `TC-sri-identity-none`

### `AC-sri-bunker-connect`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-connect-happy`, `TC-sri-bunker-connect-fails`

### `AC-sri-bunker-sign`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-sign`

### `AC-sri-bunker-sign-failure`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-bunker-sign-failure`

### `AC-sri-comment-publish`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-comment-publish`, `TC-sri-comment-publish-no-identity`

### `AC-sri-reply-to-reply`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-reply-to-reply`

### `AC-sri-publish-no-dup`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-publish-no-dup`

### `AC-sri-publish-relay-failure`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-publish-relay-failure`

### `AC-sri-patch-open-activates-thread`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-thread-live`, `TC-sri-thread-inline-anchor`

### `FR-sri-pr-open-patches`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-happy`, `TC-sri-pr-open-no-patches`, `TC-sri-pr-open-patch-not-found`, `TC-sri-pr-open-patch-wrong-kind`

### `FR-sri-pr-open-load`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-happy`, `TC-sri-pr-open-metadata`, `TC-sri-pr-open-activates-thread`

### `AC-sri-pr-open-happy`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-happy`

### `AC-sri-pr-open-no-patches`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-no-patches`

### `AC-sri-pr-open-patch-not-found`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-patch-not-found`

### `AC-sri-pr-open-patch-wrong-kind`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-patch-wrong-kind`

### `AC-sri-pr-open-metadata`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-metadata`

### `AC-sri-pr-open-activates-thread`
- **Defined in**: `product/ios/shepherd-review.md`
- **Design**: `design/ios/shepherd-review.md`
- **Engineering**: `engineering/ios/shepherd-review.md`
- **QA**: `qa/ios/shepherd-review.md` -> `TC-sri-pr-open-activates-thread`

<!-- iOS identity platform entries -->

### `FR-id-ios-keychain-storage`
- **Defined in**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md` -> `TC-id-ios-keychain-storage`, `TC-id-ios-no-plaintext-disk`

### `FR-id-ios-screen-is-only-path`
- **Defined in**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md` -> `TC-id-ios-screen-only-path`

### `AC-id-ios-keychain-storage`
- **Defined in**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md` -> `TC-id-ios-keychain-storage`, `TC-id-ios-no-plaintext-disk`

### `AC-id-ios-screen-is-only-path`
- **Defined in**: `product/ios/identity.md`
- **Design**: `design/ios/identity.md`
- **Engineering**: `engineering/ios/identity.md`
- **QA**: `qa/ios/identity.md` -> `TC-id-ios-screen-only-path`
### `FR-pb-default-state`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md` (macOS inline empty state; iOS realizes browse as root view, see `FR-pbi-browse-root`)
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-default-state`

### `FR-pb-watchlist-manage`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-watchlist-add`, `TC-pb-watchlist-invalid`, `TC-pb-watchlist-remove`, `TC-pb-watchlist-duplicate`, `TC-pb-watchlist-persist`; `qa/ios/pr-browse.md` -> `TC-pbi-watchlist-persist`, `TC-pbi-watchlist-invalid`

### `FR-pb-repo-list`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-repo-list`, `TC-pb-repo-list-timeout`, `TC-pb-repo-relays`, `TC-pb-private-relay-auth`; `qa/ios/pr-browse.md` -> `TC-pbi-repo-list`, `TC-pbi-layout-compact`

### `FR-pb-npub-list`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-npub-list`, `TC-pb-npub-invalid`; `qa/ios/pr-browse.md` -> `TC-pbi-npub-list`

### `FR-pb-open-pr`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-open-pr`; `qa/ios/pr-browse.md` -> `TC-pbi-open-pr`

### `NFR-pb-fetch-window`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-repo-list-timeout`; `qa/ios/pr-browse.md` -> `TC-pbi-repo-list`

### `AC-pb-default-state`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-default-state`

### `AC-pb-watchlist-persists`, `AC-pb-watchlist-invalid`, `AC-pb-repo-list`, `AC-pb-npub-list`, `AC-pb-open-pr`
- **Defined in**: `product/pr-browse.md`
### `AC-pb-watchlist-persists`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-watchlist-persist`

### `AC-pb-watchlist-invalid`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-watchlist-invalid`

### `AC-pb-repo-list`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-repo-list`, `TC-pbi-layout-compact`

### `AC-pb-npub-list`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-npub-list`

### `AC-pb-open-pr`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-open-pr`

### `FR-pb-status`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **Engineering**: `engineering/macos/pr-browse.md`, `engineering/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-status-badge`, `TC-pb-status-open-filter`

### `AC-pb-status-badge`
- **Defined in**: `product/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-status-badge`, `TC-pb-status-open-filter`

### `AC-pb-private-relays`
- **Defined in**: `product/pr-browse.md`
- **Design**: `design/macos/pr-browse.md`, `design/ios/pr-browse.md`
- **QA**: `qa/macos/pr-browse.md` -> `TC-pb-repo-relays`, `TC-pb-private-relay-auth`

### `FR-pbi-browse-root`
- **Defined in**: `product/ios/pr-browse.md`
- **Design**: `design/ios/pr-browse.md`
- **Engineering**: `engineering/ios/pr-browse.md`

### `FR-pbi-adaptive`
- **Defined in**: `product/ios/pr-browse.md`
- **Design**: `design/ios/pr-browse.md`
- **Engineering**: `engineering/ios/pr-browse.md`
- **QA**: `qa/ios/pr-browse.md` -> `TC-pbi-layout-compact`

### `FR-pa-comment`
- **Defined in**: `product/pr-actions.md`
- **Design**: `design/macos/pr-actions.md`, `design/ios/pr-actions.md`
- **Engineering**: `engineering/macos/pr-actions.md`, `engineering/ios/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-comment-publish`, `TC-pa-line-ref`, `TC-pa-comment-retry`; `qa/ios/pr-actions.md` -> `TC-pai-comment-sheet`

### `FR-pa-review`
- **Defined in**: `product/pr-actions.md`
- **Design**: `design/macos/pr-actions.md`, `design/ios/pr-actions.md`
- **Engineering**: `engineering/macos/pr-actions.md`, `engineering/ios/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-approval-bind`, `TC-pa-rejection`; `qa/ios/pr-actions.md` -> `TC-pai-verdict-merge`

### `FR-pa-threads`
- **Defined in**: `product/pr-actions.md`
- **Design**: `design/macos/pr-actions.md`, `design/ios/pr-actions.md`
- **Engineering**: `engineering/macos/pr-actions.md`, `engineering/ios/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-live-reply`, `TC-pa-dedupe`; `qa/ios/pr-actions.md` -> `TC-pai-live-reply`

### `FR-pa-merge`
- **Defined in**: `product/pr-actions.md`
- **Design**: `design/macos/pr-actions.md`, `design/ios/pr-actions.md`
- **Engineering**: `engineering/macos/pr-actions.md`, `engineering/ios/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-merge-gate`, `TC-pa-merge-publish`, `TC-pa-stale-approval`; `qa/ios/pr-actions.md` -> `TC-pai-verdict-merge`

### `FR-pa-capabilities`
- **Defined in**: `product/pr-actions.md`
- **Design**: `design/macos/pr-actions.md`, `design/ios/pr-actions.md`
- **Engineering**: `engineering/macos/pr-actions.md`, `engineering/ios/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-capabilities`; `qa/ios/pr-actions.md` -> `TC-pai-capabilities`

### `NFR-pa-publish-window`
- **Defined in**: `product/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-comment-retry`

### `NFR-pa-nostr-only`
- **Defined in**: `product/pr-actions.md`
- **QA**: `qa/macos/pr-actions.md` -> `TC-pa-merge-gate`

### `AC-pa-approval-tip`, `AC-pa-capabilities`, `AC-pa-comment-publishes`, `AC-pa-line-comment`, `AC-pa-live-replies`, `AC-pa-merge-gate`, `AC-pa-merge-publishes`, `AC-pa-stale`
- **Defined in**: `product/pr-actions.md` (covered via the FR/NFR entries above)


### `FR-gfr-source-selection`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-eligibility`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-changeset`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-ai-review`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-neutral-context`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-blind-launch`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-reveal`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-workshop`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-combined-output`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-post-confirm`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-post-back`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfr-post-failure`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `NFR-gfr-mac-scope`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `NFR-gfr-no-new-deps`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `NFR-gfr-single-reviewer`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfrm-blind-mode`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfrm-reveal`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfrm-workshop-view`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `FR-gfrm-review-output`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-eligible-list`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-explicit-status`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-ai-findings-anchored`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-blind-no-leak`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-workshop-resolutions`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-confirm-before-post`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-post-back-lines`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfr-post-failure-reported`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfrm-blind-indicator`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfrm-reveal-on-done`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfrm-workshop-edit`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfrm-undecided-excluded`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `AC-gfrm-output-structure`
- **Defined in**: `product/macos/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`

### `NFR-gfr-single-voice`
- **Defined in**: `product/git-flow-review.md`
- **Design**: `design/macos/git-flow-review.md`
- **Engineering**: `engineering/macos/git-flow-review.md`
- **QA**: `qa/macos/git-flow-review.md`
