# Seametric roadmap

Seametric aims for functional parity with **Audaces Moldes** and **Lectra
Modaris** across professional patternmaking workflows. The goal covers 2D
drafting and editing, parametric relationships, grading, industrial preparation,
and 3D fitting. Seametric will implement these workflows with its own code,
interface, and sample patterns. [Audaces Moldes](https://audaces.com/pt-br/solucoes/moldes) ·
[Lectra Modaris](https://www.lectra.com/en/fashion/products/modaris) ·
[Audaces 3D](https://audaces.com/pt-br/solucoes/3d)

Agents will use **Model Context Protocol (MCP)** tools to build and revise native
Seametric documents. A patternmaker can provide a garment brief, measurements,
and intended ease, review the draft in the desktop editor, and adjust a curve,
dart, or fit point directly. The target is for the agent to carry out the bulk of
drafting and verification, leaving focused edits and final approval to the
patternmaker.

## Current milestone · 0.1 geometry prototype

The desktop opens a sample skirt panel with straight edges and a cubic Bézier
curve. It supports point and handle editing in millimeters, edge measurements,
undo and redo, and validated JSON save and load. The Rust core represents
geometry independently of the viewport and applies edits through typed commands.
The milestones below describe planned work.

## A shared engine for the desktop and MCP

The desktop and a local MCP server will use the Rust core for geometry and
validation. Both will route edits through `PatternCommand` and
`Document::apply`. The first server will run as a local subprocess over
`stdio`, which lets an external MCP client drive the same operations available
in the editor. [MCP tools specification](https://modelcontextprotocol.io/specification/latest/server/tools) ·
[MCP transports](https://modelcontextprotocol.io/specification/latest/basic/transports)

- **Inspect and measure.** Read pieces, edges, parameters, and size data using
  stable IDs. Query lengths and seam differences in millimeters. Return
  validation findings with the affected geometry so the agent can act on them.
- **Draft and revise.** Create and transform pieces, then preview and validate
  a batch of edits on a draft. Structured inputs and results give agents the
  document revision, updated IDs, and reasons for rejected operations.
- **Hand off to the desktop.** Open the editable draft to review and fine-tune
  the result. Check the document revision to protect intervening manual edits,
  then apply accepted changes as one undoable edit.
- **Prepare outputs.** Expose grading, fit checks, and export operations through
  MCP as those workflows ship. Run deterministic fixtures through both entry
  points to verify equivalent results.

## Planned milestones

### 0.2 · Pattern authoring in the desktop and through MCP

Create pieces from points, lines, and curves. Define closed contours and pair
seam edges. Deliver the first end-to-end workflow with an original two-piece
skirt. An agent drafts it from measurements and ease, verifies the joining
seams, and produces an editable file. A patternmaker adjusts a curve in the
desktop, sees the seam comparison update, and saves the result.

### 0.3 · Professional drafting and industrial preparation

Add construction lines, snapping, offsets, curve blending, mirroring, splitting,
and joining. Support darts, pleats, cut lines, per-edge seam and hem allowances,
notches, drill marks, grainlines, labels, cut quantities, and material
assignments. Walk paired seams across multiple edges and compare notches and
intended ease. Export the checked pattern as a tiled 1:1 PDF with a calibration
square.

### 0.4 · Parametric patterns and reusable blocks

Build a library of editable blocks and style variants with measurement tables,
formulas, constraints, and linked pieces. Derive facings, linings, and
interfacings from the primary pieces. A measurement change should update the
affected contours and dependent pieces, regenerate cutting lines, and report
any constraints that need attention.

### 0.5 · Size grading and pattern exchange

Define size ranges, grade rules for individual points, size-specific corrections,
and overlays for comparing sizes. Validate seam lengths and notch placement
across the grade. Digitize paper patterns from calibrated scans and support
import and export through documented apparel DXF profiles. Use round-trip
fixtures to verify units, contours, piece labels, and supported production marks.

### 0.6 · 2D and 3D fitting

Assemble 2D pieces along paired seam lines on a digital avatar. Simulate drape
with fabric properties and evaluate fit across sizes. Carry supported fitting
adjustments back to the editable 2D pattern and recheck the affected seams and
production geometry. [Lectra Modaris 3D](https://www.lectra.com/en/fashion/products/modaris) ·
[Audaces 3D](https://audaces.com/pt-br/solucoes/3d)

### 0.7 · Fabric layout and cutting preparation

Support manual and automatic marker making, with fabric width, grain direction,
rotation, mirroring, spacing, and size quantities as constraints. Compare fabric
utilization and export cutting and plotting layouts for supported workflows.
[Audaces Encaixe](https://audaces.com/pt-br/solucoes/encaixe)

## Measuring progress toward parity

Maintain a public capability matrix that links each reference workflow to a
Seametric milestone and a working example. Start with a skirt, then add fixtures
for a bodice with a set-in sleeve and a pair of trousers. For each garment,
publish the input brief, editable output, geometry checks, and a short
walkthrough. Record the number of manual geometry edits, the time spent
reviewing the draft, and the corrections found in a sewn sample. These
measurements will show which workflows are ready for agent-assisted drafting and
where the tools need more work.
