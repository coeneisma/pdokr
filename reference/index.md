# Package index

## Search & discovery

Find datasets and the layers within them.

- [`pdok_list_datasets()`](https://coeneisma.github.io/pdokr/reference/pdok_list_datasets.md)
  : List PDOK datasets
- [`pdok_search_datasets()`](https://coeneisma.github.io/pdokr/reference/pdok_search_datasets.md)
  : Search PDOK datasets
- [`pdok_list_layers()`](https://coeneisma.github.io/pdokr/reference/pdok_list_layers.md)
  : List the layers within a PDOK dataset
- [`pdok_search_layers()`](https://coeneisma.github.io/pdokr/reference/pdok_search_layers.md)
  : Search the layers within a PDOK dataset

## Loading data

Read a layer as an sf object.

- [`pdok_read()`](https://coeneisma.github.io/pdokr/reference/pdok_read.md)
  : Read a PDOK layer as an sf object
- [`pdok_read_href()`](https://coeneisma.github.io/pdokr/reference/pdok_read_href.md)
  : Read the features that a layer links to

## Spatial filtering

Filter a layer by any polygon area.

- [`pdok_filter_by()`](https://coeneisma.github.io/pdokr/reference/pdok_filter_by.md)
  : Spatially filter an sf layer by any polygon

## Server-side filtering

Filter on attribute values on the server, so only matching features are
downloaded.

- [`pdok_where()`](https://coeneisma.github.io/pdokr/reference/pdok_where.md)
  [`as.character(`*`<pdok_where>`*`)`](https://coeneisma.github.io/pdokr/reference/pdok_where.md)
  [`print(`*`<pdok_where>`*`)`](https://coeneisma.github.io/pdokr/reference/pdok_where.md)
  : Build a server-side attribute filter from R syntax
- [`pdok_list_queryables()`](https://coeneisma.github.io/pdokr/reference/pdok_list_queryables.md)
  : List the fields a server-side filter can use

## Geocoding

Look up addresses and place names, or the address nearest a point.

- [`pdok_geocode()`](https://coeneisma.github.io/pdokr/reference/pdok_geocode.md)
  : Geocode addresses or place names with the PDOK Locatieserver
- [`pdok_reverse_geocode()`](https://coeneisma.github.io/pdokr/reference/pdok_reverse_geocode.md)
  : Reverse geocode coordinates to the nearest address with the PDOK
  Locatieserver

## Basemaps

The official PDOK basemap as a map background.

- [`pdok_basemap()`](https://coeneisma.github.io/pdokr/reference/pdok_basemap.md)
  : A PDOK basemap to use as a map background
