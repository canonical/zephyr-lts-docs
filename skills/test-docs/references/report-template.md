# Tutorial test report

**Commit:** `<git rev-parse --short HEAD>` on `<branch>`
**Versions:** `DOC_VERSION=<…>`, `SOURCE_TAG=<…>` (from `docs/versions.env`)
**VM:** `ubuntu:<release>`, LXD `<version>`

## Summary

| Tutorial | Section | Result |
|---|---|---|
| get-started-with-workshop | <section heading> | pass · fail · untested |
| workshop-flash-hardware | <section heading> | pass · fail · untested |

## Findings

Blocking findings first: the ones that stop a new user from finishing.

### <n>. <short symptom>

- **Where:** `docs/tutorials/<page>.rst:<line>`
- **Command:** `<command as rendered>`
- **Docs say:** <documented output or behavior>
- **Actually:** <real output, trimmed to what matters>
- **Severity:** blocking · wrong output · cosmetic
- **Proposed fix:** <the docs change, or "needs investigation">

## Adapted steps

| Step | Why | What ran instead |
|---|---|---|
| `newgrp lxd` | interactive | new login shell |

## Untested steps

| Step | Why |
|---|---|
| `west flash` | no hardware; QEMU samples ran instead |
