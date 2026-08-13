---
name: fluent-ascii-postprocessing
description: Use when post-processing CFD results exported as ASCII node data (Fluent "Export > Solution Data" with Location=Node, space-delimited x/y/z + scalar fields, one file per time step) — e.g. generating filled contour plots, time-step animations, TIFF frames, MP4 videos, or dimensionless/normalized fields in MATLAB.
---

# Fluent ASCII Post-Processing

## Overview
Turn Fluent-exported ASCII node files into CFD-software-style visuals — filled contours, time animations, TIFF frames, MP4 videos — and dimensionless fields. Core technique: `scatteredInterpolant` on a slice plane + `contourf`, with one interpolation object reused across time steps (the mesh is identical each step).

## Data Format
Space-delimited, one header row, 11 columns (Fluent node export):
`nodenumber  x  y  z  pressure  absolute-pressure  total-pressure  velocity-magnitude  x-velocity  y-velocity  z-velocity`

| Col | Field | | Col | Field |
|---|---|---|---|---|
| 1 | node number | | 7 | total-pressure |
| 2–4 | x, y, z | | 8 | velocity-magnitude |
| 5 | pressure | | 9–11 | x/y/z-velocity |
| 6 | absolute-pressure | | | |

Read with `importdata` (NOT `csvread` / comma `textscan` — the file is space-delimited). It returns `.data` (numeric matrix) and `.colheaders` (1×11 cell).

## Workflow
1. Enumerate + sort time-step files by `regexp` on the trailing number.
2. Confirm the mesh is identical across files (compare first vs last coords). If identical, build the interpolant once and only update `.Values`.
3. Visualize the geometry *before* slicing — print an ASCII occupancy map (`histcounts2`) or `scatter3`. You can't always view images (headless MCP, unsupported-image reads), and an ASCII map reveals holes/obstacles and mesh coarseness.
4. Pick a slice plane as the mode of a coordinate (`mode(round(z,3))`), extract nodes near it.
5. Deduplicate (x,y) with `unique` + `accumarray` — `scatteredInterpolant` errors on duplicate points.
6. Interpolate onto a grid → `contourf` with fixed colorbar → animate.

## Core Pattern
```matlab
d = importdata(f); d = d.data;              % read one time step
X = d(:,2); Y = d(:,3); Z = d(:,4); vm = d(:,8);
sel = abs(Z - mode(round(Z,3))) < 0.001;   % slice plane
[xyU, ~, ic] = unique([X(sel) Y(sel)], 'rows');   % dedup (x,y)
F = scatteredInterpolant(xyU(:,1), xyU(:,2), zeros(size(xyU,1),1), 'natural','none');
[Xg,Yg] = meshgrid(linspace(min(X(sel)),max(X(sel)),400), ...
                   linspace(min(Y(sel)),max(Y(sel)),140));
F.Values = accumarray(ic, vm(sel), [], @mean);    % update per time step
contourf(Xg, Yg, F(Xg,Yg), 40, 'LineStyle','none'); caxis(clim); colorbar;
```
Animate: `getframe(gcf)` → `VideoWriter('...mp4','MPEG-4')` + `imwrite(frame.cdata, '...tif')`.

## Color Limits
Use percentile clipping (`prctile(v, [0.5 99.5])`) over all time steps, not min/max — cavitation / initialization outliers (pressure can reach −1e10) otherwise flatten the whole colorbar.

## Normalization (dimensionless CFD)
- Coordinates: `x*=(x−x_inlet)/H`, `y*=(y−y_bottom)/H` (H = channel height).
- Velocity: divide by `U_ref` = steady-state maximum velocity, taken from the **final** time step (not a truncated test list).
- Pressure: `Cp = (p − p_ref)/(0.5·ρ·U_ref²)` with `ρ` and `p_ref` as configurable parameters.

## Common Mistakes
- `csvread` on space-delimited data → wrong parse. Use `importdata`.
- Duplicate (x,y) points → `scatteredInterpolant` "data point locations should equal values" error. Dedup with `unique`/`accumarray`.
- Reference velocity read from a test-truncated file list → wrong `U_ref`. Read the true final time step before any truncation.
- min/max colorbar with outliers → flat plot. Use percentiles.
- Heavy render loops in a visible MATLAB session can hang the engine (graphics memory). Prefer `matlab -batch "run('...m')"` for full runs.

## When NOT to Use
- Cell-center data or element connectivity available → use `patch`/mesh rendering, not scattered interpolation.
- Need vectors/streamlines → add `quiver`/`streamslice` on the velocity columns instead of (or over) contours.
