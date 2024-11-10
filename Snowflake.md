# Notes

# Architecture

Snowflake’s architecture is a hybrid of traditional **shared-disk and shared-nothing database** architectures. Similar to **shared-disk architectures**, Snowflake uses a **central data repository for persisted data **that is accessible from all compute nodes in the platform. But similar to **shared-nothing architectures**, Snowflake processes queries using **MPP (massively parallel processing) compute clusters** where each node in the cluster stores a portion of the entire dataset locally

 
## Shared Nothing (SN) Architecture
> In SNA, each node (or server) in the system has its own private resources—CPU, memory, and disk storage. Nodes operate 
  independently, and there’s no single point of contention for data access, making this architecture highly scalable.
  EG - Amazon Redshift 

## Shared Disk (SD) Architecture
> In a Shared Disk architecture, multiple nodes share a common storage system. All nodes have access to the same disk storage, but each node has its own CPU and memory. This configuration enables flexible processing, as any node can work on any data at any time.
  EG - Oracle RAC


 
