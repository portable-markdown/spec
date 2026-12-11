# Portable Markdown

Portable Markdown (PMD) is a document format. A PMD file is one UTF-8 text file that holds a document's content, styles, assets, page layout and signature. A program reads its structure directly, with no extraction step, and a person can read the raw text.

This repository holds the specification of the format. It is a draft: anything here may change before 1.0.

## What is here

| Path | What it is |
|:--|:--|
| [`SPEC.md`](SPEC.md) | The container and the body: the sections of a file, the Markdown that the body is written in, forms, comments and tables. PMD 0.1. |
| [`LAYOUT.md`](LAYOUT.md) | The style section, the rules that turn a body and its style into pages, and the layout section that records the result. Proposed for PMD 0.2. |
| [`samples/`](samples) | Documents written in the format: an article, a report, an invoice, a form, and the smallest valid file. |
| [`samples/invalid/`](samples/invalid) | Files that are not valid PMD. Each is named after the error that a checker must report for it. |

## Implementations

The reference implementation is [`pmd-rs`](https://github.com/portable-markdown/pmd-rs).

## Licence

MIT. See [`LICENSE`](LICENSE).
