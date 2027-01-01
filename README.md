# cnc_tool_bench

Every tool of the PrintNC, shared by camcore (CAM) and the LinuxCNC machine.

`tools.json`: every tool, by name, one per line: `number` (its LinuxCNC tool number, permanent and
unique; M6 asks for the tool by it), `diameter`, `kind` (`flat`, `ball`, `bull` + `corner_radius`,
`vbit` + `v_angle`), `flute_length`, `center_cutting`, `gauge_length` (spindle nose to tip, an
estimate for the collision check) and `cutting` (feeds and speeds per material; a row's `chipload` is the feed per tooth its `feed`
was worked out from, kept for reference: an explicit `feed` always wins in camcore and PathCraft).
Optional cutter keys: `flutes`, `helix` (`up`, `down`, `compression` + `upcut_length`, `straight`).

Descriptive keys (people and the screens only, never the cutter model): `label` (the maker's text on
the box), `purpose` (what it is for), `materials` (list: `hardwood`, `softwood`, `plywood`, `mdf`,
`aluminium`, `steel`, `plastic`, `foam`), `coating` (colour of the cutting part in the tool picture: `silver`,
`gold`, `bronze`, `black`, `blue`, `rainbow`, or a coating name such as `TiN`, `DLC`), `shank_diameter`,
`image`, `notes`. camcore needs mockpa/cam with `tools.INFO_KEYS` to read them.

Add and change tools with `camcore tools add` (question by question), `camcore tools number NAME N`,
`camcore tools remove NAME`, or on the Tool library tab of the camcore desktop app. Each change is
checked before it is committed here.

camcore jobs use it with `"tool_library": "bench:"`; every `camcore check` pulls this repository and
names the commit in the program. The LinuxCNC PC rebuilds `tool.tbl` from it when LinuxCNC starts
and keeps the tool lengths (Z) of unchanged tools. Tool lengths are never stored here.

There is no automatic tool changer yet; tools are changed by hand.

## Tool pictures

QtDragon's TOOL field and the phone app show the tool in the spindle. Its picture is drawn to scale
from `kind`, `diameter`, `flute_length` and `v_angle` (shank: `shank_diameter`, else the diameter
kept between 3.175 and 12 mm), so a new tool has a picture at once. For a photo instead, put the
file into `images/` here (PNG, JPEG or SVG) and name it in the tool: `"image": "images/em6.png"`.
On the LinuxCNC PC: `python3 ~/bin/toolbench.py picture N -o t.svg` and `info N` (camcore's
`toolbench.tool_picture` / `tool_entry`, reading the local clone without a pull).
