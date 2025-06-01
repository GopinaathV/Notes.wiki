# ❄️ Snowflake Architecture

## 📐 Architecture Overview

Snowflake’s architecture is a hybrid of traditional **shared-disk** and **shared-nothing** database architectures.

- Like **shared-disk**, Snowflake uses a **central data repository** for persisted data accessible from all compute nodes.
- Like **shared-nothing**, Snowflake uses **MPP (Massively Parallel Processing)** compute clusters where each node processes a portion of the data independently.

> In a **Shared-Nothing Architecture (SNA)**, each node (or server) has its own private resources—CPU, memory, and disk storage. Nodes operate independently, enabling scalability and fault tolerance.  
> **Example:** Amazon Redshift

> In a **Shared-Disk Architecture**, multiple nodes share a common storage system but have independent CPU and memory. This allows flexible access to data by any node.  
> **Example:** Oracle RAC

![Snowflake Architecture](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Architecture.png)

---

## 🧱 Snowflake Architecture Layers

Snowflake consists of **3 core layers**:

### 1. **Database Storage Layer**
- Data is reorganized and stored in a **compressed, optimized, columnar format**.
- Data is stored in **cloud storage** and is **fully managed by Snowflake**.
- End users access data only via **SQL queries**.

### 2. **Query Processing Layer**
- Executes queries using **Virtual Warehouses (VWs)**.
- VWs are clusters of compute nodes that use **MPP (Massively Parallel Processing)**.
- VWs are managed by Snowflake but run on cloud infrastructure.

### 3. **Cloud Services Layer**
- Coordinates all components and operations of Snowflake.
- Manages services like:
  1. Authentication & Authorization
  2. Infrastructure Management
  3. Metadata Management
  4. Query Parsing & Optimization
  5. Access Control

---

## ⚡ Caching in Snowflake

### Why Caching?

- Reduces **query latency**.
- Optimizes **resource usage** in cloud environments where computation is metered.
- Improves **cost efficiency**.

### Types of Caches in Snowflake

#### 1. **Query Result Cache**
- Stores results of previously executed queries.
- Results are reused if:
  - Underlying table data hasn’t changed.
  - The query is exactly the same (no reordering, case changes, or reformatting).

#### 2. **Metadata Cache**
- Stores metadata such as:
  - Table DDL
  - Row count
  - Column min/max values

#### 3. **Virtual Warehouse Cache (Local Disk Cache)**
- Stores data blocks in the memory/storage layer of a VW.
- Helps with repeated scans of the same data in a session.

![Snowflake Cache](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Cache.png)

---

## 📦 Micro-Partitions and Data Pruning

Snowflake automatically divides table data into **micro-partitions**, which are contiguous blocks of storage.

- Each micro-partition holds **50 MB to 500 MB** of uncompressed data.
- Data is **columnar** and **sorted** within partitions.
- Micro-partitions enable **highly efficient pruning** and parallel processing.

### 🔍 Advantages of Micro-Partitions

- **Automatically managed** – no manual partitioning needed.
- **Fine-grained size** – supports high performance for large tables.
- **Overlapping values** – reduces data skew and supports optimized filtering.

### 🔄 Impacts of Micro-Partitions

- **Query pruning** – Only relevant micro-partitions are scanned.
- **DML operations** – Updates are handled efficiently using partition rewriting.

