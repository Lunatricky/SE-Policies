# Grid Systems — Railgun GAU logic reference

- Copied from Lunatricky/Railgun-GAU branch gausplit, commit a2dae83
- Branch: refactor/consolidate-system-scripts
- MDK1 project converted to MDK2 SDK, minify none, interactive DoNothing.
- Utils enum files moved to Enums. GauGeo.cs and InGameValues.cs moved to Domain.
- Namespaces IngameScript.Domain and IngameScript.Utils became IngameScript.
- IniSnapshot is similar to Flight Systems but not identical, so it was not shared.
- Deployed script matches a fresh build of the original project: 62,070 characters.