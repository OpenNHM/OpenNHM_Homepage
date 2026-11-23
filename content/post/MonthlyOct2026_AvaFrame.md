---
title: "This month in AvaFrame - October 2026 edition"
date: 2026-11-01T00:00:00+01:00
draft: false
author: "Felix"
tags:
  - avaframe
  - monthly

Description: "A com4FlowPy distance fix, a CI update, and two AvaFrame talks
at the 5th WLV Lawinen-Workshop."
---

Welcome to the October 2026 edition of the AvaFrame monthly update:

A quiet month on the code side: one bug fix for FlowPy and one update to
the release workflow. More happened at the 5th WLV Lawinen-Workshop on
13 October 2026, where two talks were relevant for AvaFrame.

## Bug Fixes

**FlowPy 3D Distance**

- **PR #1342** ([link](https://github.com/OpenNHM/AvaFrame/pull/1342))
  fixed the 3D minimum-distance calculation in com4FlowPy
  (`Cell.calcDistMin` with `calc3D=True`). The x-component was dropped
  and the y-component used twice, giving incorrect distances.

## Infrastructure

**PyPi Workflow**

- **PR #1340** ([link](https://github.com/OpenNHM/AvaFrame/pull/1340))
  replaced the pinned macOS versions in the PyPi workflow matrix with
  `macos-latest`, as GitHub is deprecating the pinned runners.

## 5. WLV Lawinen-Workshop

On 13 October 2026 the 5. WLV Lawinen-Workshop took place. Two talks were
related to AvaFrame:

- **Übersicht AvaFrame mit den neuen Modulen** (Oesterle)
- **Proj. SRPrax - eine einfache Abschätzung von Schneerutschen für GZP**
  (Huber)

## SRPrax

The SRPrax project, a smaller side project related to snow slides, was
finished this month. The report is expected soon on Zenodo and on this
homepage.

See you in November!

Felix
