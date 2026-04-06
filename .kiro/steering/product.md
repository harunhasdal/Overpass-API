# Overpass API

Overpass API (internally "OSM3S") is a read-only API for querying OpenStreetMap (OSM) data. It allows users to run custom queries against OSM data using a dedicated query language (Overpass QL and XML-based Overpass XML).

- Serves as a backend for querying nodes, ways, relations, and areas from OSM
- Supports spatial queries (bounding box, around, polygon), tag filters, recurse, and set operations (union, difference)
- Maintains its own transactional database with minutely diff updates from OSM planet files
- Exposes queries via CGI endpoints (`interpreter`, `status`, `timestamp`) and a CLI tool (`osm3s_query`)
- Outputs XML, JSON, CSV, and custom formats
- Licensed under GNU AGPL v3
- Author: Roland Olbricht et al.
