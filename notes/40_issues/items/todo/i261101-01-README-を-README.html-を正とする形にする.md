---
schema: 1
id: i261101-01
title: README を README.html を正とする形にする
group: 課題
created: 2026-11-01
---

共通ルールでは、README は `README.html` を正とし、`README.md` は html2md で生成する。このリポジトリには `README.html` が無く、`README.md` を直接書いている。

2026-11-01 に確認。root の `README.md` の本文は、同日に実際のフォルダ構成に合わせて直した（`README.html` 化はしていない）。判断が要る点: このリポジトリの配信は `docs/` だけなので、root の `README.html` は公開されない。html2md の対象に root の README を足し、`status.html` の除外（ローカルルール「html2md では status を除外する」）と両立させる必要がある。

## やること
- [未] root の README.html を正にして、README.md を html2md で生成する
