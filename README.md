# Chunk Generator V1

A desktop tool that exports chunks from a Minecraft Java Edition world and pastes
them into another world. It is written in pure Java 17 with the standard Swing
library only. There is no JavaFX, no Maven or Gradle and no external NBT library.

The user interface looks like an old Windows 98/XP system utility: gray panels,
titled borders, plain buttons and the classic Swing Metal look and feel.

## Features

- **Source and destination worlds**: select a world folder with `region/*.mca`
  (and optional `level.dat`) as source, and a world folder as destination.
- **Scope selection**:
  - *Entire World* scans all `.mca` files in the `region` folder, detects every
    existing chunk and skips empty slots. No coordinates are needed. The Nether
    (`DIM-1`) and the End (`DIM1`) can be included with checkboxes.
  - *Selected Area (X/Z)* takes `Min X`, `Max X`, `Min Z` and `Max Z` limits, in
    chunks or in blocks.
- **Export formats**:
  - **World Pack (`.mcworldpack`)**: a custom GZIP compressed binary format. It
    stores every selected chunk with its dimension, X/Z coordinates, raw NBT
    payload, per-chunk DataVersion and pack metadata.
  - **Sponge Schematic (`.schem`)**: version 2 and version 3 (GZIP compressed NBT)
    for small areas. The tool warns clearly before an entire world or a large
    area is exported into one schematic, because of RAM use and format limits.
- **Minecraft 1.8 to 1.21.11**:
  - DataVersion is detected from `level.dat`, or selected manually.
  - A validation layer warns about, and by default blocks, mixing legacy chunks
    (1.8 - 1.12.2) with modern chunks (1.13+). An explicit checkbox
    *Allow mixed formats* overrides the block.
- **Seed management**: *Keep world seed*, *Custom seed (long)* or *Random seed*.
- **Paste** into the destination world in two modes: *Fill empty/missing chunks
  only* or *Overwrite existing chunks*.
- **Automatic backup**: before any file is changed, a folder
  `<world>_backup_<timestamp>` is created next to the destination world.
