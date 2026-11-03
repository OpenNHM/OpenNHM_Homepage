---
Title: "This month in DebrisFrame - August and September 2026 edition"

Date: 2026-10-01T00:00:00+01:00
author: "Paula, Julian"
Draft: false

Tags:
- debrisframe
- monthly

Description: "DebrisFrame monthly update for August and September 2026: in2TopoHyd module, QGIS plugin, rheological
models, and DFHM9 conference."

---

# Monthly Summary: DebrisFrame
--------------

## August and September 2026

**in2TopoHyd module**

In the last two months the focus of our work was on developing the `in2TopoHyd` module, which combines a hydrograph
and a cross-section topography in order to define a time-dependent starting condition (see July 2026).

PR #90 (https://github.com/OpenNHM/DebrisFrame/pull/90) released a first version of the `in2TopoHyd` module, which
allows the user to use a debris-flow hydrograph as a starting condition. The module is continuously being tested and
is still under development. New advancements will be announced.

More detailed information about the module can be found in the online documentation
(https://docs.debrisframe.org/en/latest/moduleIn2TopoHyd.html).

**OpenNHM QGIS Connector**

The OpenNHM QGIS plugin already allows users to run DebrisFrame modules directly (see the online documentation:
https://docs.debrisframe.org/en/latest/installation.html#from-qgis).

**Rheological models**

Test simulations have shown that, when using the rheological models
(https://docs.avaframe.org/en/latest/theoryCom1DFA.html#rheological-models) for the friction formulation, especially
the Bingham model, very high flow velocities are reached on artificial and natural topographies. From experience,
velocities of 50-80 m/s are unrealistically high, which needs further investigation.

**Conferences**

In June 2027 the 9th International Conference on Debris Flow Hazard Mitigation (https://dfhm9.org/) will take place
in Daejeon, South Korea. We submitted an extended abstract to present the DebrisFrame project to a broader scientific
audience.

Paula, Julian
