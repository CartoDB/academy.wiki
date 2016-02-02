
## Course 1 (Beginner)
1. [x] Using CartoDB to learn SQL and PostGIS
    + Tables, columns, rows
    + SQL tab  --> SELECT, FROM, *, table name
    + Filter tab --> =, <, >, <> or !=, ILIKE, IN, NOT; Using alone and multiple together (AND, OR)
    + Using SQL to modify table
    + the\_geom, cartodb\_id, the\_geom\_webmercator
    + ORDER BY, LIMIT
    + Basic PostGIS functions

2. [x] Basic Operations in PostGIS
    + Some PostGIS
        + ST_Buffer
        + ST_Distance
        + ST_Intersects
        + ST_Clip
        + ST_MakeLine

3. [ ] JOINs -- references: [boundless](http://workshops.boundlessgeo.com/postgis-intro/joins.html)
    + Aggregrate functions and GROUP BY
    + Different types of JOINs
        - inner join (implicit)
        - left joins
        - etc.
    + Nested queries, AS
    + UPDATE, SET, DELETE

4. [ ] Geocoder API Lesson
    + `UPDATE table set the_geom = cdb_geocoder_blah(...) WHERE awesome_column = 'paris'`
4. [ ] Open to suggestions
    + Intersection
    + Left joins
    + 

## Course 2 (Intermediate)

1. [ ] Speeding up queries with indexes. More info [here](http://www.postgresql.org/docs/current/static/indexes-intro.html)
2. [ ] windows, ctes plusses and minusses

## Course 3 (Advanced)

1. [ ] Writing PL/pgSQL functions
    + Basic function syntax
    + Reusing them for later

## Ideas ready to be sorted
- what is basic way to use intersection
- how to put together a good performing query?
- indexes how do they work?
- creating 'calculated columns'
- creating 'pretty label' columns