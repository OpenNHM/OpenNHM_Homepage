---
Title: "This month in DebrisFrame - October and November 2026 edition"

Date: 2026-12-01T00:00:00+01:00
author: "Paula, Julian"
Draft: false

Tags:
- debrisframe
- monthly

Description: "DebrisFrame monthly update for October and November 2026: project meeting, discharge hydrograph output,
c2TopRunDF module, consistent file naming in in2TopoHyd, glossary, and QGIS connector."

---

# Monthly Summary: DebrisFrame
--------------

## October and November 2026

Welcome to the November/October 2026 edition of the DebrisFrame monthly update! These were productive months with four merged
pull requests, bringing a major new output module, a new semi-empirical simulation tool, improved file naming, and a
documentation glossary.

**Project meeting**

In October we held a meeting with all project partners to define the objectives for the upcoming project phase,
identify the most important simulation results, and discuss the processes that need to be implemented.

**Discharge hydrograph output**

PR #117 (https://github.com/OpenNHM/DebrisFrame/pull/117) added the new `out1Hydrograph` module, which extracts
discharge hydrographs at user-defined cross sections from debris-flow simulations performed with `c1TIF`. The flow
discharge is computed from the simulated flow thickness and velocity fields at each cross section. Results are saved
as time-dependent discharge tables and visualised together with the cumulative flow volume. This work is closely
connected to the hydrograph output additions in AvaFrame (PR #1345, https://github.com/OpenNHM/AvaFrame/pull/1345).

**New computation module: c2TopRunDF**

PR #52 (https://github.com/OpenNHM/DebrisFrame/pull/52) added the new `c2TopRunDF` module, which integrates the
pyTopRunDF (https://github.com/schidli/pyTopRunDF) simulation tool into DebrisFrame via a git submodule. The module
executes pyTopRunDF directly from the original repository, with minimal modifications to `TopRunDF.py` to align it with
DebrisFrame conventions:

- inputs and the DEM are read from `avalanchedir/Inputs` as defined in `debrisframe.ini`,
- outputs are written to `avalanchedir/Outputs`,
- simulation parameters are controlled through a `c2TopRunDFCfg.ini` configuration file instead of a JSON file.

Documentation is available at https://docs.debrisframe.org/en/latest/installation.html.

**Consistent file naming in in2TopoHyd**

PR #124 (https://github.com/OpenNHM/DebrisFrame/pull/124): output files from `in2TopoHyd`, including simulation
results, cross-section plots, rating curves, and `crossSection.csv`, are now named after the input cross-section
shapefile. This makes it straightforward to match outputs to their cross section.

**Documentation glossary**

PR #114 (https://github.com/OpenNHM/DebrisFrame/pull/114) added a glossary page to the DebrisFrame documentation. It
consolidates key terms used across the project.

**OpenNHM QGIS Connector**

With PR #3 (https://github.com/OpenNHM/OpenNHMQGisConnector/pull/3), DebrisFrame's computational modules are now
accessible directly from the OpenNHM QGIS Connector (https://github.com/OpenNHM/OpenNHMQGisConnector) plugin. The PR
adds `in2DFHyd`, `c1TIF` and `c2TopRunDF` as QGIS processing algorithms, so users can run debris-flow simulations
within QGIS.

Paula, Julian
