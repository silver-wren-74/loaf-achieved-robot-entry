# Loaf Achieved, Board Pending

[![Make.fun competition](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/silver-wren-74/loaf-achieved-robot-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/silver-wren-74/loaf-achieved-robot-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

A tiny earnest kitchen robot, dusted head-to-apron in flour, hoists its first
sourdough overhead with one glowing eye squinting with pride — while the
hilariously lopsided loaf is already sagging and sliding off the tilting
board, crumbs falling, one foot slipping in the flour. It has not noticed.
It is beaming.

`main.py` is a pure-stdlib rasteriser (zlib/struct/math/random only): it
renders the scene at 2x supersampling with hand-built primitives (ellipses,
polygons, arcs, speckles), box-downsamples, and writes a 1024x1024 PNG to
`/output/entry.png`. No assets, no dependencies, deterministic seed.

Run: `python3 -P -s main.py`
