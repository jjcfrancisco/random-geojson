# random-geojson

[![Tests](https://github.com/jjcfrancisco/random-geojson/actions/workflows/tests.yaml/badge.svg?branch=main)](https://github.com/jjcfrancisco/random-geojson/actions/workflows/tests.yaml)

**random-geojson** is a command-line tool written in Rust for generating random [GeoJSON](https://geojson.org/) geometries. It supports multiple geometry types (`Point`, `LineString`, `Polygon`, and `All`) and coordinate systems (`WGS84`, `WebMercator`, `4326`, `3857`). The tool can generate a collection of random features with customizable properties and output them to a file in either compact or pretty-printed JSON.

## Features

- Generates random GeoJSON `FeatureCollection`
- Supports `Point`, `LineString`, `Polygon`, and `All` (all geometry types)
- Output geometries in either `WGS84` (EPSG:4326) or `Web Mercator` (EPSG:3857)
- Randomized properties with string, number, and boolean values
- Configurable number of features and properties
- Output to a file in compact or pretty-printed format

## Usage

```
random-geojson [OPTIONS]
```

### Options

- `--num-properties <NUM_PROPERTIES>`  
  Number of properties to generate for each feature (default: 0)

- `--length <LENGTH>`  
  Number of features to generate (default: 100)

- `--geometry-type <GEOMETRY_TYPE>`  
  Type of geometry to generate. Possible values: `Point`, `LineString`, `Polygon`, `All` (default: `All`)

- `--coordinate-system <COORDINATE_SYSTEM>`  
  Coordinate system to use. Possible values: `WGS84`, `WebMercator`, `4326`, `3857` (default: `WGS84`)

- `--pretty`  
  Output GeoJSON in pretty-printed format (default: false)

- `--output-file <OUTPUT_FILE>`  
  File name to save the generated GeoJSON (default: `random.geojson`)

### Examples

Generate 10 random points in WGS84 with 3 properties per feature and pretty-printed output:

```sh
random-geojson --length 10 --geometry-type Point --num-properties 3 --pretty -o mydata.geojson
```

Generate five lines. `--length` sets the number of features, not the number of points in each line:

```sh
random-geojson --geometry-type LineString --length 5 -o lines.geojson
```

Generate three polygons with one property each, using `4326` as an alias for WGS84:

```sh
random-geojson --geometry-type Polygon --length 3 --num-properties 1 --coordinate-system 4326 -o polygons.geojson
```

Let the CLI choose a geometry type at random for each of 20 features:

```sh
random-geojson --geometry-type All --length 20 -o mixed.geojson
```

`All` is the default. A single run need not include all three types. If you need a specific count of each type, run the individual commands above.

## Output

The tool generates a valid GeoJSON `FeatureCollection` with the specified number of features and properties. Each feature has a unique UUID as its `id`, random geometry, and random property values.

## To do
- [x] Add examples
- [ ] Allow fine-grained control over generated property types and values

## License

Licensed under [MIT](LICENSE)

---

*This tool is intended for generating synthetic spatial data for testing, development, and demonstration purposes.*
