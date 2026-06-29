# 12 Postprocess and QC Summary

asset: crystal golem boss
action: idle
rows/cols: 3x3
source: ../11-layout-guide/outputs/crystal-golem-boss-idle-3x3/with-guide/raw-magenta.png
processed_at: 2026-06-29

## Process Settings

target: creature
mode: idle
align: bottom
shared_scale: true
component_mode: largest
component_padding: 12
edge_touch_margin: 4
duration: 160

## QC Result

edge_touch_frames: [[0, 2]]

The processed metadata reports an edge touch on row 0, column 2. This means the first row, third frame is too close to the cell edge under strict QC. The sheet is visually usable for learning, but a production pass should regenerate or revise the raw sheet with more left-side margin.

## Decision

needs_regeneration: yes for strict production QC
learning_status: complete

Reason: the exercise demonstrates how `pipeline-meta.json` catches a layout issue that is easy to miss by looking only at whether the art looks good.
