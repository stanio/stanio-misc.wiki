# mousegen – create mouse cursors from SVG sources

Yet another mouse cursor generator...

```
USAGE: mousegen [<project-path>] [OPTIONS]

OPTIONS:
	[--source <svg-dir>]... [--name <theme-name>]... [--build-dir <dir>]
	[--animations <animations.json>]
	[--color-map <colors.json>] [--color <color>]...
	[--windows-cursors[=<win-names.json>]]
	[--linux-cursors[=<x11-names.json>]]
	[--all-cursors]
	[--pointer-shadow] [--no-shadow-also]
	[--base-stroke-width <width>] [--stroke-width=<width>[:<name>]]...
	[--min-stroke-width <width>] [--expand-fill[=<limit>]]
	[--thin-stroke] [--default-stroke-also]
	[--all-variants]
	[-s <size-scheme>]...
	[-r <target-size>]...
	[-t <theme-filter>]...
	[-f <cursor-filter>]...
```