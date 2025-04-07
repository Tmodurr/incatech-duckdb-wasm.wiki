# Geoparquet
As of version 1.1 duckdb reads and writes GeoParquet natively, as long as you have the [spatial extension](https://duckdb.org/docs/extensions/spatial/overview.html) installed. You can confirm this by reading the 'geoparquet' file back into duckdb and check there is a column with data type of `geometry`.

```
-- read csv and specify tricky col dtytpes, create geom from lng,lat and export to geoparquet  

INSTALL SPATIAL;
LOAD SPATIAL;

COPY (SELECT *, ST_Point(longitude, latitude) AS GEOMETRY FROM read_csv('FCC_Active_BSL_06302024_rel_5.csv', types = {'location_id': 'BIGINT', 'zip':'VARCHAR', 'zip_suffix':'VARCHAR', 'county_geoid':'VARCHAR', 'block_geoid':'VARCHAR', 'h3_9':'VARCHAR','fcc_rel':'VARCHAR', 'latitude':'DECIMAL(11,8)', 'longitude':'DECIMAL(11,8)'})) TO 'zzz' (FORMAT 'parquet', COMPRESSION 'zstd', ROW_GROUPS_PER_FILE '100');
```
Simpler statement to get the hang of it:
```
-- create geom column
SELECT location_id, ST_Point(longitude, latitude) AS GEOMETRY from read_csv('FCC_Active_BSL_06302024_rel_5.csv';
```

## Spatial Optimization in DuckDB v1.1 / 1.2
Right now it looks like the [st_hilbert](https://duckdb.org/docs/stable/extensions/spatial/functions#st_hilbert) function is all there is to spatially order your data. Eventually in future versions of the DuckDB Spatial extension may support things like `ST_GeoHash` but not at the 1.2 version.  

ST_Hilbert looks something like this:  
```
COPY (SELECT * FROM ps ORDER BY 
      ST_Hilbert(geometry, ST_Extent(ST_MakeEnvelope(-180, -90, 180, 90))
   TO 'ps-sorted.parquet'  (FORMAT 'parquet', COMPRESSION 'zstd');
```
Note you'll have to set the bounds appropriately depending on the spatial extent of your dataset.  
```
SELECT st_extent(ST_Extent_Agg(COLUMNS(geometry)))::BOX_2D
```
or all in 1 go:  
```
SELECT *
    FROM ps
    ORDER BY st_hilbert(
        geometry,
        (
            SELECT st_extent(ST_Extent_Agg(COLUMNS(geometry)))::BOX_2D
            FROM ps
        )
    );
```
 