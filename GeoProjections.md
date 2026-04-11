# Geo / Map Projections

MatPlotLibNet v0.8.9 adds first-class geographic support: map projections, GeoJSON parsing, and two new series types — `MapSeries` and `ChoroplethSeries`.

---

## Quick Start

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo.GeoJson;

// Load country borders from a GeoJSON file
var world = GeoJsonReader.FromFile("world.geojson");

// Plain map — equirectangular, no fill, thin stroke
Plt.Create()
    .Map(world)
    .Save("world-map.svg");

// Choropleth — fill each country by GDP per capita
double[] gdpPerCapita = LoadGdpData(); // one value per feature in the GeoJSON
Plt.Create()
    .Choropleth(world, gdpPerCapita, s =>
    {
        s.ColorMap = ColorMaps.YlOrRd;
        s.VMin = 0;
        s.VMax = 80_000;
        s.EdgeColor = Color.FromHex("#FFFFFF");
        s.LineWidth = 0.3;
    })
    .Save("gdp-choropleth.svg");
```

---

## Projections

### IMapProjection Interface

```csharp
public interface IMapProjection
{
    (double Nx, double Ny) Project(double lon, double lat);
    (double LonMin, double LonMax, double LatMin, double LatMax) Bounds { get; }
}
```

`Project` maps longitude/latitude (degrees) to normalized coordinates `(Nx, Ny)` where:
- `(0.5, 0.5)` = center of the map
- `Nx = 0` = left edge, `Nx = 1` = right edge
- `Ny = 0` = top (north), `Ny = 1` = bottom (south)

### Equirectangular (plate carrée)

```csharp
var proj = MapProjections.Equirectangular();
// Optional parameters:
var proj = MapProjections.Equirectangular(centerLon: 10, lonExtent: 60, latExtent: 50);
```

Linear mapping — longitude and latitude are mapped proportionally. Fast and simple; distorts area near the poles.

### Mercator

```csharp
var proj = MapProjections.Mercator();
// Optional parameters:
var proj = MapProjections.Mercator(centerLon: 0, lonExtent: 360);
```

Web Mercator (EPSG:3857). Angles are preserved; area is distorted at high latitudes. Latitude is clamped to ±85.0511° to avoid infinity at the poles.

---

## GeoJSON Support

### Reading GeoJSON

```csharp
// From a JSON string
var doc = GeoJsonReader.FromJson(jsonString);

// From a file
var doc = GeoJsonReader.FromFile("countries.geojson");
```

Supported geometry types: `Point`, `MultiPoint`, `LineString`, `MultiLineString`, `Polygon`, `MultiPolygon`, `GeometryCollection`.

Document types: `FeatureCollection`, `Feature`, bare geometry objects.

### Writing GeoJSON

```csharp
string json = GeoJsonWriter.ToJson(doc);
```

Round-trips all geometry types and feature properties.

### Document Structure

```csharp
GeoJsonDocument doc = GeoJsonReader.FromJson(json);

// FeatureCollection
foreach (var feature in doc.FeatureCollection!.Features)
{
    var geom = feature.Geometry;
    // geom.Type, geom.CoordinateRings, geom.MultiPolygonRings, geom.Coordinates ...

    // Feature properties
    if (feature.Properties?.TryGetValue("name", out var name) == true)
        Console.WriteLine(name);
}
```

---

## MapSeries

Renders GeoJSON polygons, lines, and geometry collections on a projected map.

```csharp
Plt.Create()
    .Map(geoDoc, s =>
    {
        s.Projection  = MapProjections.Mercator();   // default: Equirectangular
        s.FaceColor   = Color.FromHex("#D9EAD3");    // null = transparent
        s.EdgeColor   = Color.FromHex("#555555");    // null = theme foreground
        s.LineWidth   = 0.5;                         // default
    })
    .Save("map.svg");
```

| Property | Type | Default | Description |
|---|---|---|---|
| `GeoData` | `GeoJsonDocument?` | `null` | Source GeoJSON |
| `Projection` | `IMapProjection` | `Equirectangular` | Map projection |
| `FaceColor` | `Color?` | `null` | Polygon fill color |
| `EdgeColor` | `Color?` | `null` (theme color) | Stroke color |
| `LineWidth` | `double` | `0.5` | Stroke width |

---

## ChoroplethSeries

Fills each GeoJSON feature with a color derived from a data value mapped through a colormap.

```csharp
double[] values = [12.5, 45.0, 78.3, ...]; // one per feature

Plt.Create()
    .Choropleth(geoDoc, values, s =>
    {
        s.ColorMap  = ColorMaps.Plasma;  // default: Viridis
        s.VMin      = 0;
        s.VMax      = 100;
        s.EdgeColor = Color.FromHex("#FFFFFF");
        s.LineWidth = 0.3;
    })
    .Save("choropleth.svg");
```

| Property | Type | Default | Description |
|---|---|---|---|
| `Values` | `double[]?` | `null` | One value per feature |
| `ColorMap` | `IColorMap?` | `null` (Viridis fallback) | Color scale |
| `Normalizer` | `INormalizer?` | `null` (linear) | Value normalization |
| `VMin` | `double?` | `null` (data min) | Colormap domain minimum |
| `VMax` | `double?` | `null` (data max) | Colormap domain maximum |

---

## Serialization

`MapSeries` and `ChoroplethSeries` fully round-trip through JSON:

```csharp
var figure = Plt.Create()
    .Choropleth(geoDoc, values, s => s.ColorMap = ColorMaps.Viridis)
    .Build();

string json = ChartServices.Serializer.ToJson(figure);
Figure restored = ChartServices.Serializer.FromJson(json);
// The choropleth series is fully restored, including GeoJSON and projection
```

---

## ISP Compatibility

`ISeriesVisitor.Visit(MapSeries)` and `ISeriesVisitor.Visit(ChoroplethSeries)` are declared as default (no-op) interface methods. Any existing class that implements `ISeriesVisitor` compiles without changes.
