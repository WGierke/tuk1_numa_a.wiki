## Optimizations
- check if one table is split upon several nodes or if tables are standalone for each node
--> Furthermore, check if random row access is always exclusively remote or local
- 100cols for each table
- Put randomization within while loop to counter caching from google benchmarks
- more entries for each col, since 1Mil. is too fast

Ansprechpartner: Robert Schmid

## Hash join on two tables
Ansprechpartner: Lawrence Benson

## Allow for a fixed distinct number of values in smaller table to find a partner in large table
- set a fixed number of values which occur in both tables, which are to be joined

Ansprechpartner: Niklas Hoffmann

## Plot data
Ansprechpartner: Willi Gierke, Robert Stark