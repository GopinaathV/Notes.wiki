Apache Airflow is an orchestrating tool for managing complex data pipelines. It is used for scheduling, monitoring data pipelines. 

### Key components
* **DAG** - Directed Acyclic Graph - DAG is collection of tasks and their dependencies. DAG are sequential and non cyclic in executing the tasks.
* **Scheduler** - Responsible for trigger the DAG at scheduled time. Continuously monitors metadata table to determine which task to trigger 
* **Metadata** - Stores the DAG and task details like schedule time, task status and task details. By default use Sqllite3 but on prd better to use some other DB like Postgres, Mysql
* **Executor** - Component that actually runs the tasks. It takes tasks from the queue and runs them either locally or on a distributed system.
* **UI** - Used to monitor and manage DAGs/Tasks by the users manually. Views provided in Airflow UI - Tree,Gantt,Graph
### Workflow
1. Developer defines the DAG based on data pipeline
2. Once DAGs are created the scheduler runs triggers the DAG on worker nodes
3. Workers completes the assigned tasks and updates states on metadata DB
  
### Types Executors
* **Local** - Runs on host machine with parallelly running tasks
* **Sequential** - Runs one task at a time. Usually used for testing 
* **Celery** - Uses multiple node clusters to run the tasks. While using celery executor queuing service is used (RabbitMQ/Redis) to facilitate interactions between scheduler and metadata.


### Operators 
Operators can be viewed as a building blocks of a DAG. Operator describes what a particular task does.
* **Sensor** - Used to waiting for specific events like a file watcher.
* **Action** - Used to perform some bash,sql or python operation
* **Transfer** - Used to transfer a file/data from one system to another

### Subdags
SubDAGs allow you to create reusable, modular DAG components within a larger DAG. They help in managing complex workflows by breaking them into smaller, more manageable sub-workflows.

### Xcoms 
Xcom - cross communication. Mainly used to share data between two different tasks. Data is stored in a key-value on metadata DB. 
 
### Backfill and catchup
Used to catchup historical DAG runs. 


### **Use Backfill**
- **When to Use**: When you want to reprocess specific historical data only for a defined range.
- **Example**: Manually backfilling missing data from **January 1, 2023**, to **January 5, 2023**, only.

---

### **Use Catchup**
- **When to Use**: When enabling a DAG that has a start date earlier than the current date.
- **Example**: A DAG runs daily, was paused for **2 weeks**, and needs to process all missed executions.

---

### Hooks
Hooks are used to connect and interact with external services like databases, cloud storage, APIs, and more.

### Pools
Pools limit the number of concurrent tasks running across the entire Airflow environment. This helps manage resource consumption and prevents overload.

### Variables 
Shared key-pair values that can be used across different DAGs

### Notifcation on Success/Failure State
| Approach | Configuration |
| :-- | :-- |
| Use global email settings | Set smtp settings in airflow.cfg. |
| Task/DAG-level email alerts | Use email, email_on_failure, email_on_retry. |
| Custom failure behavior | Use on_failure_callback for more control. |


| Feature | Configuration |
| :-- | :-- |
| Email on success (global) | Set email_on_success=True in default_args. |
| Email on success (specific) | Configure email_on_success at the task level. |
| Custom success emails | Use on_success_callback for custom actions. |



