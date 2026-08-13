# fluent-ascii-postprocessing

A [Claude Code](https://claude.ai/code) skill for post-processing CFD results exported from **Ansys Fluent** as ASCII node data — generate filled contour plots, time-step animations, TIFF frames, MP4 videos, and dimensionless/normalized fields, all in **MATLAB**.

Fills a gap: existing CFD skills target *solver control* (PyAnsys/PyFluent) or general data-viz. This one targets the common "Fluent → ASCII export → MATLAB post-processing" workflow.

## What it covers

- Reading Fluent ASCII node exports (`File > Export > Solution Data`, Location = Node) with `importdata`
- 11-column format: `nodenumber x y z pressure absolute-pressure total-pressure velocity-magnitude x-velocity y-velocity z-velocity`
- Slicing the domain onto a plane and rendering smooth filled contours (`scatteredInterpolant` + `contourf`)
- Animating across time steps → TIFF frames + MP4 video
- Dimensionless normalization: `x/H`, `u/U_ref`, pressure coefficient `Cp`
- Gotchas: duplicate (x,y) node dedup, percentile color limits against cavitation outliers, headless `matlab -batch` runs

## Install

### Option A — `npx skills` (recommended)

```bash
npx skills add https://github.com/agape-ZL/fluent-ascii-postprocessing
```

### Option B — Claude Code plugin marketplace

```bash
claude plugin marketplace add https://github.com/agape-ZL/fluent-ascii-postprocessing
claude plugin install fluent-ascii-postprocessing@agape-ZL
```

### Option C — manual

```bash
mkdir -p ~/.claude/skills/fluent-ascii-postprocessing
cp SKILL.md ~/.claude/skills/fluent-ascii-postprocessing/
```

## Usage

Say something like:

> 读取 `D:\cases\90+matlab` 里 Fluent 导出的 ASCII 节点数据，做 CFD 后处理：每个时间步画速度大小和压力的等高线，导出 TIFF 和 MP4 动画，并做无量纲化。

The skill walks through geometry inspection (ASCII occupancy map), slice selection, interpolation, animation, and normalization.

## Notes

- No solver license needed — post-processing only, on already-exported data.
- Reference velocity `U_ref`, density `ρ`, and reference pressure `p_ref` are configurable per case.
