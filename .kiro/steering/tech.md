# Tech Stack & Build System

## Language
- C++11 (`-std=c++11` flag in Makefile.am)
- Shell scripts (bash) for operations, testing, and deployment

## Build System
- GNU Autotools (autoconf / automake / libtool)
- `configure.ac` and `Makefile.am` in `src/`
- Test binaries built via `src/test-bin/Makefile.am`

## Dependencies
- libexpat — XML parsing
- zlib — compression (always linked)
- lz4 — optional compression (`--enable-lz4` at configure time)
- POSIX APIs — mmap, shared memory (`shm_open`), sockets, signals

## Key Binaries
- `bin/osm3s_query` — CLI query tool
- `bin/dispatcher` — transaction/concurrency manager
- `bin/update_database` — applies OSC diffs
- `cgi-bin/interpreter` — HTTP query endpoint
- `cgi-bin/status`, `cgi-bin/timestamp` — status endpoints

## Common Commands

### Initial setup (from repo root)
```bash
cd src
autoreconf -i
./configure --prefix=$INSTALL_DIR    # add --enable-lz4 for lz4 support
make -j$(nproc)
make install
```

### Build after changes
```bash
make -j$(nproc) -C build
```

### Run tests
Tests are bash-script-driven and live in `osm-3s_testing/`. Run from that directory:
```bash
cd osm-3s_testing
../test-bin/run_testsuite.sh 40       # fast test (40)
../test-bin/run_testsuite.sh 2000     # comprehensive test (2000)
```
The parameter controls test data size (must be divisible by 10). Individual test suites can be run separately, e.g.:
```bash
../test-bin/run_testsuite_template_db.sh 40
../test-bin/run_unittests_statements.sh 40
```

### Test conventions
- Test source files use the naming pattern `*.test.cc`
- Expected outputs live in `osm-3s_testing/expected/<test_name>/`
- Test inputs live in `osm-3s_testing/input/<test_name>/`
- Tests diff actual output against expected; any difference = FAILED
