---
draft: false
publishDate: 2026-11-23
author: Felix
subtitle: ""
title: OpenNHM QGIS Connector Version 2.0
tags:
  - qgis
  - connector
  - avaframe
  - debrisframe
  - version
  - release
categories:
  - whatever
description: "OpenNHM QGIS Connector 2.0: DebrisFrame support, spatial Voellmy input for com6RockAvalanche, and a
required AvaFrame update"
---

**We released [OpenNHM QGIS Connector Version 2.0 (full changelog)](https://github.com/OpenNHM/OpenNHMQGisConnector/releases/tag/2.0)**

This release adds DebrisFrame support and changes the com6 Rock Avalanche inputs. A patch release,
[2.0.1](https://github.com/OpenNHM/OpenNHMQGisConnector/releases/tag/2.0.1), followed shortly after and addresses the
issues found by the plugins.qgis.org security scan. Thanks to Paula for her first contribution!

**Important: AvaFrame update required.** Version 2.0 needs AvaFrame 2.2 or newer. After updating the plugin, run
*UpdateAvaFrame* in the Admin group of the Processing toolbox. Without it, the new com6 Rock Avalanche tool will not
work.

**Key changes:**

- **DebrisFrame tools:** *Install DebrisFrame* (Admin group) installs DebrisFrame and checks the AvaFrame version.
  *Get DebrisFrame default ini* extracts the default configuration files. DebrisFrame tools are only registered when
  the module is available.

- **In2TopoHyd:** Computes debris flow initial conditions from a DEM, release lines, levee points and a hydrograph.

- **c1TIF and c2TopRunDF:** Run the respective DebrisFrame modules. For c1TIF the release layer is optional if a csv
  defines the release geometry, and points are accepted as release locations. c2TopRunDF validates the release points.

**Breaking change:**

- **com6 Rock Avalanche:** The `RES` (resistance layer) input is replaced by `SPATIAL_VOELLMY`, a polygon layer with
  spatial Voellmy (mu/xi) parameters, and the simulation now runs with `--friction_calibration`. Existing models that
  use the resistance layer must be switched to the Voellmy layer.

Felix
