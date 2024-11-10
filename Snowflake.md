## Architecture

Snowflake’s architecture is a hybrid of traditional **shared-disk and shared-nothing database** architectures. Similar to **shared-disk architectures**, Snowflake uses a **central data repository for persisted data** that is accessible from all compute nodes in the platform. But similar to **shared-nothing architectures**, Snowflake processes queries using **MPP (massively parallel processing) compute clusters** where each node in the cluster stores a portion of the entire dataset locally

> In SNA, each node (or server) in the system has its own private resources—CPU, memory, and disk storage. Nodes operate 
  independently, and there’s no single point of contention for data access, making this architecture highly scalable.
  EG - Amazon Redshift 

> In a Shared Disk architecture, multiple nodes share a common storage system. All nodes have access to the same disk storage, but each node has its own CPU and memory.which  This configuration enables flexible processing, as any node can work on any data at any time.
  EG - Oracle RAC

![](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Architecture.png)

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
    queries. 
    Services managed in this layer includes :  
    > 1. Authentication
    > 2. Infrastructure management
    > 3. Metadata management
    > 4. Query parsing and optimization
    > 5. Access control 


 
