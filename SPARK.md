## What is Spark 
Spark  is an open source distributed data processing engine used to process large amounts of data quickly . It supports parallel processing, in-memory computing, fault tolerance and lazy evaluation.

- Distributed Computing is the concept of distributing processing across multiple computers.
- Apache Spark is a framework/engine that enables distributed data processing.

"Apache Spark is an open-source, distributed data processing engine that uses distributed computing techniques to process large volumes of data across multiple computers.

### Features

**In-memory computation** means processing data using RAM (Random Access Memory) instead of repeatedly reading and writing intermediate data to disk.
**Lazy Evolution** means Spark does not execute transformations immediately. It waits until an action is called to execute the operations.
**Fault Tolerance** ability of Apache Spark to recover from failures and continue processing data without losing the entire job's progress unnecessarily.
**Partitioning**  Partitioning is the process of dividing a large dataset into smaller logical parts called partitions so that Spark can process them in parallel across multiple executors.


- **Driver** → Coordinates execution, creates stages and tasks, schedules tasks on executors, and monitors execution.
- **Cluster Manager** → Manages cluster resources such as CPU and memory and helps launch executors.
- **Worker Node** → Machine in the cluster that provides CPU and memory resources and hosts executor processes.
- **Executors** → Execute tasks assigned by the Driver, process data, and send results/status information back to the Driver.

### Driver: 
      The Driver is the main coordinating process of a Spark application. It creates and optimizes the execution plan, 
      converts the plan into stages and tasks, schedules tasks across executors, and monitors their execution.

 Driver creates the execution plan.
 Driver optimizes the execution plan (through Spark SQL's Catalyst Optimizer, when applicable).
 Driver determines the execution order based on dependencies (DAG).
 Driver schedules the tasks and assigns them to executors.

 **The Driver uses Spark's** scheduling components:
- DAG Scheduler → Divides a job into stages based on dependencies and shuffle boundaries.
- Task Scheduler → Schedules individual tasks on available executor slots.

## 4. Partitions
   Partitioning: Partitioning is the process of dividing a large dataset into smaller logical chunks called partitions, 
   allowing Spark to process data in parallel across multiple executors.

### Important:
More partitions do not always mean better performance. Too many small partitions can create scheduling overhead.


## 5. Parallel Processing
    Parallel processing means processing multiple partitions simultaneously.

### For example:
    - Executor 1 processes Partition 1.
    - Executor 2 processes Partition 2.
    - Executor 3 processes Partition 3.
      All three can process data at the same time.
      This reduces processing time compared with processing all partitions sequentially.
## Difference:
- Distributed computing: Data and processing are spread across multiple machines.
- Parallel processing: Multiple tasks execute simultaneously.

## 6. Transformations
     -Transformations are operations used to create a new DataFrame
     Important point: Transformations are lazily evaluated. They do not execute immediately.

### Actions trigger the execution of transformations.
    Transformations define the operations to be performed, whereas actions trigger their execution.

       Transformations	    Actions

       filter()	              show()
       select()	              count()
       withColumn()	              collect()
       groupBy()	              take()
       join()	              write()


## 7.Lazy Evolution
Lazy Evaluation means Spark does not execute transformations immediately. It waits until an action is called to execute the operations.
   ### example
        Even though we wrote three operations:
        1. filter()
        2. select()
        3. groupBy()
           Spark does not execute them immediately.
           It simply creates a plan of operations that need to be performed.
           when we call the action then the spark will execute the action

## Why does Spark use Lazy Evaluation?
          1. Optimization: Spark can optimize multiple transformations together before execution.
          2. Performance: It avoids unnecessary execution of operations.
          3. Execution planning: Spark creates an optimized execution plan using its Catalyst Optimizer


## 8. DAG (Directed Acyclic Graph)
"DAG in Spark is a Directed Acyclic Graph that represents the operations in a job and the dependencies between them. It helps Spark
determine the execution flow and divide the job into stages."
ex:-
 df1 = df.filter(col('Salary') > 50000)
 df2 = df1.select('Name', 'Salary')
 df2.show()

  **Divides** the job into stages and tasks

The Driver uses Spark's scheduling components:
- DAG Scheduler → Divides a job into stages based on dependencies and shuffle boundaries.
- Task Scheduler → Schedules individual tasks on available executor slots.

## Why is it called Directed Acyclic Graph?
- Directed: Operations follow a specific direction.
- Acyclic: There are no circular dependencies in the graph.
- Graph: It represents relationships between operations.
Interview definition:
     DAG is a directed acyclic graph that represents the sequence and dependencies of operations in a 
     Spark application. Spark uses it to organize and optimize execution.
  
#### Exactly! Both statements are correct. ✅
- Execution Plan: Describes how Spark plans to execute a query, including the operations and execution strategies.
- DAG: Represents which operations depend on other operations and the dependencies between them

### What is an Explain Plan?
Definition: An Explain Plan is a representation of how Spark intends to execute a query. It shows the execution steps Spark plans to perform, including logical operations, physical operations, and optimizations.

In simple words:
Before Spark executes your query, it prepares a plan explaining how it is going to process your data.

## Execution Plan :
An Execution Plan describes how Spark plans to execute a SQL query. It shows the sequence of operations Spark performs to process the data. It helps developers identify potential performance bottlenecks, such as expensive joins, unnecessary shuffling, and inefficient data scans. We use explain(True) in PySpark to view the execution plan."
Example
Suppose your Spark application performs these operations:
Read data – 2 seconds,Filter data – 3 seconds,Join two tables – 40 seconds,Aggregation – 5 seconds.
The Join operation takes 40 seconds, whereas the other operations take much less time.

Here, the Join could be a performance bottleneck.
Common bottlenecks in Spark
## Bottleneck	             
Data Skew	Some         -->       partitions have significantly more data than others.
Excessive Shuffling	   -->       Large amounts of data move between executors.
Expensive Joins	   -->       Joining large datasets requires substantial processing.
Memory Issues	   -->       Insufficient memory causes spilling to disk or failures.
Too Many Small Partition         Too many tiny tasks create scheduling overhead.

## Logical Plan
Logical Plan represents the transformations that need to be performed on the data, without specifying how those transformations will be physically executed."

#### Parsed Logical Plan	--> Spark parses your query and creates an initial logical representation.
#### Analyzed Logical Plan	--> Spark resolves table names, column names, functions and data types.
#### Optimized Logical Plan	--> Catalyst optimizer applies logical optimizations to improve the plan.

### 1. What is a Physical Plan?
A Physical Plan describes how Spark intends to physically execute the transformations specified in the Logical Plan.

In simple words:
- Logical Plan → What operations need to be performed
- Physical Plan → How will Spark execute those operations





