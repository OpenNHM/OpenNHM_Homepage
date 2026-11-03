---
Title: "This month in DebrisFrame - July 2026 edition"

Date: 2026-08-01T00:00:00+01:00
author: "Paula, Julian"
Draft: false

Tags:
- debrisframe
- monthly

Description: "DebrisFrame monthly update for July 2026: a new input module that creates a time-dependent starting
condition from a hydrograph and a channel cross section."

---

# Monthly Summary: DebrisFrame
--------------

## July 2026

**New input module: hydrograph and cross section**

We are working on a new input module that combines a hydrograph and the topography of a channel cross section to
create a time-dependent starting condition for the c1TIF computation module.

The user defines a line feature shapefile across a debris-flow channel and marks the top of the left and right banks
with a point feature shapefile (levee points) in a GIS software (e.g. QGIS). The module then:

- reads the elevation data of the underlying DEM raster along the cross-section line, generating a topographic cross
  section of the channel,
- computes the corresponding flow areas of the cross section for different flow thicknesses, resulting in a
  flow thickness - flow area relationship (rating curve),
- determines the flow velocity for a given discharge (hydrograph) using an empirical approach, and computes the
  corresponding flow thickness.

The result is a CSV file containing the flow thicknesses, the flow velocities in flow direction and the coordinates of
the corresponding elevation raster cells for every time step. This file is used as the initial condition when running
simulations with the com1DFA module in time-dependent release mode.

Paula, Julian
