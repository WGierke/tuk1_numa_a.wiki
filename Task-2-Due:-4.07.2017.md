In a second step implement a nested loop join on two tables.
Again measure the execution time in different settings, when both tables are stored in local memory, when both tables are remote, when one table is local and the other is one is remote. 
Should the table from remote memory be copied over to local memory, before executing the join? What influence does the size of the tables have on this decision (e.g., large table of entries gets joined with small fact table)? Where should we execute the join?

As a minimum consider two tables, a large table with 100 Integer-columns and 1 million entries and a smaller fact table with 10 Integer-columns and 10,000 entries that are joined via a foreign key relationship on one of the columns ( the join columns’ values have to be in the same range, e.g. 1 to 10,000 [for Integer values] )

Bonus: How do your measurements scale with an increased number of entries in each of the tables? 

Deliverable: We expect an executable that we can execute, compiles & runs the benchmarks and plots the according results into box-plot graphs (pdf).
