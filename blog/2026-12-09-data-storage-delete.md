---
title: Data Storage Delete Option
date: 2026-12-09
tags: [docs, yaml]
---

A bot can now clear a follow-up record with a single Delete Data node.

<!-- truncate -->

## Added

- **`ignoreNotFound`** — Set it to `true` to follow `on_complete` with `{ "deleted": false }` when the record is missing or expired. [Delete Data](/docs/YAML/Types/Func/Data%20Storage/Delete%20Data)
