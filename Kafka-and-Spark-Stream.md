## Kafka




## Spark Streaming

### **Problems in Batch for Streaming application**
* **Back Pressure** - Ensure the system can handle surges in data volume without dropping data.
* **Workflow** - To schedule a job for continuous listening.
* **Incremental processing** - Batch job scans the historical everytime which can cause performace+cost overhead. This can be mitigated in using Spark streaming checkpoints.

![](https://github.com/GopinaathV/Notes/blob/main/img/SPARK_STREAM_Architecture.jpeg)

### **Execution Flow in Structured Streaming:**
1. **Stream Source**: Data from a streaming source (e.g., Kafka, file system, socket) is continuously ingested.

2. **Micro-batch Processing**:  Data is divided into micro-batches, and each micro-batch is processed through the query execution engine.
                             For each micro-batch, a DAG is generated and executed by the query execution thread.

3. **Transformations**: The transformation logic (e.g., filtering, aggregations, joins) is applied to the data in each micro-batch.

4. **Sink**: The transformed data is then written to an external sink (e.g., a database, file system, or Kafka topic) by using writeStream.

5. **Query Continuation**: The query execution engine continues to process new data as it arrives, following the same steps for each new micro-batch.



**Stateful and Stateless Transformations**
* **Stateful Transformations** - Transformations that depend on previously processed states or result (Eg. Joins,Aggregations,Windowing)
* **Stateless Transformations** - Transformations that doesn't depend on previously processed states or result (Eg. Select,filter,where)

**State Store**
  * Manages the stateful computations required for operations such as aggregations, joins, and windowing. It enables Spark to handle incremental updates to streaming data efficiently by maintaining intermediate results across micro-batches. 
 * Distributed key-value store for managing state in stateful operations.

**State Store Optimizations**
  * **Water Marks** - Used to remove the old state after certain period of time, reducing memory and storage overhead.
  * **Compression** - Helps to reduce the storage occupied by state store

**Timebound Aggregates** - Aggregating data over a fixed time period and non overlapping 
**Sliding Window Aggregates** - Sliding window aggregates are similar to timebound aggregates but with overlap between consecutive time windows. Each window slides over time, and the aggregation is calculated for each sliding window.

```python
#Time-bound aggregation
df = streamingDF.withWatermark("timestamp", "10 minutes") \
    .groupBy(F.window("timestamp", "10 minutes")) \
    .agg(F.count("*").alias("count"))

#Sliding window aggregation, sliding every 5 minutes
df = streamingDF.withWatermark("timestamp", "10 minutes") \
    .groupBy(F.window("timestamp", "10 minutes", "5 minutes")) \
    .agg(F.sum("value").alias("total_sales"))
```


**Output Modes**
  * **Complete** - The entire result of the streaming query is written to the sink every time the data is processed, overwriting the previous output.
  * **Append** - Only the new rows of data that are processed in the current trigger are written to the sink.
  * **Update** -  Only the rows that have been updated since the last trigger are written to the sink.

**ForEach** 
    * Operation when you need to apply custom logic for each incoming record or micro-batch. 
    * Used to convert a stateful into stateless transformations.             
               

**Triggers** - define how often the query processes data and produces outputs. They are a key component for controlling the behavior of your streaming application, especially when managing latency and throughput.

**Trigger**   **Type** | **Use Case**
-- | --
**Default/Unspecified** | General-purpose, near-real-time streaming.
**Fixed-Interval** | When batching improves performance or a predictable interval   is required for data processing.
**One-Time** | Periodic or on-demand batch-like processing of streams.
**Continuous** | Ultra-low latency requirements, such as financial transactions   or IoT applications.
