# VillageSQL Cube Extension

A port of PostgreSQL's `cube` extension for VillageSQL. Adds a `cube` custom type representing n-dimensional boxes and points, along with the full set of constructor, accessor, predicate, distance, and geometry functions.

## What This Is

The cube extension lets you store and query multi-dimensional geometric boxes and points in SQL. A cube value can represent a single point in n-dimensional space (`(1, 2, 3)`) or a box defined by two corner coordinates (`(1, 2, 3),(4, 5, 6)`). The extension supports all string input formats from the PostgreSQL cube extension and provides named functions covering the full operator and function API.

## Project Structure

```
vsql_cube/
├── manifest.json
├── CMakeLists.txt
├── build.sh
├── cmake/
│   └── FindVillageSQL.cmake
├── src/
│   └── vsql_cube.cc
└── test/
    ├── t/
    │   └── vsql_cube.test
    └── r/
        └── vsql_cube.result
```

## Prerequisites

- VillageSQL 0.0.8 or later (requires Protocol 5 SDK); the
  [R-tree index](#r-tree-index-preview) needs a newer server
- VillageSQL build directory (with completed build)
- CMake 3.16 or higher
- C++ compiler with C++17 support

📚 **Full Documentation**: Visit [villagesql.com/docs](https://villagesql.com/docs) for guides on building and installing extensions.

## Installation

If you installed VillageSQL with the install script, the Docker image, or a
release tarball, `vsql_cube.veb` is already in the server's `lib/veb/`
directory — this extension is bundled with the server. There is nothing to build
or download:

```sql
INSTALL EXTENSION vsql_cube;
```

Build from source only if you built the server from source without the bundled
extensions, or if you are working on this extension itself.

## Building the Extension

```bash
mkdir build
cd build
cmake .. -DVillageSQL_BUILD_DIR="$HOME/build/villagesql"
make -j $(getconf _NPROCESSORS_ONLN)
```

`VillageSQL_BUILD_DIR` points to your VillageSQL build directory.

To install the VEB:
```bash
make install
# or manually:
cp build/vsql_cube.veb $VillageSQL_BUILD_DIR/lib/veb/
```

## Using the Extension

```sql
INSTALL EXTENSION vsql_cube;
```

### The `cube` type

Declare a column with an explicit dimension parameter. Bare `cube` (without a dimension) is not
supported — always use `` `cube`(N) ``. The backticks go around `cube` only, not the parentheses.

```sql
-- cube(n) stores 8 + 2*n*8 bytes per row; n must be 1..100
-- Note: `cube` is a MySQL reserved word; backtick-quote it in DDL
CREATE TABLE locations (id INT PRIMARY KEY, region `cube`(3));

-- Insert using string literals (VDF constructors cannot be inserted directly into cube columns)
INSERT INTO locations VALUES (1, '(0,0,0),(10,10,10)');  -- 3D box
INSERT INTO locations VALUES (2, '(5,5,5)');              -- 3D point

-- cube(32) is the standard default column width (520 bytes per row)
CREATE TABLE legacy (id INT PRIMARY KEY, region `cube`(32));

-- Round-trip through string representation
SELECT id, cube_to_string(region) FROM locations;
```

Choose `n` to match your actual data. A `cube(3)` column uses 56 bytes per row instead of 520 for `cube(32)` — a 9× reduction for purely 3D data. The maximum is 100 dimensions.

### Constructors

| Function | Signature | Returns |
|----------|-----------|---------|
| `cube_point` | `(x REAL)` | 1D point |
| `cube_box` | `(lo REAL, hi REAL)` | 1D box |
| `cube_point_nd` | `(x, y, ...)` | n-D point from its coordinates |
| `cube_box_nd` | `(lo..., hi...)` | n-D box, lower corner then upper |
| `cube_add_dim` | `(c cube, lo, hi, ...)` | cube with one more dimension for each lo/hi pair |

```sql
SELECT cube_point(5.0);                -- (5)
SELECT cube_box(1.0, 3.0);            -- (1),(3)
SELECT cube_point_nd(1, 2, 3);         -- (1, 2, 3)
SELECT cube_box_nd(1, 2, 3, 4, 5, 6); -- (1, 2, 3),(4, 5, 6)
SELECT cube_point_nd('1,2,3');         -- (1, 2, 3), same point

-- cube_add_dim extends a stored cube with a new dimension
CREATE TABLE t (c `cube`(32) NOT NULL);
INSERT INTO t VALUES ('(1,2)');
SELECT cube_add_dim(c, 3.0, 4.0) FROM t;  -- (1, 2, 3),(1, 2, 4)
SELECT cube_add_dim(c, 3.0, 4.0, 5.0, 6.0) FROM t;  -- (1, 2, 3, 5),(1, 2, 4, 6)
DROP TABLE t;
```

### Accessors

| Function | Signature | Returns |
|----------|-----------|---------|
| `cube_dim` | `(c cube)` | Number of dimensions (INT) |
| `cube_ll_coord` | `(c cube, n INT)` | Lower-left coordinate n, 1-indexed; NULL if out of range |
| `cube_ur_coord` | `(c cube, n INT)` | Upper-right coordinate n, 1-indexed; NULL if out of range |
| `cube_is_point` | `(c cube)` | 1 if point, 0 if box |
| `cube_coord` | `(c cube, n INT)` | Position n using ll-then-ur indexing; NULL if out of range |

```sql
CREATE TABLE t (c `cube`(3) NOT NULL);
INSERT INTO t VALUES ('(1,2,3),(3,4,5)');
SELECT cube_dim(c) FROM t;                -- 3
SELECT cube_ll_coord(c, 2) FROM t;        -- 2
SELECT cube_ur_coord(c, 2) FROM t;        -- 4
SELECT cube_is_point(c) FROM t;           -- 0 (it's a box)
DROP TABLE t;
```

All non-aggregate functions are deterministic and can be used in CHECK constraints:

```sql
-- Enforce that all stored cubes are 3-dimensional
CREATE TABLE vectors (v `cube`(3) NOT NULL CHECK (cube_dim(v) = 3));

-- Only allow points, not boxes
CREATE TABLE points (p `cube`(32) NOT NULL CHECK (cube_is_point(p) = 1));
```

### Predicates

These replace PostgreSQL's infix operators (`&&`, `@>`, `<@`).

| Function | Returns 1 when... |
|----------|-------------------|
| `cube_overlaps(a, b)` | a and b share any space (touching edges count) |
| `cube_contains(a, b)` | a fully contains b |
| `cube_contained_by(a, b)` | a is fully inside b |

```sql
CREATE TABLE t (a `cube`(1) NOT NULL, b `cube`(1) NOT NULL);
INSERT INTO t VALUES ('(0),(3)', '(2),(5)');
SELECT cube_overlaps(a, b) FROM t;   -- 1 (boxes share the range [2,3])
SELECT cube_contains(a, b) FROM t;   -- 0 (a=(0,3) does not contain b=(2,5))
DROP TABLE t;
```

### Distance Functions

These replace PostgreSQL's distance operators (`<->`, `<#>`, `<=>`). For box inputs, distance is 0 if they overlap — measured between nearest faces otherwise. A distance too large for a `DOUBLE` raises an error (`result out of range`); for `cube_distance` the limit is about 1.3e154, because it sums squares.

| Function | Distance metric |
|----------|----------------|
| `cube_distance(a, b)` | Euclidean (L2) |
| `cube_taxicab_distance(a, b)` | Manhattan (L1) |
| `cube_chebyshev_distance(a, b)` | Chebyshev (L-infinity) |

```sql
CREATE TABLE t (a `cube`(2) NOT NULL, b `cube`(2) NOT NULL);
INSERT INTO t VALUES ('(0,0)', '(3,4)');
SELECT cube_distance(a, b) FROM t;           -- 5
SELECT cube_taxicab_distance(a, b) FROM t;   -- 7
SELECT cube_chebyshev_distance(a, b) FROM t; -- 4
DROP TABLE t;
```

### String Conversion

| Function | Signature | Description |
|----------|-----------|-------------|
| `cube_from_string` | `(s STRING)` | Parse a string literal into a cube value |
| `cube_to_string` | `(c cube)` | Render a cube value as a string |

```sql
SELECT cube_from_string('(1, 2),(3, 4)');  -- (1, 2),(3, 4)
CREATE TABLE t (c `cube`(2) NOT NULL);
INSERT INTO t VALUES ('(1,2),(3,4)');
SELECT cube_to_string(c) FROM t;           -- (1, 2),(3, 4)
DROP TABLE t;
```

### Geometry Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `cube_union` | `(a, b cube)` | Smallest cube containing both |
| `cube_inter` | `(a, b cube)` | Intersection of two cubes |
| `cube_enlarge` | `(c cube, radius REAL, n_dims INT)` | Expand by radius along first n_dims dimensions |
| `cube_subset` | `(c cube, d1, d2, ...)` | Extract and optionally reorder dimensions, counting from 1 |

```sql
CREATE TABLE t (a `cube`(3) NOT NULL, b `cube`(3) NOT NULL);
INSERT INTO t VALUES ('(1,1,1),(3,3,3)', '(2,2,2),(5,5,5)');
SELECT cube_union(a, b) FROM t;          -- (1, 1, 1),(5, 5, 5)
SELECT cube_inter(a, b) FROM t;          -- (2, 2, 2),(3, 3, 3)
SELECT cube_enlarge(a, 1.0, 2) FROM t;  -- (0, 0, 1),(4, 4, 3)
SELECT cube_subset(a, 3, 1) FROM t;     -- (1, 1),(3, 3)
DROP TABLE t;
```

### Aggregate Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `cube_agg` | `(c cube)` | Bounding box of all cube values in the group |
| `cube_scalar_agg` | `(x REAL)` | Bounding box (1D interval) across all scalar values in the group |

```sql
-- Bounding box of a set of cubes
CREATE TABLE regions (r `cube`(32) NOT NULL);
INSERT INTO regions VALUES ('(1, 1),(3, 3)');
INSERT INTO regions VALUES ('(2, 2),(5, 4)');
SELECT cube_to_string(cube_agg(r)) FROM regions;  -- (1, 1),(5, 4)
DROP TABLE regions;

-- 1D interval spanning a set of scalars
SELECT cube_scalar_agg(x) FROM (
  SELECT 1.0 AS x UNION ALL SELECT 5.0 UNION ALL SELECT 3.0
) t;  -- (1),(5)
```

Both return NULL for empty groups. `cube_agg` takes its dimension from the
input column, so its result composes with `cube_to_string` and the accessor
functions. `cube_scalar_agg` builds a cube from plain REAL input and carries no
dimension parameter, so wrapping it in `cube_to_string` (or `cube_dim`,
`cube_ll_coord`, ...) raises ERROR 3219; select it directly instead.

### Input Format

All PostgreSQL cube string formats are accepted:

| Format | Example | Result |
|--------|---------|--------|
| Bare scalar | `'5'` | `(5)` — 1D point |
| Parenthesized | `'(5)'` | `(5)` — 1D point |
| Comma-separated | `'1,2,3'` | `(1, 2, 3)` — 3D point |
| Single corner | `'(1,2,3)'` | `(1, 2, 3)` — 3D point |
| Two corners | `'(1,2),(3,4)'` | `(1, 2),(3, 4)` — 2D box |
| Bracket notation | `'[(1,2),(3,4)]'` | `(1, 2),(3, 4)` — 2D box |
Corners are normalized so lower-left ≤ upper-right on each dimension. `'(3,4),(1,2)'` stores as `(1, 2),(3, 4)`.

NaN and Inf are rejected in all string-parsing paths. The error code depends on
where the rejection happens: `cube_from_string` and `cube_point_nd` on a literal
raise ERROR 3219, `cube_box_nd` raises ERROR 3200, and a non-finite coordinate
inserted through a cube column raises ERROR 1366.

### Comparison and Ordering

Cube values are compared dimension by dimension, up to the larger of the two
dimensionalities. At each dimension the lower-left coordinate is compared first, then
the upper-right. A cube with fewer dimensions is zero-extended: both corners read as
`0` for the dimensions it does not have.

Dimensionality is part of a cube's identity. If every extended coordinate ties, the
cube with fewer dimensions sorts first, and two values are equal only when their
dimensionality is also equal. So `(1, 2)` sorts before `(1, 2, 0)` and the two are
distinct — they do not collapse together under `ORDER BY`, `GROUP BY`, or
`COUNT(DISTINCT ...)`.

```sql
CREATE TABLE t (c `cube`(3) NOT NULL);
INSERT INTO t VALUES ('(1,2)'), ('(1,2,0)');
SELECT cube_to_string(c) FROM t ORDER BY c;
-- (1, 2)
-- (1, 2, 0)
SELECT COUNT(DISTINCT c) FROM t;
-- 2
```

### R-tree Index (preview)

An R-tree index makes nearest-neighbour queries read only the part of the
table near the query, instead of every row. It returns exact results, in the
same order as the distance function.

The index uses VillageSQL's preview index and storage capabilities, so it is
built only on request, and an extension built with it installs only when
preview extensions are allowed:

```bash
cmake .. -DVillageSQL_BUILD_DIR=/path/to/villagesql/build -DVSQL_CUBE_RTREE=ON
```

It needs a VillageSQL server newer than 0.0.9: it depends on
villagesql-server#1645 and #1693, which are not in a release yet.

```sql
SET PERSIST vsql_allow_preview_extensions = ON;
INSTALL EXTENSION vsql_cube;

CREATE TABLE t (id INT PRIMARY KEY, c `cube`(3) NOT NULL);
CREATE INDEX idx_c ON t (c) USING EXTENDED(vsql_cube.rtree);

SELECT id FROM t ORDER BY cube_distance(c, '(1,2,3)') LIMIT 10;
```

Create the index before the table has rows. The server cannot yet build an
index over existing rows, so `CREATE INDEX` on a table that has rows, `ALTER
TABLE ... ADD INDEX` and a table rebuild are not supported (see
[L4](#l4-index-covers-nearest-neighbour-queries-only)).

Each index serves one distance function, chosen by the profile named after the
column (the default is `cube_rtree_l2`):

| Profile | Serves |
|---------|--------|
| `cube_rtree_l2` | `ORDER BY cube_distance(c, q) LIMIT k` |
| `cube_rtree_l1` | `ORDER BY cube_taxicab_distance(c, q) LIMIT k` |
| `cube_rtree_linf` | `ORDER BY cube_chebyshev_distance(c, q) LIMIT k` |

```sql
CREATE INDEX idx_l1 ON t (c cube_rtree_l1) USING EXTENDED(vsql_cube.rtree);
```

The query must order by the distance function alone, ascending, with a
`LIMIT`. Rows whose cube is NULL are not in the index, so an index scan does not
return them. An index scan returns a row whose distance is too large for a
`DOUBLE` last, and does not raise the `result out of range` error that the
distance function raises.

## Testing

See [TESTING.md](TESTING.md) for build, install, and test-run instructions.
The R-tree test, `cube_rtree`, runs only against an extension built with
`-DVSQL_CUBE_RTREE=ON` and is skipped otherwise. `vsql_cube` runs against
either build.

## Known Limitations

These limitations reflect current VEF capabilities or explicit design choices in this extension. Each entry describes the constraint, what it means in practice, any workaround the code uses, and the VEF API that would resolve it.

### L1: Per-Row Variable-Length Storage

**Impact:** A `cube(n)` column stores exactly `8 + 2*n*8` bytes per row regardless of the cube's actual dimensionality. A 3-dim cube stored in a `cube(100)` column uses the same 1608 bytes as a 100-dim cube. Choose `n` to match your actual data to avoid waste.

VEF supports parameter-driven storage sizes via `resolve_params_fn()`: `cube(5)` columns use 88 bytes per row, `cube(32)` uses 520, `cube(100)` uses 1608. The maximum is 100 dimensions (matching PostgreSQL's cube extension). An explicit N is always required — bare `cube` without N is rejected by the server.

### L2: No Infix Operator Syntax

**Impact:** Queries use named functions instead of PostgreSQL's infix operators. The functionality is identical — only the syntax differs. Code ported from PostgreSQL needs mechanical substitution.

VEF does not provide a custom operator registration API. PostgreSQL's cube operators map to named functions:

| PostgreSQL operator | This extension |
|--------------------|----------------|
| `a && b` | `cube_overlaps(a, b)` |
| `a @> b` | `cube_contains(a, b)` |
| `a <@ b` | `cube_contained_by(a, b)` |
| `a <-> b` | `cube_distance(a, b)` |
| `a <#> b` | `cube_taxicab_distance(a, b)` |
| `a <=> b` | `cube_chebyshev_distance(a, b)` |

### L3: No Array Input Type Support

**Impact:** small. VEF VDFs cannot accept an array-typed parameter, so the constructors take the coordinates as separate arguments instead. Code ported from PostgreSQL drops the `ARRAY[...]` wrapper at the call site.

| PostgreSQL | vsql-cube |
|------------|----------------|
| `cube(ARRAY[1.0,2.0,3.0])` | `cube_point_nd(1.0, 2.0, 3.0)` |
| `cube(ARRAY[1.0], ARRAY[3.0])` | `cube_box_nd(1.0, 3.0)` |
| `cube_subset(c, ARRAY[2,1])` | `cube_subset(c, 2, 1)` |

Each argument may also be a comma-separated string, and the lists join end to
end, so `cube_point_nd('1,2', 3)` is the same point as `cube_point_nd(1, 2, 3)`.
Pass a string when the coordinates live in a column: separate arguments cannot
express that, because SQL fixes the argument count when it parses the
statement.

### L4: Index Covers Nearest-Neighbour Queries Only

**Impact:** The [R-tree index](#r-tree-index-preview) serves `ORDER BY <distance>(c, q) LIMIT k`. Range and containment queries (`WHERE cube_contains(c, q)`, `cube_overlaps`, `cube_contained_by`) still read every row, and so does a nearest-neighbour query without the index or on a build without `-DVSQL_CUBE_RTREE=ON`. The index can only be created on an empty table: `CREATE INDEX` on a table that has rows, `ALTER TABLE ... ADD INDEX` and a table rebuild are not supported yet.

**What VEF would need:** The optimizer to use index profile functions of kind RESTRICT in `WHERE` conditions. The index ABI already declares the kind; the server does not use it yet. For existing rows, the server to build a custom index without a mapping B-tree over a table's rows.

## Troubleshooting

**Extension not found after installation:**
- Verify the VEB file is in the server's `veb_dir` (`SHOW VARIABLES LIKE 'veb_dir';`)
- Extension names use underscores: `INSTALL EXTENSION vsql_cube` (not `vsql-cube`)

**`cube` column DDL fails:**
- `cube` is a MySQL reserved word. Always backtick-quote it and include an explicit dimension: `` `cube`(32) ``
- Bare `` `cube` `` without a dimension parameter is not supported — the server requires an explicit N

**"cannot determine type parameters for vsql_cube.cube" error:**
- The server infers the cube's dimension parameter (`N` in `cube(N)`) from column metadata. When a cube value comes from a VDF constructor rather than a column, no metadata is available. Store the cube in a column and operate on it from there — this is the normal usage pattern. Example: `INSERT INTO t VALUES ('(1,2,3)'); SELECT cube_dim(c) FROM t;`

## Reporting Bugs and Requesting Features

File issues at [github.com/villagesql/villagesql-server/issues](https://github.com/villagesql/villagesql-server/issues). Include:
- A description of the problem or feature request
- Reproduction steps (SQL and version)
- Expected vs. actual output
- Your VillageSQL version (`SELECT VERSION();`)

## Contact

- **Discord**: [discord.gg/KSr6whd3Fr](https://discord.gg/KSr6whd3Fr)
- **GitHub Issues**: [github.com/villagesql/villagesql-server/issues](https://github.com/villagesql/villagesql-server/issues)
- **GitHub Discussions**: [github.com/villagesql/villagesql-server/discussions](https://github.com/villagesql/villagesql-server/discussions)

## License

GPL-2.0. See the license header in source files for details.
