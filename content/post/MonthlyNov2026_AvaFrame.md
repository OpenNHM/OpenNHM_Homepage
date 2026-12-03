---
title: "This month in AvaFrame - November 2026 edition"
date: 2026-12-01T00:00:00+01:00
draft: false
author: "Felix"
tags:
  - avaframe
  - monthly

Description: "AvaFrame 2.2 and 2.2.1 released, hydrograph output and
implicit friction stopping for DebrisFrame, a com4FlowPy forest fix, a
cleaner test suite, and the SRPrax report on Zenodo."
---

Welcome to the November 2026 edition of the AvaFrame monthly update:

This month brought two new releases, new com1DFA functionality for
DebrisFrame, a com4FlowPy fix, and a lot of housekeeping in the test
suite. The SRPrax report is also out.

## Releases

**AvaFrame 2.2** ([release notes](https://github.com/OpenNHM/AvaFrame/releases/tag/2.2))
was released on 19 November. Highlights:

- New module `ana6Optimisation` for Morris sensitivity analysis and
  surrogate-based parameter optimisation for com8MoTPSA.
- Optional Numba engine for com4FlowPy, bit-identical results and
  roughly 30-45x faster.
- Spatially variable Voellmy friction for com6RockAvalanche.
- Entrainable deposition in com1DFA, a stopping option for implicit
  friction, and the new output `sfcChangeCum`.
- Time-dependent release from a csv with coordinates, thickness and
  velocity components, no release polygon required.
- Extended ana5 path generation: extension to the deposit front and
  thalweg extension and resampling for general paths.

Some changes are not backward compatible (scarp input attributes,
com8MoTPSA input format, com6RockAvalanche defaults and the com4FlowPy
API), so please check the breaking changes section in the release notes
before upgrading. A big thanks to the five new contributors!

**AvaFrame 2.2.1** ([release notes](https://github.com/OpenNHM/AvaFrame/releases/tag/2.2.1))
followed on 24 November. It is a pure benchmark release: the
`avaHofSnowGlideTest` benchmark was updated to current values.

## Features

**Hydrographs for Debris Flows**

- **PR #1345** ([link](https://github.com/OpenNHM/AvaFrame/pull/1345))
  added `out1Hydrograph`, a module to extract discharge hydrographs at
  user-defined cross sections from debris-flow simulations. It required
  some additional functions in `com1DFA.py` and `debrisFunctions.py`.

**Stopping for Implicit Friction**

- **PR #1343** ([link](https://github.com/OpenNHM/AvaFrame/pull/1343))
  added a stopping option for implicit friction: with `adaptSfcStop = 1`,
  the flow stops once the velocity magnitude drops to 1.2 times the
  minimum velocity. An accumulated surface change output file
  (`sfcChangeCum`) was added as well.

## Bug Fixes

**com4FlowPy Forest Parameters**

- **PR #1348** ([link](https://github.com/OpenNHM/AvaFrame/pull/1348))
  fixed issue #1344 in com4FlowPy. Note that
  `checkInputParameterValues()` now expects an additional `forestParams`
  input if `forestBool` is set. Without forest, the behaviour is
  unchanged.

**Friction Force Test**

- **PR #1352** ([link](https://github.com/OpenNHM/AvaFrame/pull/1352))
  switched the friction force assertion in the `DFAfunctionsCython`
  test to `allclose`, avoiding failures from floating point differences.

## Infrastructure

**Test Suite Warnings**

- **PR #1355** ([link](https://github.com/OpenNHM/AvaFrame/pull/1355))
  removed about 2300 deprecation and pandas warnings from the
  `pytest` run. Only the ones raised inside rasterio remain, as they
  need an upstream fix.

**Standard Test Benchmarks**

- **PR #1353** ([link](https://github.com/OpenNHM/AvaFrame/pull/1353))
  updated the com1DFA standard test benchmarks (mass info and the
  renamed process run time) and stopped the com1DFA runner from picking
  up com4FlowPy benchmarks.

## SRPrax Report

The report of the SRPrax project, the smaller side project on snow
slides, is now available on Zenodo:
[https://zenodo.org/records/24133869](https://zenodo.org/records/24133869).

See you in December!

Felix