![Snowflake Clustering](https://github.com/GopinaathV/Notes/blob/main/img/SNF_Clustering.png)

The example above shows 24 rows spread across 4 micro-partitions:

- Data is sorted and stored by column within each micro-partition.
- Snowflake can:
  - Prune partitions not relevant to the query.
  - Further prune by column within remaining partitions.

👉 For more on clustering depth and pruning logic, refer: [Snowflake Docs - Clustering on Tables](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions)

# ❄️ Snowpipe 

## 📌 What is Snowpipe?

**Snowpipe** is a continuous data ingestion service in **Snowflake** that allows **automatic loading** of data from files as soon as they are available in a **staging location** (like Amazon S3, Azure Blob Storage, or Google Cloud Storage).

> It is a **serverless** and **micro-batch** ingestion process, meaning it loads small batches of data automatically without needing manual intervention.

---

## 🚀 Key Features

- **Auto-Ingestion**: Supports event notifications (e.g., S3 event, Azure event grid) for near real-time loading.
- **Serverless**: No infrastructure management required.
- **Micro-Batch Processing**: Efficient, low-latency ingestion.
- **Pay-Per-Use**: Charges are based on the number of rows loaded.

---

## 🔄 How Snowpipe Works

### 1. **Data is dropped** into a stage (external or internal).
### 2. **Event notification** (optional) triggers Snowpipe.
### 3. **Snowpipe copies** new data from stage into a Snowflake table.
### 4. **Metadata is maintained** to avoid reloading same files.

---

## 📂 Supported Stages

| Stage Type     | Description                                  |
|----------------|----------------------------------------------|
| Internal Stage | Managed within Snowflake                     |
| External Stage | S3, Azure Blob, GCS - supports notifications |

---

## ⚙️ Components Involved

| Component           | Description                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **Pipe**            | An object in Snowflake that defines the COPY INTO command for Snowpipe.     |
| **Stage**           | The location where files are stored before being loaded.                    |
| **Event Notification** | (Optional) Triggers ingestion when new files are available.               |
| **COPY INTO**       | SQL command used under the hood by the pipe.                                |

---

## 🛠️ Syntax Example

```sql
CREATE OR REPLACE PIPE my_pipe
AS
COPY INTO my_table
FROM @my_s3_stage
FILE_FORMAT = (TYPE = 'CSV' FIELD_OPTIONALLY_ENCLOSED_BY='"');
```

> This pipe will monitor the `@my_s3_stage` and load new files into `my_table` using the defined file format.

---

## 🔁 Manual vs Auto Ingestion

| Mode            | Trigger                                   | Use Case                                         |
|------------------|-------------------------------------------|--------------------------------------------------|
| Manual Snowpipe  | Call `REST API` or `SYSTEM$PIPE_FORCE_RESUME` | When event notifications are not set up          |
| Auto Ingestion   | Event-based (e.g., S3 Event Notification) | Near real-time, automated ingestion preferred    |

---

## 📊 Monitoring & Logging

- **Query History**: Shows COPY operations.
- **Metadata Tables**: `LOAD_HISTORY` to track load status.
- **ACCOUNT_USAGE / INFORMATION_SCHEMA** views for observability.

---

## ✅ Best Practices

- Use **auto-ingest** with event notifications for real-time needs.
- Keep file sizes small (~100MB or less) for optimal performance.
- Use **metadata columns** (`filename`, `metadata$filename`) to handle duplicates or audit.

# 🔁 Snowflake Streams & Tasks

---

## 📘 Overview

Snowflake’s **Streams** and **Tasks** work together to enable **incremental data processing** and **automation** of ELT pipelines.  

- **Streams** track **changes (CDC)** in tables.
- **Tasks** allow scheduling and **automated execution** of SQL statements.

Used together, they support **real-time or scheduled data transformation** and **event-driven architectures**.

---

## 🔄 Streams in Snowflake

### 🧠 What is a Stream?

A **Stream** is a **change tracking mechanism** that records insertions, updates, and deletions on a table (source table).

> It acts like a **bookmark** for changes so you can process only new or modified data since the last read.

### 🔍 Types of Streams

| Stream Type         | Description                                                |
|---------------------|------------------------------------------------------------|
| **Append-Only**     | Tracks only inserts (ideal for audit tables, logs).        |
| **Insert/Update/Delete (Full)** | Tracks inserts, updates, and deletes on the table.        |

---

### 🛠️ Syntax Example

```sql
CREATE OR REPLACE STREAM orders_stream 
ON TABLE orders 
APPEND_ONLY = FALSE;
```

- `APPEND_ONLY = TRUE`: Tracks only INSERTs.
- `APPEND_ONLY = FALSE`: Tracks INSERTs, UPDATEs, DELETEs.

---

### 📦 Stream Metadata

Stream exposes pseudo-columns:
- `METADATA$ACTION` – `'INSERT'`, `'DELETE'`, `'UPDATE'`
- `METADATA$ISUPDATE` – boolean for updated rows
- `METADATA$ROW_ID` – unique ID for deduplication

---

### 🔁 Reading from a Stream

```sql
SELECT * FROM orders_stream;
```

> After querying a stream, its offset moves forward. Next read will return only new changes.

---

**Directory Tables** - in Snowflake are **special tables** that represent a list of files located in a specific external stage or cloud storage location (e.g., S3, Azure Blob, Google Cloud Storage).

---

## ⏱️ Tasks in Snowflake

### 🧠 What is a Task?

A **Task** is a Snowflake object to **schedule and automate SQL execution**.  

It can run:
- SQL statements (e.g., `INSERT`, `MERGE`, `CALL`)
- Stored procedures
- In a time-based or dependency-based schedule

---

### 🛠️ Syntax Example

```sql
CREATE OR REPLACE TASK load_orders_task
WAREHOUSE = my_wh
SCHEDULE = '5 MINUTE'
AS
MERGE INTO target_table t
USING (
  SELECT * FROM orders_stream
) s
ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT (...);
```

---

### ⛓️ Task Chaining (Dependency Tasks)

Tasks can be **linked** to each other using `AFTER`:

```sql
CREATE TASK task_b
  WAREHOUSE = my_wh
  AFTER task_a
AS
CALL process_data();
```

---

### ⏰ Schedule Options

| Schedule Type | Example        | Description                         |
|---------------|----------------|-------------------------------------|
| Interval      | `'5 MINUTE'`   | Runs every 5 minutes                |
| Cron          | `'USING CRON 0 9 * * * UTC'` | Runs daily at 9 AM UTC          |
| Dependency    | `AFTER task_x` | Runs after another task finishes    |

---

## 🔄 Streams + Tasks = Incremental ELT

**Common Use Case:**

1. Create a **Stream** on a staging/source table.
2. Create a **Task** to read from that Stream and merge/update the target table.
3. Automate the task to run on a schedule or on dependencies.

```mermaid
graph TD
  A[New Data Arrives] --> B[Source Table]
  B --> C[Stream Captures Changes]
  C --> D[Task Reads Stream]
  D --> E[MERGE/INSERT to Target Table]
```

---

## ✅ Best Practices

- Use **append-only streams** for insert-only pipelines.
- Monitor task execution via:
  ```sql
  SELECT * FROM INFORMATION_SCHEMA.TASK_HISTORY
  WHERE TASK_NAME = 'load_orders_task';
  ```
- Clean up processed data or use **multi-table streams** carefully in shared pipelines.



# ⚡ Snowflake Dynamic Tables

---

## 📘 What are Dynamic Tables?

**Dynamic Tables** in Snowflake are a powerful feature that allows you to define **declarative, materialized views** that automatically stay **updated** as new data arrives.

> Think of them as a mix of **views** (defined by SQL) and **materialized tables** (auto-managed by Snowflake), but **incrementally updated**.

---

## 🔄 Key Characteristics

| Feature                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| Declarative              | Defined using a simple `SELECT` statement.                                 |
| Incrementally updated    | Snowflake tracks changes to base tables and applies deltas.                |
| Schedule-based refresh   | You can control how often the dynamic table refreshes (every 1 min, 30 mins, etc.). |
| Downstream support       | Can be used as input to other dynamic tables or queries.                   |
| Great for CDC & ELT      | Ideal for building ELT pipelines without complex scheduling logic.          |

---

## 🏗️ Architecture

```mermaid
graph TD
  A[Raw Table] --> B[Dynamic Table Stage 1]
  B --> C[Dynamic Table Stage 2]
  C --> D[Business Table or Dashboard]
```


- You define **pipeline stages** using dynamic tables.
- Snowflake manages the **state, refresh, and dependencies**.
- You get **incremental, automated, fault-tolerant** data transformation.

---

## ⚙️ Syntax

```sql
CREATE OR REPLACE DYNAMIC TABLE dt_orders_stage
  TARGET_LAG = '5 MINUTES'
  WAREHOUSE = my_wh
AS
SELECT * FROM raw_orders
WHERE order_status = 'PAID';
```

### 🔑 Parameters

- `TARGET_LAG = '5 MINUTES'`: Defines how fresh the data should be.
  - Smaller value → fresher data → more compute
- `WAREHOUSE`: Compute resource used for refresh operations.
- `AS SELECT ...`: Logic for data transformation.

---

## 📈 Use Case: ELT Pipeline

| Stage         | Object Type     | Purpose                               |
|---------------|------------------|----------------------------------------|
| Raw Ingestion | Base Table       | Stores raw incoming data               |
| Stage 1       | Dynamic Table    | Cleans and filters raw data            |
| Stage 2       | Dynamic Table    | Joins and enriches data from other sources |
| Final Output  | Table / Dashboard | Served to BI tools or exported         |

---

## 🔁 Refresh Logic

Snowflake automatically tracks:
- What data has changed in the **source**
- What has already been processed
- Applies only **delta changes** during each refresh

You can check refresh history with:

```sql
SELECT * FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY('dt_orders_stage'));
```

---

## 🔐 Considerations

| Concern                  | Notes                                                                 |
|--------------------------|----------------------------------------------------------------------|
| Cost                     | Refreshing frequently can consume compute (especially with short `TARGET_LAG`). |
| Target lag ≠ real-time   | There’s no guarantee of "exactly" 5-minute lag — it’s **best-effort**. |
| Upstream impact          | Avoid chaining too many levels without considering dependencies.     |

---

## ✅ Best Practices

- Start with higher `TARGET_LAG` and optimize later.
- Use **dedicated warehouse** for dynamic tables if high-frequency.
- Prefer **idempotent transformations** (e.g., `MERGE`, `SELECT DISTINCT`, etc.).
- Use **Snowflake Tasks** if you need more **event-driven** or complex logic.
- Use **materialized views** for static transformation; **dynamic tables** for incremental pipelines.

---









