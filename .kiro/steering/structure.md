# Project Structure

```
src/                          # All source code
├── configure.ac              # Autoconf config
├── Makefile.am               # Top-level automake file
├── template_db/              # Generic database engine (block backend, file blocks,
│                             #   random files, dispatcher, transactions)
├── overpass_api/             # Overpass-specific logic
│   ├── core/                 # Data types, settings, index computations, geometry
│   ├── data/                 # Data access helpers (collect members, tag stores,
│   │                         #   geometry stores, filtering, ranges)
│   ├── dispatch/             # Query dispatching, resource management, scripting core
│   ├── frontend/             # Query parsing (Overpass QL / XML), CGI helpers,
│   │                         #   output handlers, user interface
│   ├── osm-backend/          # OSM data updaters (node, way, relation, area),
│   │                         #   database import/migration, test data generators
│   ├── output_formats/       # Output format implementations (XML, JSON, CSV, custom, popup)
│   └── statements/           # Query language statements — each statement is a .h/.cc pair
│                             #   inheriting from Statement (see statement.h)
├── expat/                    # XML/JSON escaping, Overpass QL input parsing, XAPI translation
├── pt_diagrams/              # Public transport diagram rendering
├── bin/                      # Shell scripts for operations (init, clone, update loops)
├── cgi-bin/                  # CGI endpoint scripts
├── test-bin/                 # Test runner scripts and test binary Makefile
├── lib/                      # Public header (overpass.h)
├── html/                     # Web UI, HTML docs, JS
├── rules/                    # Area computation rule files (.osm3s)
├── munin/                    # Monitoring plugin scripts
└── templates/                # Wiki-style output templates

osm-3s_testing/               # Integration test framework
├── expected/                 # Expected test outputs (.out/.err per test)
├── input/                    # Test input data
└── run/                      # Runtime test scratch (gitignored)

build/                        # Out-of-source build directory (gitignored contents)
doc/                          # Statement documentation (plain text)
docs/                         # Additional documentation (e.g. AWS serverless migration)
utils/                        # Standalone utility scripts and small C programs
templates/                    # Top-level output templates
query_shortcuts/              # Example query helper scripts
debian/                       # Debian packaging files
```

## Architecture Notes
- `template_db` is a standalone generic database layer; `overpass_api` builds on top of it
- Each Overpass QL statement is a class inheriting from `Statement` (or `Output_Statement`), registered via `Generic_Statement_Maker`
- The dispatcher manages concurrent read/write access using shared memory, file locks, and idx/idy/idl file swapping
- Header guards follow the pattern `DE__OSM3S___<PATH>__<FILENAME>_H`
- Code style: snake_case for variables/functions, PascalCase for classes/structs, UPPER_CASE for constants
- Copyright header required on all source files (AGPL v3)
