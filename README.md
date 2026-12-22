# kazamap-plugin-us

The United States packs for [kazamap](https://github.com/kazamap-hq/kazamap). This repository is a bundle (`kind: bundle`): it only lists the packs below, each in its own repository (git submodules).

| Pack | Kind | What it has | Repository |
|---|---|---|---|
| `us` | region | Census code keys (GEOID, ZCTA), TIGER/Line, Cartographic Boundary, ACS and GNIS scenarios, the address geocoder (TIGER address ranges), the region master `us.area` (states, counties, county subdivisions), the blank map, USGS The National Map basemaps, state names for SRID scoring | `kazamap-plugin-us-region` |
| `en_us` | language | Value reading for `MM/DD/YYYY` dates (`en_us.date_mdy`), the Windows-1252 encoding candidate, date format candidates (`M/d/yyyy` …) | `kazamap-plugin-en_us` |
| `us_crs` | crs | SRIDs: NAD83 / NAD83(2011) lon/lat, State Plane (SPCS83, meters and feet), UTM 1N–19N, Albers; reading ESRI `.prj` names and file names | `kazamap-plugin-us_crs` |

The screen and the guides are in English in the kazamap core, so `en_us` has no translations.

## Use

Clone this repository into kazamap's `plugins/` as `us_all` (the folder name must be the bundle's id), then build kazamap as usual:

```bash
git clone --recurse-submodules https://github.com/kazamap-hq/kazamap-plugin-us kazamap/plugins/us_all
```

If you cloned without `--recurse-submodules`, the folders `us`, `en_us` and `us_crs` are empty; fetch them with:

```bash
cd kazamap/plugins/us_all && git submodule update --init
```

To update later, pull the bundle and the packs it points to together:

```bash
cd kazamap/plugins/us_all && git pull --recurse-submodules
```

To build with only these packs, set `KAZAMAP_PLUGINS=us_all` in `stack/.env`. To have setup choose the United States by default, set `KAZAMAP_DEFAULT_REGIONS=us` (setup otherwise guesses from the browser's language).

`en_us` and `us_crs` are active only while the region `us` is chosen in setup (`regions` in `app.yaml`), so a build with other regions does not offer U.S. coordinate systems or the Windows-1252 encoding.

## Check

From kazamap's `api` folder, for each pack (kazamap's `plugin-api/README.md`):

```bash
cd kazamap/api && for p in us en_us us_crs; do npx tsx ../plugin-api/check.ts ../plugins/us_all/$p --official && npx tsx ../plugin-api/harness/run.ts ../plugins/us_all/$p; done
```

## License

Apache-2.0 (the packs' code). The data they import is a work of the U.S. Government (public domain in the United States); see each pack's `NOTICE`.
