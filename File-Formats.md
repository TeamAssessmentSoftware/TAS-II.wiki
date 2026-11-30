TAS II imports KML, KMZ, GPX, CSV, NMEA logs and shapefiles, and exports KML, KMZ, GPX, CSV and NMEA. It also reads TAK data packages, DTED elevation cells, GeoTIFF, MBTiles and GeoPackage imagery, and georeferenced OBJ models, but those have their own paths described at the end.

## How an import works

The work is split in two, like everything else in TAS II:

- **The parser lives in `core`.** It turns bytes into a list of `Kml.Feature` and knows nothing about Swing or the map. `sa.core.kml.Kml`, `sa.core.gpx.Gpx`, `sa.core.csv.Csv`, `sa.core.shp.Shapefile` and `sa.core.gnss.NmeaLog` are the existing ones.
- **The app side is `sa.app.maps.FileImport`.** It shows the file chooser, picks the parser by extension in `read(Path)`, and turns the features into map items or an overlay through `KmlFiles`.

`Kml.Feature` is the shared shape that every format converts to and from:

```java
public record Feature(String name, String description, String folder, Geometry geometry,
                      List<GeoPoint> points, Style style) { }
```

`geometry` is `POINT`, `LINE` or `POLYGON`. `folder` keeps whatever grouping the source had, which becomes the overlay's folders. `style` carries line color, line width, fill and icon color as ARGB, with `Style.NONE` when the file had none.

If your format has something that does not fit, such as a time on each point, think hard before adding a field to `Feature`. Every format would then have to decide what to do with it. Often the right answer is a format-specific reader that returns features plus a small extra record.

## Adding an import format

Take GeoJSON as an example.

1. **Write the parser in core**, as `sa.core.geojson.GeoJson` with `public static List<Kml.Feature> read(byte[] data) throws IOException`. Reject anything you cannot read with an `IOException` that says what was wrong, in words a user would understand. Cap sizes and nesting depth; files come from anywhere.
2. **Make reference test data** with an independent tool. Write a generator in `tools/vectors`, for example `make_geojson_vectors.py`, that builds sample files and records what GDAL's `ogr2ogr` or another trusted reader makes of them, into `core/src/test/resources`. Commit the generator, the samples and the expected output. Do not type expected values by hand; see [Testing](Testing#reference-test-data).
3. **Write the test** in `core/src/test/java`, reading the samples, running your parser and comparing with the recorded output. `ImportFormatsTest` shows the pattern for GPX and CSV.
4. **Hook it into the app.** Add the extension to `FileImport.read` and to the file chooser filters in `FileImport.choose`. If it should have its own Data tab button, add it to the format list in `MainFrame.buildRibbon()`.
5. **Try it in the app** with a real file from the wild, not only your samples, and look at the result on the map.

Files dropped on a globe go through the same `FileImport.open`, so drag and drop works without more code.

## Adding an export format

Exports go the other way: `KmlFiles` turns map items into features, and a `write` method in core turns those into text or bytes. Add a `write` beside your `read`, test that what you write reads back the same and that an independent reader accepts it, then add the format to the export branch in `FileImport.export` and to the Data tab.

## Text encoding

`FileImport` decodes text files as UTF-8 and falls back to Latin-1 when they are not valid UTF-8, which covers most CSV files saved by spreadsheets. Parsers in core take a `String` for text formats so they never guess encodings themselves.

## The other file types

| Kind | Where it lives |
| --- | --- |
| TAK data packages (`.zip`) | `sa.core.cot.DataPackages` reads the manifest and the CoT entries, with size and entry limits. The Data Packages pane uses it. |
| DTED elevation | `sa.core.dted.Dted`, loaded through `sa.app.maps.ElevationFiles` and used ahead of downloaded heights where it covers. |
| GeoTIFF, MBTiles, GeoPackage imagery | `sa.app.maps.ImageryFiles`, served to the globes through the local `TileServer`. |
| 3D models | `sa.app.maps.ModelFiles` and `GeoObj`, which turn a georeferenced OBJ into a one-tile 3D Tiles tileset. |
| Projects | `sa.app.model.Project`, the file that keeps the map's content between runs, with attachments in a folder beside it. |

XML-based formats must refuse DTDs and external entities, the way `CotXml` and `Kml` set up their parsers. Zip-based formats must check entry names and total unpacked size before writing anything to disk.
