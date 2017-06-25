## Optimizations
- check if one table is split upon several nodes or if tables are standalone for each node
--> Furthermore, check if random row access is always exclusively remote or local
- 100cols for each table
- Put randomization within while loop to counter caching from google benchmarks
- more entries for each col, since 1Mil. is too fast

Ansprechpartner: Robert Schmid

## Hash join on two tables
Ansprechpartner: Lawrence Benson

## Make number of joined values fixed in order to allow better benchmarking
- set a fixed number of values which occur in both tables, which are to be joined

Ansprechpartner: Niklas Hoffmann

## Plot data
Ansprechpartner: Willi Gierke, Robert Stark

### Local vs Remote
Minimum table setup: 100Cols, 1Mio. Entries

Sequential cols: access 1, 2, 4, 8 cols
Random rows:     access 10, 100, 1000 rows

Bonus: more table entries
Keep cache in mind (keep it big enough)