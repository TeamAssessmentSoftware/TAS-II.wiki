The Maps pane offers imagery, terrain and 3D layers. Most of them come from one file, `app/src/main/resources/sa/app/maps/catalog.json`, read by `sa.app.maps.MapCatalog`. Users can also add their own servers at run time with **Add** in the Maps pane, which handles XYZ, TMS, WMS, WMTS, 3D Tiles and terrain without any code change. This page is about adding maps that ship with TAS II.

## The catalog file

```json
{
  "providers": [ ... ],
  "maps": [ ... ]
}
```

### A map

```json
{
  "id": "usgsTopoBase",
  "name": "USGS Topo",
  "group": "Topographic",
  "type": "xyz",
  "url": "https://basemap.nationalmap.gov/arcgis/rest/services/USGSTopo/MapServer/tile/{z}/{y}/{x}",
  "minLevel": 0,
  "maxLevel": 15,
  "credit": "USGS The National Map",
  "provider": null,
  "download": true
}
```

| Field | Meaning |
| --- | --- |
| `id` | Unique and stable. Saved projects and settings refer to maps by id, so never rename one that has shipped. |
| `name` | What the user sees. |
| `group` | The section in the Maps pane, such as `Imagery`, `Street`, `Topographic`, `Elevation` or `Historic Imagery`. |
| `type` | How the map is fetched: `xyz`, `wms`, `google`, `bing`, `azure` or `ion`. |
| `url` | For `xyz`, the tile address. See the tokens below. |
| `minLevel`, `maxLevel` | The zoom levels the server has. Set `minLevel` when the server answers 404 below some level, or Cesium will keep asking. |
| `credit` | The attribution the provider requires. It is shown on the map. Get this right. |
| `provider` | The id of an entry in `providers` when the map needs the user's own key, otherwise `null`. |
| `download` | `true` only if the provider's terms allow saving tiles for offline use. Map Set Builder refuses maps where it is `false`. |
| `region` | `true` for maps that cover one country or region. They stay out of the list until the user searches, so the pane is not flooded. |
| `layer`, `layerTypes`, `asset`, `options` | Type-specific settings for `google`, `bing`, `azure` and `ion` maps. Copy an existing entry of the same type. |

### URL tokens for `xyz`

| Token | Value |
| --- | --- |
| `{z}`, `{x}` | Zoom level and column. |
| `{y}` | Row counted from the north, as almost every web map does. |
| `{-y}` | Row counted from the south, for TMS servers. |
| `{key}` | The user's key for the map's `provider`, inserted as typed. |
| `{date}`, `{datetime}` | Today's date or the current time, for live layers such as daily satellite mosaics. |

Cesium's own tokens, such as `{minimumX}` and the other bounding box values, also pass through, which is how some WMS endpoints are written as templates. Be careful with `{y}`: Cesium's meaning is the opposite of the web's, and `CesiumNative.toCesiumTemplate` translates ours. See the Cesium notes in [Architecture](Architecture#things-in-cesium-native-that-cost-time).

### A provider

```json
{
  "id": "mapbox",
  "name": "Mapbox",
  "keyName": "access token",
  "signupUrl": "https://account.mapbox.com/access-tokens/",
  "note": "Your default public token works."
}
```

Each provider gets a field in **Tool Preferences**, under Map Service Keys, with the sign-up link and the note. The key is saved in the system keychain under `keys.<id>` and filled into `{key}`. Write the note so a user who has never heard of the provider can get a working key from it.

## Adding a map

1. Check the provider's terms. Only add maps whose terms allow use from a desktop client, and set `download` from what they say about offline copies.
2. Add the entry to `maps` in `catalog.json`, next to others in the same group.
3. Run TAS II, find the map in the Maps pane, turn it on and look at it at a few zoom levels, including the deepest. Make sure the rows are not flipped (Europe should be north of Africa) and that tiles past `maxLevel` fall back cleanly.
4. If the map needs a key, test it with a real key and with none. With no key, the Maps pane should say a key is needed rather than draw errors.

## Map types that need code

`MapCatalog.imagery` turns an entry into an `ImagerySource`. For a server that does not fit an existing type, add a record to `sa.engine.ImagerySource`, a `case` in `MapCatalog.imagery`, and its handling in the native shim (`sa_tileset_add_overlay` in `native/src/sa_cesium.cpp`). That last step changes the native contract, so bump `SA_ABI_VERSION` and `CesiumNative.ABI_VERSION` together.

Terrain and 3D layers are not in the JSON. They are listed at the end of the static block in `MapCatalog`, with `Kind.SURFACE` or `Kind.MODELS`, and built in `MapCatalog.tileset`.

## Imagery TAS II makes itself

`TileServer` serves tiles TAS II produces, such as the user's GeoTIFF, MBTiles and GeoPackage files, to the globes on a loopback port. `TerrainServer` does the same for terrain, building Cesium quantized-mesh tiles from open height data. If you add a local data format, serve it through these rather than giving Cesium file paths.
