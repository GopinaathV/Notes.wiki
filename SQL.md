### ACID Properties
* **Atomicity**: Ensures that each database transaction is treated as a single, indivisible unit, which either completes fully or does not happen at all. If any part of the transaction fails, the entire transaction is rolled back, maintaining the database's integrity.​

* **Consistency**: Guarantees that a transaction transforms the database from one valid state to another valid state, adhering to all predefined rules, constraints, and cascades. This ensures that the database remains accurate and reliable before and after the transaction.​

* **Isolation**: Ensures that concurrent transactions operate independently, without interference. Each transaction's intermediate operations are invisible to other transactions, preventing data anomalies and ensuring that transactions appear to execute sequentially.​

* **Durability**: Once a transaction is committed, its changes are permanent, even in the event of a system failure. This means that the results of the transaction are stored securely and will not be undone.

### Normalisation

![image](https://github.com/user-attachments/assets/e1f3ae4f-f4f0-403a-b12e-ced20273af51)


* **1NF**
* **2NF**
* **3NF**
* **3.5NF**
* **4NF**
* **5NF**


### Log in Database
* A log is a sequence of records that document the operations performed during database transactions. 
* Logs are stored in a log file for each transaction, providing a mechanism to recover data in the event of a failure. 
* Checkpointing is a process used in DBMS to streamline the recovery procedure after a system crash by reducing the amount of log data that needs to be examined. It helps save the current state of the database and active transactions to make recovery faster and more efficient.
For example: <checkpoint L> means the database state and the list of active transactions (L) were saved.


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





