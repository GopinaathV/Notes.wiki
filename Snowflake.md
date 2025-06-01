## Architecture

Snowflake’s architecture is a hybrid of traditional **shared-disk and shared-nothing database** architectures. Similar to **shared-disk architectures**, Snowflake uses a **central data repository for persisted data** that is accessible from all compute nodes in the platform. But similar to **shared-nothing architectures**, Snowflake processes queries using **MPP (massively parallel processing) compute clusters** where each node in the cluster stores a portion of the entire dataset locally

> In SNA, each node (or server) in the system has its own private resources—CPU, memory, and disk storage. Nodes operate 
  independently, and there’s no single point of contention for data access, making this architecture highly scalable.\
  EG - Amazon Redshift 

> In a Shared Disk architecture, multiple nodes share a common storage system. All nodes have access to the same disk storage, but each node has its own CPU and memory.which  This configuration enables flexible processing, as any node can work on any data at any time.\
  EG - Oracle RAC

![alt ><](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Architecture.png)

Snowflake Architecture consist of 3 layers
* **Database storage layer**
  > When data is loaded into Snowflake, Snowflake reorganizes that data into its internal optimized, compressed, columnar format. Snowflake stores this 
    optimized data in cloud storage.
  > All data are managed by snowflake, so end user can view the data only through queries  

* **Query processing layer**
  > Query execution is performed in this layer. 
  > For query execution snowflake use VWs (Virtual warehouse) which are MPP cluster nodes managed by the cloud provider

* **Cloud service layer**
  > In this layer multiple services are tied all together to different snowflake components in order to perform tasks like auth login to optimizing 
    queries.\
    Services managed in this layer includes :  
    > 1. Authentication
    > 2. Infrastructure management
    > 3. Metadata management
    > 4. Query parsing and optimization
    > 5. Access control 

## Caching
 Why caching? <br>
* In cloud data warehousing environments, the cost of operations is a critical factor. Data storage, data transfer, and computational resources all contribute to expenses. Efficient resource usage is essential to keep costs in check. <br>
* Query performance refers to the time it takes for a query to execute and return results. In traditional DWs, complex queries, especially those involving large datasets, can take a significant amount of time to complete. <br>
* Caching is like having a fast-access memory for your data. It allows you to store and retrieve frequently accessed data quickly, which can significantly speed up query performance. <br>

In Snowflake, there are three primary types of caches that enhance query performance: <br>
**_1. Query Result Cache_** <br>
   In this cache Snowflake stores the results of previously executed queries, making them readily available for future queries.  
**Conditions**: <br>
   * Data in tables should be unchanged and no modification to the tables used in the query. <br>
   * Query should syntactically match. Variation like reordering column name, re-clustering, using lower keywords will restrict the use of this cache<br>

**_2. Metadata Cache <br>_**
  Stores the metadata information about tables like DDL, total records, min/max per each column

**_3. Virtual Warehouse Cache (or Local Disk Cache)_** <br>
  Stores data locally at the VW memory space, that is used when same data need to be queried.

![alt ><](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Cache.png)

## Micro partitions and data pruning

All data in Snowflake tables is automatically divided into micro-partitions, which are contiguous units of storage. Each micro-partition contains between 50 MB and 500 MB of uncompressed data. **Groups of rows in tables are mapped into individual micro-partitions, organized in a columnar fashion**. This size and structure allows for extremely granular pruning of very large tables, which can be comprised of millions, or even hundreds of millions, of micro-partitions.

**Advantages of Micro partitions** <br>
* Unlike static partitions in traditional DB, Snowflake automatically derives the micro partitions.
* Size of each partition range from 50Mb to 500Mb which can result in faster query performance cuz of faster query pruning.
* Micro-partitions can overlap in their range of values, which, combined with their uniformly small size, helps prevent skew. 

**Impacts of Micro partitions** <br>
* Query pruning <br>
* DML updates 

![alt ><](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Clustering.png)

The table consists of 24 rows stored across 4 micro-partitions, with the rows divided equally between each micro-partition. Within each micro-partition, the data is sorted and stored by column, 
which enables Snowflake to perform the following actions for queries on the table:
* First, prune micro-partitions that are not needed for the query.
* Then, prune by column within the remaining micro-partitions.

For more info on clustering depth - ([refer this](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions))

### Snowpipe

### Streams

### Tasks

### Dynamic tables





 






 
  


 
