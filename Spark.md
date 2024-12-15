## Architecture

## AQE 

### Key Steps in AQE Small File Optimization
* **Detect Small Files**:
Spark detects partitions that are smaller than a specified size (controlled by spark.sql.adaptive.advisoryPartitionSizeInBytes, default: 64 MB).
* **Merge Partitions**:
AQE merges these small files or partitions into larger ones to meet or approach the advisory size.
* **Execute the Optimized Plan**:
After merging, Spark executes the new optimized query plan with fewer partitions.

* Example <br>
**Without AQE (many small partitions):**<br>
10 files -> 10 partitions -> 10 tasks<br>
**With AQE (merged partitions):**<br>
10 files -> 1 partition -> 1 task

## Catalyst optimiser

### Cluster Managers
* **Standalone Cluster** - Spark's built-in cluster manager, easy to set up and use for small to medium-sized clusters.
* **Apache YARN** - The resource manager for the Hadoop ecosystem. Spark can run on YARN alongside other Hadoop applications.
* **Apache Mesos** - A general-purpose cluster manager that can run different types of distributed applications (not limited to Spark).
* **Local** - Not a cluster manager per se but a mode where Spark runs on a single machine, using multiple threads
  

### Deployment modes
* **Client Mode**
 Driver program resides in local machine, so when the local machine is closed the spark job is terminated. Usually used for development and testing the framework. Main disadvantage would be moving data from local machine to worker nodes which can degrade the performance. <br>
![](https://github.com/GopinaathV/Notes/blob/main/img/SPARK_ClientMode.png)

* **Cluster Mode**
 Driver program resides in one of cluster nodes, so terminating the session wont stop the spark jobs. Usually used for prd deployment.<br>
![](https://github.com/GopinaathV/Notes/blob/main/img/SPARK_ClusterMode.png)


**SparkContext**
Introduced in Spark 1.x, SparkContext is the primary entry point to Spark's low-level core functionality <br>

**SparkSession** 
Introduced in Spark 2.x, SparkSession is the unified entry point for all Spark functionalities, including working with DataFrames, Datasets, and RDDs.<br>

**Practical Notes**:
SparkSession internally creates a SparkContext: You can access it via spark.sparkContext.<br>
For new applications, always prefer SparkSession unless you need very low-level RDD manipulation without DataFrames.

### Broadcast 
While Broadcasting the variable/dataframe will be broadcasted to the executors which minimize the I/O operation.
* During the join, each executor processes its partitions of the larger DataFrame and directly references the in-memory broadcasted smaller DataFrame, avoiding any additional network or disk I/O.

### Benefits of Broadcasting:
* No Shuffle: Spark avoids expensive data shuffling.
* Faster Joins: Executors directly use the in-memory broadcasted dataset.
* Lower Latency: Significant performance improvement for joins with small lookup datasets.


### File read and write in spark 

There are three modes available when reading a file in Spark:

* **PERMISSIVE** : This is the default mode. It attempts to parse all the rows in the file, and if it encounters any malformed data or parsing errors, it sets the problematic fields to null and adds a new column called _corrupt_record to store the entire problematic row as a string.

* **DROPMALFORMED** : This mode drops the rows that contain malformed data or cannot be parsed according to the specified schema. It only includes the rows that can be successfully parsed.

* **FAILFAST** : This mode throws an exception and fails immediately if it encounters any malformed data or parsing errors in the file. It does not process any further rows after the first encountered error.

Specify the desired mode using the mode option when reading a file, such as option("mode", "PERMISSIVE") or option("mode", "FAILFAST"). If the mode option is not explicitly set, it defaults to PERMISSIVE. 

## Tranformations 

Feature | map | flatMap | mapPartitions | explode
-- | -- | -- | -- | --
Scope | RDD | RDD | RDD | DataFrame
Granularity | Element-wise | Element-wise (but flattens) | Partition-wise | Column-wise
Output Structure | 1-to-1 | 1-to-many | Many-to-many (per partition) | Row-wise (expands array/map)
Flattening | No | Yes | No | Yes
Use Case | Simple transformations | Flattening after transformation | Partition-level optimization | Expanding arrays/maps into rows

Choosing the Right Method:
* **map**: For one-to-one element transformations on RDDs.<br>
```python
rdd = spark.sparkContext.parallelize([1, 2, 3, 4])
result = rdd.map(lambda x: x * 2)
print(result.collect())  # Output: [2, 4, 6, 8]
```

* **flatMap**: For transformations producing multiple results per input and needing a flattened RDD.<br>
```python
rdd = spark.sparkContext.parallelize(["hello world", "how are you"])
result = rdd.flatMap(lambda x: x.split(" "))
print(result.collect()) # Output: ['hello', 'world', 'how', 'are', 'you']
```

* **mapPartitions**: For partition-level transformations or batch processing in RDDs.
```python
rdd = spark.sparkContext.parallelize([1, 2, 3, 4], numSlices=2)
def process_partition(partition):
    return [sum(partition)]  # Summing all elements in the partition

result = rdd.mapPartitions(process_partition)
print(result.collect())  # Output: [3, 7] (partition sums: [1+2, 3+4])
```

* **explode**: For flattening arrays or maps into rows in DataFrames.
```python 
from pyspark.sql.functions import explode

data = [(1, ["a", "b", "c"]), (2, ["x", "y"])]
df = spark.createDataFrame(data, ["ID", "Letters"])

result = df.withColumn("Letter", explode("Letters"))
result.show()
```


## File formats

Feature | CSV | Parquet | ORC | Avro
-- | -- | -- | -- | --
Data   Structure | Tabular (Row-based) | Columnar | Columnar | Row-based
Schema   Support | None | Strong | Strong | Strong
Compression | External (e.g., GZIP) | Built-in, highly efficient | Built-in, highly efficient | Moderate
Read   Performance | Slow for large data | Fast for columnar queries | Fast, optimized for Hive | Moderate
Write   Performance | Fast | Slower (due to compression) | Optimized for both | Very fast
Nested   Data Support | Limited | Yes | Yes | Yes
Schema   Evolution | No | Limited | Limited | Excellent
Best Use   Case | Small datasets, exchange | Big data analytics, Spark, BI | Hive, Hadoop-based processing | Streaming, Kafka, serialization













