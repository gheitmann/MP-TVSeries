# NOTICE

MP-TVSeries for MediaPortal 1.39 is an unofficial community port of the upstream
MP-TVSeries project.

## Original project

- Name: MP-TVSeries
- Source: https://github.com/damienhaynes/mptvseries (also mirrored under
  https://github.com/Mediaportal-Plugin-Team/mptvseries)
- Base: master commit 909c5e6 ("MP-TVSeries 4.5.1.764 / Release", 19.10.2026)
- Author: ltfearme and the MP-TVSeries contributors
- Forum: https://forum.team-mediaportal.com/forums/my-tvseries.162/
- Licence: see `LICENSE` in this repository (upstream licence, kept unchanged).

## Changes made for this port

1. Projects retargeted to .NET Framework 4.7.2 and compiled against the
   MediaPortal 1.39 assemblies; PlatformTarget set to AnyCPU.
2. `ConfigLauncher/ConfigLauncher.csproj` references the built `MP-TVSeries.dll`
   instead of a ProjectReference; the produced
   `MP-TVSeries-Configuration.exe` was set to ILONLY (AnyCPU) CLR flags.
3. Package built from the upstream `MPEI/MP-TVSeries.xmp2`
   (`tools/xmp2_to_template.py`, `MpeIndex`, `tools/package.py`), PDB entry
   removed, version set to 4.5.1.999.

No plugin source code was changed.

## Third-party rights

MediaPortal is a trademark of its respective owners. This port is not affiliated
with or endorsed by the MediaPortal team or the MP-TVSeries authors.
