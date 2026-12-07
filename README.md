# cnc_tool_bench

Every tool of the PrintNC, shared by camcore (CAM) and the LinuxCNC machine.

- `tools.json`: every tool, by name: `diameter`, `kind` (`flat`, `ball`, `bull` + `corner_radius`,
  `vbit` + `v_angle`), `flute_length`, `center_cutting`, `gauge_length` (spindle nose to tip, an
  estimate for the collision check) and `cutting` (feeds and speeds per material). No `number`.
- `rack.json`: what is in the tool changer, `{"pockets": 6, "rack": {"1": "em3", ...}}`. The pocket is
  the LinuxCNC tool number. Load a tool = add it here; unload = remove its line.

camcore jobs use it with `"tool_library": "bench:"`; every `camcore check` pulls this repository and
names the commit in the program. The LinuxCNC PC rebuilds `tool.tbl` from `rack.json` when LinuxCNC
starts and keeps the tool lengths it measured. Tool lengths are never stored here.

The values are cautious starting points for 2-flute carbide, not measured data.
