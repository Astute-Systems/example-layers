# Example Layers

Example demo-location configuration for the Astute products **TALOS** (gva-app-bms),
**ATLAS** (gva-hmi) and **HERMES**. Each branch is one demo location.

This branch: **Abu Dhabi / أبوظبي — ADNEC (IDEX)**, United Arab Emirates, for IDEX.

## Directory structure

Files are grouped by product. The top-level `config.json` manifest points at each product's
main config file:

```text
config.json                          manifest: products.<product>.configFile
talos/
  talos_config.json                  main settings: map centre, zone, connectors, data-layers pointer
  talos-data-layers.json             data layers (airports, airspaces, maritime zones, ...)
  talos-map-sources.json             map tile sources
  connectors/
    adbs/adsb_config.json            ADS-B (OpenSky) connector
    ais/ais_config.json              AIS (AISStream) connector
    cot/cot_config.json              Cursor-on-Target connector
    gtfs/gtfs_sources.json           GTFS-realtime transit feeds (empty where none is configured)
    sapient/sapient_config.json      SAPIENT connector
    spx/spx_config.json              SPX RADAR connector
    json/demo_objects.json           pre-placed demo symbols for the location
    json/*.json                      other static or recorded track files, where present
atlas/
  atlas-config.json                  ATLAS (gva-hmi) configuration: map centre and locale
hermes/
  hermes-config.json                 HERMES configuration (location and locale; nothing reads it yet)
```

Paths inside `talos_config.json` are relative to `talos/`. Data-layer files are relative to the
installed TALOS map data (`/usr/local/share/bms-data/`, else `/usr/share/bms-data/`).

## Demo locations

| Branch | Location | Country | Centre | Locale |
|--------|----------|---------|--------|--------|
| `brisbane` | Brisbane / Fortitude Valley | Australia | 27.4568° S, 153.0357° E | `en_AU` |
| `perth` | Perth / CBD | Australia | 31.9505° S, 115.8605° E | `en_AU` |
| `london` | London / Farnborough | UK | 51.2777° N, 0.7761° W | `en_GB` |
| `millbrook` | Millbrook / Bedford | UK | 52.0433° N, 0.5389° W | `en_GB` |
| `belfast` | Belfast Harbour | UK | 54.5973° N, 5.9301° W | `en_GB` |
| `paris` | Paris Nord Villepinte | France | 48.9714° N, 2.5254° E | `fr_FR` |
| `seoul` | Seoul / 서울 (K-DEX) | Republic of Korea | 37.5665° N, 126.9780° E | `ko_KR` |
| `abu-dhabi` | Abu Dhabi / أبوظبي — ADNEC (IDEX) | United Arab Emirates | 24.4170° N, 54.4370° E | `ar_AE` |

`main` holds the Brisbane content and is the starting point for a new location.

## Using a location

1. In TALOS, open **Settings** and select the **GitHub** tab.
2. The repository URL defaults to `https://github.com/Astute-Systems/example-layers`
   (or to the system's `GVA_LAYERS_REPO`, see below).
3. Choose the location's branch and click **Sync Layers**.
4. TALOS clones the branch to
   `~/.local/share/Astute Systems/TALOS/gva-app-bms/example-layers/` and starts from
   `talos/talos_config.json` on its next launch. gva-hmi on the same machine reads
   `atlas/atlas-config.json` from the same clone.

To start TALOS on a given settings file directly:

```bash
gva-app-bms --settings "$HOME/.local/share/Astute Systems/TALOS/gva-app-bms/example-layers/talos/talos_config.json"
```

## Using your own repository

Set `GVA_LAYERS_REPO` to your repository's URL system-wide (for example in `/etc/environment`)
and TALOS offers it instead of this one. Keep the same layout.

## Live feeds and credentials

The ADS-B, AIS and GTFS connectors are off by default. Credentials are never stored here:
the files use `${OPENSKY_CLIENT_ID}`, `${OPENSKY_CLIENT_SECRET}`, `${AISSTREAM_TOKEN}` and (for the
Transport for NSW GTFS feeds) `${TFNSW_API_KEY}`, which TALOS fills from the environment.

## Adding a location

1. Create a branch from `main`.
2. Set the centre, `zoneName` and `location` in `talos/talos_config.json`, and the centre and
   `locale` in `atlas/atlas-config.json` and `hermes/hermes-config.json`.
3. Point `talos/talos-data-layers.json` at the region's data files.
4. Move the connector centres (`adsb_config.json`, `ais_config.json`, `cot_config.json`) and
   replace `connectors/json/demo_objects.json` with symbols for the area.
5. Push the branch. It appears in the TALOS branch list after the next fetch.
