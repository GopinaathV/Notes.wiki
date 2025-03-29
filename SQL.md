### Index

* Speed up query runtime by ordering or rearranging the entire table data

### Types of Index
* **Clustered Index** 
   * Data is physically sorted according to the indexed column(s).
   * There can only be one clustered index per table.
   * Use a clustered index on primary keys or columns frequently used in ORDER BY.(Range queries)

* **Non-Clustered Index** 
   * Does not change the physical order of rows.
   * Uses a pointer to access actual data.
   * Can have multiple non-clustered indexes per table.
   * Use a non-clustered index for search-heavy columns (WHERE, JOIN conditions).





