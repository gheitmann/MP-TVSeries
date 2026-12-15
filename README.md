# MP-TVSeries for MediaPortal 1.39

MP-TVSeries is the TV series plug-in for MediaPortal: it watches series folders,
matches episodes against TheTVDB, downloads banners, fanart and episode images
and presents the collection in a cover-flow / widebanner interface with watched
flags, playlists and an import log. The upstream user manual is in
`README-upstream.md`.

This repository is an **unofficial port for MediaPortal 1.39 (x86 + x64)** of the
upstream `damienhaynes/mptvseries` master (commit `909c5e6`, "MP-TVSeries 4.5.1.764
/ Release", 19 October 2026).

## Version and package

| Item | Value |
|---|---|
| Version | **4.5.1.999** (upstream master 4.5.1.764; last GitHub release was 4.3.6 of Jan 2020) |
| Package | `dist/MP-TVSeries-4.5.1.999-MP139.mpe1` - 153 payload files, 4.96 MB |
| Assemblies | `MP-TVSeries.dll` - AnyCPU, .NET Framework 4.7.2 |
| Config launcher | `MP-TVSeries-Configuration.exe` - built for the port, AnyCPU (one launcher for x86 and x64) |
| Skin files | Titan (200 files incl. media) and StreamedMP (8 files) - upstream, unchanged |
| Languages | 78 files under `%Language%\MP-TVSeries` |
| Web links | `%Config%\MP-TVSeries\Web\*.url` (forums, home, issues, updates, wiki) |

Install via MediaPortal Configuration -> *Extensions -> File -> Install package*.
Only the Titan and StreamedMP skin files are shipped, as in the upstream installer.
The package requires MediaPortal 1.32.100.0 or higher (upstream dependency kept).

## Changes made for the port

- Target framework .NET Framework 4.7.2; references switched to the MediaPortal
  1.39 assemblies; `PlatformTarget` AnyCPU (the upstream projects were x86).
- `ConfigLauncher/ConfigLauncher.csproj` now compiles against the built
  `MP-TVSeries.dll` (`..\build\x64\MP-TVSeries.dll`) instead of a
  `ProjectReference`, so the launcher can be built outside the solution; the
  produced `MP-TVSeries-Configuration.exe` had its CLR flags set to ILONLY
  (AnyCPU) so the same launcher runs on 32-bit and 64-bit MediaPortal.
- Package generated from the upstream `MPEI/MP-TVSeries.xmp2` with
  `tools/xmp2_to_template.py` -> `MpeIndex` -> `tools/package.py`; the PDB entry
  was dropped. No source code changes.

## Verification

| Check | Result |
|---|---|
| Build x64 / x86 against 1.39 | Release build, 0 errors (MSBuild, Build Tools 18) |
| Client x64 | `PluginManager: '...\MP-TVSeries.dll' file version: 4.5.1.999`, End loading 663 ms, 0 `SKIN: Missing` |
| Client x86 | same, End loading 639 ms, 0 `SKIN: Missing` |
| MP-TVSeries.log x64/x86 | database integrity check ok, `MP-TVSeries Version: v4.5.1.999`, `Plugin started in MediaPortal`, local import run finished with 0 files (empty test library), no exceptions |

## Building and packaging

```
python tools/xmp2_to_template.py
_incoming/mpe/MpeIndex.exe packaging/template.xml packaging/indexed.xml
python tools/package.py
```

The pre-built binaries are expected at `MP-TVSeries\bin\Release\MP-TVSeries.dll`
and `ConfigLauncher\bin\{x86,x64}\Release\MP-TVSeries-Configuration.exe`
(relative to `packaging\`), exactly where the upstream xmp2 looks for them.

Origin, credits and licence: see `NOTICE.md`.
