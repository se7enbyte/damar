# damar

See what fills your disk, and what you can take back. Written in [Blood](https://github.com/anomalyco/blood).

![damar in a terminal](assets/terminal.png)

```sh
damar [PATH]         # biggest folders and files
damar junk [PATH]    # folders your tools can rebuild: node_modules, target, .venv ...
damar dupes [PATH]   # files with identical content
```

Add `--json` for scripts, `-n` for more rows. damar only reads; it never deletes anything.

## Build

Needs Blood 0.0.30 and Clang 16+.

```sh
git clone https://github.com/se7enbyte/damar && cd damar
blood build -o ./damar
```

Sizes are file lengths, so sparse files and btrfs/XFS reflink copies can take less space than shown.

*Damar* is Turkish for "vein". [MIT](LICENSE)
