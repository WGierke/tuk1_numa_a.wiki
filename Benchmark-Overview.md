## Baseline:
 - Table with 100 columns (32-bit int) and 1M entries

## Sequential Access (OLAP)
 - Parameter 1: Number of read columns (1, 2, 4, 8)
 - Parameter 2: Number of remote columns (1, 2, 4, 8)
 - (4 x 4 = 16 Benchmarks in total) 

## Random Access (OLTP)
Fixed Number of selected columns (e.g. 8)

 - Parameter 1: Number projected rows (10, 100, 1000)
 - Parameter 2: Number of remote columns (1, 2, 4, 8)
 - Parameter 3: Numer of entries in table (1M, 2M, 4M)
 - (3 x 4 x 3 = 36 Benchmarks in total) 