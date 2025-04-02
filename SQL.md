### ACID Properties
* **Atomicity**: Ensures that each database transaction is treated as a single, indivisible unit, which either completes fully or does not happen at all. If any part of the transaction fails, the entire transaction is rolled back, maintaining the database's integrity.​

* **Consistency**: Guarantees that a transaction transforms the database from one valid state to another valid state, adhering to all predefined rules, constraints, and cascades. This ensures that the database remains accurate and reliable before and after the transaction.​

* **Isolation**: Ensures that concurrent transactions operate independently, without interference. Each transaction's intermediate operations are invisible to other transactions, preventing data anomalies and ensuring that transactions appear to execute sequentially.​

* **Durability**: Once a transaction is committed, its changes are permanent, even in the event of a system failure. This means that the results of the transaction are stored securely and will not be undone.

### Normalisation

![image](https://github.com/user-attachments/assets/e1f3ae4f-f4f0-403a-b12e-ced20273af51)

**Key vs Non-key attributes**
Key - Value that can uniquely identify an record. Either can be primary or composite key <br>
Non-Key - Value that adds value to the key attributes. Eg-Name,Age <br>

**Determinant** - Attribute or set of attributes that helps in finding another attribute/value.<br>
Using Name + Department we can get Salary value <br>
Eg - Primary key, Composite key


* **1NF** - Ensures atomic values <br>
Rules:
    * All columns should be atomic values
    * Each column should contain values of single data type
    * Each record shoulld be unique

* **2NF** - Removes partial dependency <br>
A table is in 2NF if:
     * Should be in 1NF
     * All non-key attributes must depend on the entire primary key, not just part of it.
![image](https://github.com/user-attachments/assets/af81a53d-7b39-47b7-a43a-9681a8e80c19)
![image](https://github.com/user-attachments/assets/497751b2-5f3d-4239-bde6-1a175a8f53b7)

* **3NF** - Removes transitive dependency <br>
Rules:
     * Should be in 2NF
     * No transitive dependency (non-key attribute should be dependant on only primary key)
![image](https://github.com/user-attachments/assets/40a20454-3df2-4a57-9b8a-63cfa186a65d)
![image](https://github.com/user-attachments/assets/68614f00-c963-499c-9df4-686350624e0c)


* **3.5NF** - Boyce-Codd Normal Form <br>
   Handle cases where 3NF still allows anomalies due to overlapping candidate keys.
Rules:
    * Must be in 3NF.
    * Every determinant must be a candidate key.
![image](https://github.com/user-attachments/assets/c22dbf26-7337-45ab-8d23-c0cb18efaa82)
![image](https://github.com/user-attachments/assets/e3ce5955-09e3-4382-bc96-e51c84783ee5)


* **4NF** - Remove independent multi-valued dependency
Rules:
   * Must be in BCNF.
   * No multi-valued dependencies (MVD)
![image](https://github.com/user-attachments/assets/48d3e50b-0e2b-42a8-a70b-c256cda35b88)


* **5NF** - Handle join dependency



### Log in Database
* A log is a sequence of records that document the operations performed during database transactions. 
* Logs are stored in a log file for each transaction, providing a mechanism to recover data in the event of a failure. 
* Checkpointing is a process used in DBMS to streamline the recovery procedure after a system crash by reducing the amount of log data that needs to be examined. It helps save the current state of the database and active transactions to make recovery faster and more efficient.
For example: <checkpoint L> means the database state and the list of active transactions (L) were saved.

### Type of joins that db uses at backend
* **Sort-Merge Join (SMJ)**
Sort both tables on the join key, then merge them by scanning in sorted order.
<br>
   Steps:<br>
       * Sorting - If tables are not already sorted, sort them on the join key.
       * Merge Scan - Compare rows from both tables and merge matching ones.
<br>
Pros:
* ✅ Efficient for large sorted datasets.
* ✅ Handles range joins (>=, <=) better than Hash Join.
* ✅ Works well when indexes exist.

Cons:
* ❌ Sorting adds overhead if data is unsorted.
* ❌ More disk I/O than Hash Join.


* **Hash Join (HJ)**
Build a hash table for the smaller table in memory, then probe it with the larger table for matches.
<br>
  Steps:<br>
     * Build Phase - Create a hash table on the smaller table’s join column.
     * Probe Phase - Scan the larger table and check for matches using the hash table.
<br>
Pros:
* ✅ Fastest for equi-joins (=) if memory is available.
* ✅ No sorting required.
* ✅ Works well with large datasets.
<br>
Cons:
* ❌ Uses a lot of memory (if dataset is large, might spill to disk).
* ❌ Doesn't work well for range conditions (>=, <=).

* **Nested Loop Join (NLJ)**
For each row in the outer table, scan all rows in the inner table and find matching records.<br>
   Types of Nested Loop Join:<br>
   * Brute Force NLJ: Scan each row in A, then check all rows in B → O(N × M) complexity. 
   * Indexed NLJ: If an index exists on B, use it to look up matches → O(N log M) complexity.
<br>
Pros:
* ✅ Simple to implement.
* ✅ Works for any type of join condition.
* ✅ Indexed NLJ is efficient for small datasets.
<br>
Cons:
* ❌ Slowest for large datasets without indexes.
* ❌ High CPU and I/O cost if brute-force approach is used.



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





