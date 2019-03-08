# About this fork

A fork of mapnik-vector-tile having an executable called vtiles-create able to create vector tiles .pbf files given the following parameters:

## Usage

```
vtiles-create
    minimum zoom level
    maximum zoom level
    minimum x (at min. zoom)
    maximum x (at min. zoom)
    minimum y (at min. zoom)
    maximum y (at min. zoom)
    output directory path
    mapnik xml stylesheet path
    mapnik datasource plugin file paths (comma-separated)
    compression (none, zlib, gzip) (default: none)
    compression level (0 no compression to 9 maximum compression) (default: 0)
    compression strategy (FILTERED, HUFFMAN_ONLY, RLE, FIXED, DEFAULT) (default: DEFAULT)
```

## Example


`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/user/mapnik-vector-tile/mason_packages/.link/lib/`

`/home/user/mapnik-vector-tile/build/Release/vtiles-create 10 18 301 303 365 367 /home/user/cache/ /home/user/stylesheet.xml /home/user/mapnik-vector-tile/mason_packages/.link/lib/mapnik/input/geojson.input,/home/user/mapnik-vector-tile/mason_packages/.link/lib/mapnik/input/gdal.input zlib 9 RLE`