- **External pre-generation**: optionally runs an external program (a local
  server, a CLI generator, a script) before the chunks are pasted. See
  [External pre-generation command](#external-pre-generation-command).
- **Responsive window**: all `.mca` work runs in a `SwingWorker` background job
  with a progress bar, a log console and a *Cancel* button.

## Requirements

- Java 17 or newer. A JDK is needed to build, a JRE is enough to run a jar.
- Windows, Linux or macOS with a graphical desktop.

## Build and run

### 1. Compile

From the project folder, on Linux, macOS or Git Bash:

```bash
javac -d out $(find src -name "*.java")
```

On Windows `cmd.exe`:

```bat
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt
```

### 2. Run

```bash
java -cp out Main
```

### 3. Optional: build a runnable jar

```bash
jar --create --file ChunkGeneratorV1.jar --main-class Main -C out .
java -jar ChunkGeneratorV1.jar
```

## How to use

1. **Source**: click *Browse World...* and select a world folder (the folder that
   contains `region/` and `level.dat`). To paste an earlier export, click
   *Browse Pack...* and select a `.mcworldpack` file instead.
2. **Destination**: click *Browse World...* and select the target world folder.
   The destination must contain a `level.dat`.
3. **Scope**: keep *Entire World*, or choose *Selected Area (X/Z)* and enter the
   limits. Tick *Include Nether (DIM-1)* and/or *Include End (DIM1)* if needed.
4. **Export format and version**: choose the format. Keep *Auto-detect from
   level.dat* unless the source has no `level.dat` or the detected version is
   wrong, then pick the version manually.
5. **Export...**: choose the output file. The log shows the result.
6. **Paste into Destination**: set the paste mode and seed option. Close
   Minecraft first. Confirm the dialog. The tool makes the backup, changes the
   seed if requested, runs the optional pre-generation command and writes the
   chunks.

### Export a world pack

Choose *World Pack (.mcworldpack)* and click *Export...*. The default file name
is `<world>_<timestamp>.mcworldpack`. The pack can be pasted into any world of
the same version group.

### Export a Sponge schematic

Choose *Sponge Schematic (.schem)* and pick *Schematic v2* or *Schematic v3*,
then click *Export...*.

- For *Entire World*, a warning dialog explains that a single schematic has to
  hold all blocks in memory and is limited to 32767 blocks per side and
  64,000,000 blocks in total. Large worlds fail or need a lot of RAM. Use the
  world pack format for whole worlds.
- For *Selected Area*, the tool estimates the volume and warns above 8,000,000
  blocks. It refuses areas above the hard limit.
- The schematic covers the full chunk rectangle of the selected chunks. Its
  Y range is the range of the block sections that are present in the chunks.
- Block entities are exported. Biomes and entities are not exported.
- For legacy sources (1.8 - 1.12.2), block states are converted to flattened
  1.13 names (for example `minecraft:log[variant=oak]` becomes
  `minecraft:oak_log`) and the schematic `DataVersion` is written as 1519
  (1.13). Common blocks are converted; unusual blocks are copied unchanged and
  listed in the log.

### Paste into a destination world

- *Fill empty/missing chunks only*: a chunk is written only if the destination
  region has no chunk in that slot. Existing terrain stays untouched.
- *Overwrite existing chunks*: existing chunks in the destination are replaced.
- The chunk NBT is copied as it is. The tool keeps the chunk coordinates and
  the DataVersion of each chunk, so Minecraft can apply its own data fixers when
  it loads the chunk.
- Chunks larger than 255 sectors are stored in an external `c.<x>.<z>.mcc`
  file, the same way the game does it.

### Seed management

The seed option applies when you paste into the destination world:

- *Keep world seed*: `level.dat` is not touched.
- *Custom seed (long)*: `Data.Seed` in `level.dat` is set to the number in the
  seed field.
- *Random seed*: a random 64-bit number is generated and written.

Only `level.dat` is edited. The seed controls terrain generation for chunks
that do not exist yet. Existing or newly pasted chunks keep their terrain.

### External pre-generation command

Pure Java without the Minecraft engine cannot generate 1:1 terrain. This tool
does not claim to. It handles `level.dat`, chunk export/import and backups. If
you need missing chunks around a pasted area to be generated by Minecraft or by
a generator tool, enter an optional command that runs before the chunks are
pasted:

```
java -Xmx2G -jar server.jar nogui --world "{world}"
```

- The command is split on spaces. Double quotes group words and are removed.
  Put `"{world}"` in quotes when the path may contain spaces.
- The program starts in the destination world folder.
- Output lines go to the log console with the prefix `[pregen]`.
- A non-zero exit code stops the paste. Chunks are then not written.
- *Cancel* stops the program.

Placeholders:

| Placeholder | Value |
| --- | --- |
| `{world}` | absolute path of the destination world folder |
| `{seed}` | seed that is active for this paste (old, custom or random) |
| `{minX}`, `{maxX}`, `{minZ}`, `{maxZ}` | chunk bounds of the chunks to paste |
| `{minBlockX}`, `{maxBlockX}`, `{minBlockZ}`, `{maxBlockZ}` | the same bounds in block coordinates |

## Version support

| Group | Chunk format | Block state packing | Notes |
| --- | --- | --- | --- |
| 1.8 - 1.12.2 | `Level` compound, `Sections` | tight packing, palette names are pre-flattening | 1.8 has no DataVersion |
| 1.13 - 1.17.1 | `Level` compound, `Sections` | tight packing (1.13 - 1.15), non-crossing from 1.16 | flattened block names |
| 1.18 - 1.20.6 | root `sections`, `block_states` | non-crossing | sections from Y -4 to 19 |
| 1.21 - 1.21.11 | root `sections`, `block_states` | non-crossing | same layout as 1.18+ |

The tool contains the release DataVersion table from 1.8 to 1.21.11
(1.21.11 = 4671). Newer DataVersions are treated as 1.21+.

Format checks when pasting:

- Legacy source (1.8 - 1.12.2) into a 1.13+ destination, or the other way
  around: **blocked** with an error. Tick *Allow mixed formats* to continue.
- Source and destination in the same legacy/modern group but with a different
  chunk layout (for example 1.17.1 into 1.18): warning.
- Source newer than the destination: warning (Minecraft does not downgrade).
- Source without DataVersion: warning that the legacy format is assumed.

## File formats

### World Pack (`.mcworldpack`)

A GZIP stream with this layout (all numbers are big-endian):

```
"MCWP"          magic, 4 bytes
int             format version (1)
UTF             source world name
UTF             Minecraft version label
int             DataVersion of the source (-1 if unknown)
long            creation time in milliseconds since the epoch
int             chunk count
chunk count times:
  byte          dimension id (0 Overworld, 1 Nether, 2 End)
  int           chunk X
  int           chunk Z
  int           DataVersion of this chunk (-1 if absent)
  byte          original compression type (1 GZIP, 2 ZLIB, 3 none)
  int           payload length
  byte[length]  raw NBT payload of the chunk, uncompressed
```

When a pack is opened for pasting, it is unpacked once into a temporary spool
file in the system temp folder. The spool file is deleted when the job ends.

### Sponge Schematic (`.schem`)

- Version 2: root tag named `Schematic` with `Version`, `DataVersion`,
  `Metadata`, `Width`, `Height`, `Length`, `Offset`, `PaletteMax`, `Palette`,
  `BlockData` and `BlockEntities`.
- Version 3: unnamed root tag that holds a `Schematic` compound. Blocks are
  stored in the `Blocks` compound (`Palette`, `Data`, `BlockEntities`).
- `Width`, `Height` and `Length` are short values.
- `BlockData` / `Data` holds one unsigned varint per block. The index of a block
  is `x + z * Width + y * Width * Length`.

## Backup and restore

Before the tool changes any file in the destination world, it creates a backup
folder next to the world folder:

```
saves/
  world/                              <- destination world
  world_backup_20261225_173000/       <- backup made by this tool
    level.dat                         (only if the seed was changed)
    region/r.0.0.mca                  (only region files that are changed)
    DIM-1/region/r.-1.0.mca
```

To undo a paste:

1. Close Minecraft.
2. Copy the files from the backup folder back into the world folder, keeping the
   same folder structure.
3. Existing `.mcc` files of external chunks and worlds that were pre-generated
   by an external command are not covered by the backup. Make your own copy of
   the whole world if you use an external generator.

Chunks written into region files that did not exist before have no backup
file, because there was nothing to copy. Delete those region files to undo.

## Limitations (honest notes)

- **No terrain generation.** The tool never invents terrain. It moves chunks
  that already exist and edits `level.dat`. For new terrain, use the external
  pre-generation option or let Minecraft generate chunks in game.
- **Raw chunk copy.** Chunk NBT is copied byte for byte. The tool does not
  convert chunks between versions. Minecraft's data fixers upgrade chunks when
  the game loads them, but out-of-group mixing (legacy with modern) is not
  supported and is blocked by default.
- **Schematic coverage.** Only blocks and block entities are exported. Biomes,
  entities and lighting are dropped. Some complex legacy blocks (for example
  banners, skulls, huge mushroom blocks) are copied with their legacy names.
- **Memory.** A schematic is built in memory: one byte per block, plus the
  palette, plus the compressed output. The hard limit is 64,000,000 blocks.
- **Single player and servers.** The tool works on world folders on disk. Stop
  the game or server before pasting. Do not paste into a world that is open in
  Minecraft.
- **Backup scope.** Only files that the tool changes are copied to the backup
  folder.

## Project structure

```
src/
  Main.java                 entry point (Metal look and feel, main window)
  ui/                       Swing user interface and background workers
  mca/                      region file (.mca) reader/writer, scanner, scope
  nbt/                      NBT reader/writer, level.dat access
  export/                   world pack, schematic export, paste service, legacy mapper
  util/                     version table, validation, backup, task context
```

## Roadmap

- [ ] Schematic import (paste `.schem` files back into a world).
- [ ] Biome export in Sponge v3 schematics.
- [ ] Cross-version chunk conversion through an optional external data fixer.
- [ ] Copy entities and POI data together with chunks.
- [ ] Command line mode for scripts and servers.
- [ ] Region file defragmentation (compact) option.
- [ ] Configurable schematic origin and Y range.

## License

MIT. See [LICENSE](LICENSE).

## Not working? Report the error at: dcxputo@gmail.com
