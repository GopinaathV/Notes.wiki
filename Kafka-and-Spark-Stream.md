## Spark Streaming

### **Problems in Batch for Streaming application**
* **Back Pressure** - Ensure the system can handle surges in data volume without dropping data.
* **Workflow** - To schedule a job for continuous listening.
* **Incremental processing** - Batch job scans the historical everytime which can cause performace+cost overhead. This can be mitigated in using Spark streaming checkpoints.

### Spark streaming Architecture


**Triggers** - define how often the query processes data and produces outputs. They are a key component for controlling the behavior of your streaming application, especially when managing latency and throughput.

**Trigger**   **Type** | **Use Case**
-- | --
**Default/Unspecified** | General-purpose, near-real-time streaming.
**Fixed-Interval** | When batching improves performance or a predictable interval   is required for data processing.
**One-Time** | Periodic or on-demand batch-like processing of streams.
**Continuous** | Ultra-low latency requirements, such as financial transactions   or IoT applications.
