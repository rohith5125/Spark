## Liquid Clustering
Liquid Clustering is a data optimization technique
in Delta Lake in which we use CLUSTER BY to organize data physically based on the selected clustering columns.

### Interview-ready definition
Liquid Clustering is a data layout optimization technique in Delta Lake that organizes data based on selected clustering columns to improve query performance through data skipping. It provides flexibility to change clustering columns without requiring traditional partitioning or Z-Ordering.

**One important point:** Both City and Department are used as clustering keys together; Databricks doesn't simply put all City records in one place and all Department records in another.

## Medallion Architecture

"Medallion Architecture is a multi-layer data architecture used in Databricks to improve data quality progressively. The Bronze layer stores raw data,the Silver layer performs cleaning and validation, and the Gold layer contains business-ready aggregated data used for reporting and analytics."

## What is Databricks Compute?
Definition: Databricks Compute provides the processing resources (CPU and memory) required to execute workloads such as Spark jobs, notebooks, SQL queries, and data transformations.
In simple words, compute is the processing power that executes our code.

**All-purpose compute**	 ==    Interactive development and notebook execution,
**Jobs compute**	       ==    Running scheduled or automated jobs,
**SQL warehouse**        ==    Executing SQL queries and BI workloads,
**Serverless compute**	 ==    Databricks manages the underlying infrastructure for supported workloads

**A Databricks Notebook** is an interactive development environment where data engineers and data scientists can write and execute code, perform data transformations, analyze data, and visualize results.
A notebook is divided into smaller sections called cells.
Each cell can contain code or text.

## What are Databricks Utilities?
Databricks Utilities (dbutils) are built-in utilities that help us perform common operations inside Databricks notebooks.

**dbutils.fs – File System**

Used to perform file-system operations such as listing, copying, moving, and deleting files.

### List files in a location
dbutils.fs.ls("/Volumes/delta_practice/delta_schema/emp_vol/")
### Copy a file
dbutils.fs.cp("source_path", "destination_path")
### Remove a file
dbutils.fs.rm("file_path")
### Create a directory
dbutils.fs.mkdirs("directory_path")

## dbutils.secrets – Secrets Management
Used to securely access sensitive information such as passwords, API keys, and connection strings.
We should not hardcode passwords directly in notebooks.

password = dbutils.secrets.get(
    scope="my_scope",
    key="db_password"
)

## Widgets
Widgets are used to create input parameters in Databricks notebooks.
They help us run the same notebook with different input values without changing the code
dbutils.widgets.get()	        --Retrieves the widget value.
dbutils.widgets.remove()	    --Removes a particular widget.
dbutils.widgets.removeAll()     --Removes all widgets
from pyspark.sql.functions import *

dbutils.widgets.dropdown(
    "Department",
    "IT",
    ["HR", "IT", "SALES"]
)

department = dbutils.widgets.get("Department")
print(department)
filtered = df.filter(col("Department") == department)
display(filtered)

## dbutils.notebook – Notebook execution
Used to execute another notebook from the current notebook and pass parameters or receive results.

dbutils.notebook.run(
    "/Workspace/Users/user/child_notebook",
    60,
    {"department": "IT"}
)

## Unity Catalog

Unity Catalog is Databricks' centralized governance solution used to manage, secure, organize, and monitor data and AI assets. It provides features such as centralized access control, data lineage, auditing, data discovery, and data sharing.
It organizes data using a three-level namespace: Catalog, Schema, and Table.
A Catalog is an object inside Unity Catalog that organizes schemas, while Unity Catalog is the overall governance framework that manages the data assets and their permissions.

access control,auditing,lineage,quality monitoring- means data correctness and the reliability


## DataBricks WorkFlow
Databricks Workflows is an orchestration feature used to automate and manage data engineering pipelines. It allows us to execute multiple tasks such as notebooks, Python scripts, and SQL queries in a predefined order, configure dependencies, schedule executions, handle failures, and monitor job runs.

A **Job** in Databricks is a configuration that defines and manages the execution of one or more tasks.

For example, we want to execute our Hospital data pipeline automatically every day.
We create a Job called:hospital_daily_pipeline

          ┌──────────────────────────────┐
          │             JOB              │
          │   hospital_daily_pipeline   │
          └──────────────┬───────────────┘
          ┌──────────────▼───────────────┐
          │          TASK 1             │
          │           BRONZE            │
          │     Ingest Raw Data         │
          └──────────────┬───────────────┘                  
          ┌──────────────▼───────────────┐
          │          TASK 2             │
          │           SILVER            │
          │    Clean & Transform Data   │
          └──────────────┬───────────────┘
          ┌──────────────▼───────────────┐
          │          TASK 3             │
          │            GOLD             │
          │      Generate Reports      │
          └──────────────┬───────────────┘
          ┌──────────────▼───────────────┐
          │           JOB RUN           │
          │   Execution & Monitoring    │
          └─────────────────────────────┘
-- Job → Complete pipeline.
- Tasks → Individual notebooks or activities.

**TaskCompute**

A Task Cluster refers to the compute resources used to execute a task in a Databricks Job.
A notebook contains code, but that code needs compute resources to execute.
For example, our Bronze notebook contains PySpark code to read raw patient data. Databricks needs compute resources to execute that code.
Those compute resources are provided by the cluster or compute assigned to the task.

A job cluster is created for a job run and is terminated when the run finishes. Multiple tasks can use the same job cluster when configured to do so.

**Shared Job Cluster**
         JOB
     ┌────────────┐
     :             :
  BRONZE          SILVER
   TASK            TASK
     :             :
     └────────────┘
            ▼
     ┌──────────────┐
     │  JOB CLUSTER  │
     │               │
     │ Driver        │
     │ Executors     │
     └───────────────┘


**Separate Job Cluster**
          JOB
            :
       ┌────┴─────┐
       :          :
    BRONZE      SILVER
     TASK        TASK
       :          :
       ▼          ▼
   ┌────────┐  ┌────────┐
   │Cluster 1│  │Cluster 2│
   └────────┘  └────────┘
A job cluster is created for a job run and is terminated when the run finishes. Multiple tasks can use the same job cluster when configured to do so.

### Trigger
A trigger tells Databricks when to start executing a Job.

     


