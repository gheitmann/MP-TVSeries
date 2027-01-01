# MP-TVSeries for MediaPortal 1.39

## Original project

- Original repository: https://github.com/damienhaynes/mptvseries
- Original author(s): ltfearme and the MP-TVSeries contributors
- Licence: GNU GPL v3.0 (see LICENSE in this repository).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

MP-TVSeries is the TV series plug-in for MediaPortal: it watches series folders,
matches episodes against TheTVDB, downloads banners, fanart and episode images
and presents the collection in a cover-flow / widebanner interface with watched
flags, playlists and an import log. The upstream user manual is in
`README-upstream.md`.

This repository is an **unofficial port for MediaPortal 1.39 (x86 + x64)** of the
upstream `Mediaportal-Plugin-Team/mptvseries` master (commit `371a4c1`, based on
`damienhaynes/mptvseries` 4.5.1.764 of 19 October 2026).

## Version and package

| Item | Value |
|---|---|
| Version | **4.6.0.1** package and plugin version (upstream master 4.5.1.764 plus later fixes) |
| Package | `dist/MP-TVSeries-4.6.0.1-MP139.mpe1` - 46 payload files |
| Assemblies | `MP-TVSeries.dll` - AnyCPU, .NET Framework 4.7.2 |
| Config launcher | `MP-TVSeries-Configuration.exe` - built for the port, AnyCPU (one launcher for x86 and x64) |
| Skin files | None in the package: the maintained MediaPortal 1.39 skins carry the MP-TVSeries layouts and media |
| Languages | 39 files under `%Language%\MP-TVSeries` |
| Web links | `%Config%\MP-TVSeries\Web\*.url` (forums, home, issues, updates, wiki) |

Install via MediaPortal Configuration -> *Extensions -> File -> Install package*.
The package ships only the plugin payload; the skin layouts are part of the skin packages.
The package requires MediaPortal 1.32.100.0 or higher (upstream dependency kept).

## Changes made for the port

- Target framework .NET Framework 4.7.2; references switched to the MediaPortal
  1.39 assemblies; `PlatformTarget` AnyCPU (the upstream projects were x86).
- `ConfigLauncher/ConfigLauncher.csproj` now compiles against the built
  `MP-TVSeries.dll` (`..\build\x64\MP-TVSeries.dll`) instead of a
  `ProjectReference`, so the launcher can be built outside the solution; the
  produced `MP-TVSeries-Configuration.exe` had its CLR flags set to ILONLY
  (AnyCPU) so the same launcher runs on 32-bit and 64-bit MediaPortal.
- Synced to upstream commit `371a4c1`: TVDb UserRatings and UserFavourites are
  disabled (the v4 API requires a paid subscription), and the TMDb API key is
  read from `TmdbAPI/TmdbCredentials.cs` (placeholder in the repository, filled
  from the build secret). The port keeps its log redaction for URLs, request
  bodies and account-scoped error text.
- Package generated from the plugin payload; skin layouts remain in the skins.

## Verification

| Check | Result |
|---|---|
| Build x64 / x86 against 1.39 | Release build, 0 errors (MSBuild, Build Tools 18) |
| Client x64 | `PluginManager: '...\MP-TVSeries.dll' file version: 4.6.0.1`, End loading 663 ms, 0 `SKIN: Missing` |
| Client x86 | same, End loading 639 ms, 0 `SKIN: Missing` |
| MP-TVSeries.log x64/x86 | database integrity check ok, `MP-TVSeries Version: v4.6.0.1`, `Plugin started in MediaPortal`, local import run finished with 0 files (empty test library), no exceptions |

## Building and packaging

```
python tools/xmp2_to_template.py
_incoming/mpe/MpeIndex.exe packaging/template.xml packaging/indexed.xml
python tools/package.py
```

For the MediaPortal 1.39 release the package is built from `packaging/mpe1.json` with the
generic builder instead (no `%Skin%` entries):

```
python tools/build_mpe1.py --config packaging/mpe1.json --output dist/MP-TVSeries-4.6.0.0-MP139.mpe1
python tools/verify_mpe1.py dist/MP-TVSeries-4.6.0.0-MP139.mpe1
```

The upstream xmp2 path still packages the `skin files/` source tree and is no longer used for
the 1.39 releases.

The pre-built binaries are expected at `MP-TVSeries\bin\Release\MP-TVSeries.dll`
and `ConfigLauncher\bin\{x86,x64}\Release\MP-TVSeries-Configuration.exe`
(relative to `packaging\`), exactly where the upstream xmp2 looks for them.

Origin, credits and licence: see `NOTICE.md`.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (MP-TVSeries, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![MP-TVSeries - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![MP-TVSeries - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![MP-TVSeries - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
| Ares | Main window | ![MP-TVSeries - Ares - Main window](docs/screenshots/x64-Ares-main-01.png) |
