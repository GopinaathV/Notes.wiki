Apache Airflow is an orchestrating tool for managing complex data pipelines. It is used for scheduling, monitoring data pipelines. 

### Key components
    * DAG - Directed Acyclic Graph - DAG is collection of tasks and their dependencies. DAG are sequential and non cyclic in executing the tasks.
    * Scheduler - Responsible for trigger the DAG at scheduled time. Continuously monitors metadata table to determine which task to trigger 
    * Metadata - Stores the DAG and task details like schedule time, task status and task details. By default use Sqllite3 but on prd better to use some other DB like Postgres, Mysql
    * Executor - Component that actually runs the tasks. It takes tasks from the queue and runs them either locally or on a distributed system.
    * UI - Used to monitor and manage DAGs/Tasks by the users manually
### Workflow
    1. Developer defines the DAG based on data pipeline
    2. Once DAGs are created the scheduler runs triggers the DAG on worker nodes
    3. Workers completes the assigned tasks and updates states on metadata DB
  
 
### Types Executors
     * Local - 
     * Sequential -
     * Celery - 

### Views in Airflow
    * Tree - 
    * Graph - 
    * Gantt - 

### Dags

### Operators
   * Sensor - 
   * Action -
   * 

### Subdags

### Xcoms 

### Backfill and catchup

### Hooks

### Pools

