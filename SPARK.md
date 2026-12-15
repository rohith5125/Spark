## What is Spark 
Spark  is an open source distributed data processing engine used to process large amounts of data quickly 

- Distributed Computing is the concept of distributing processing across multiple computers.
- Apache Spark is a framework/engine that enables distributed data processing.

### Driver: 
          Acts as the brain of the Spark application. It creates the Spark execution plan, coordinates executors, schedules tasks,
          and monitors their execution.

### Cluster Manager: 
         Decides which application gets resources, how much CPU and memory it gets, and where executors can be launched.

### Worker Node: 
        Has the actual CPU and memory resources.

### Executor: 
      Runs on a Worker Node, uses the allocated CPU and memory, and executes tasks assigned by the Driver.


### Driver: 
      The Driver is the main coordinating process of a Spark application. It creates and optimizes the execution plan, 
      converts the plan into stages and tasks, schedules tasks across executors, and monitors their execution.

 Driver creates the execution plan.
 Driver optimizes the execution plan (through Spark SQL's Catalyst Optimizer, when applicable).
 Driver determines the execution order based on dependencies (DAG).
 Driver schedules the tasks and assigns them to executors.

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
   DAG stands for Directed Acyclic Graph,It represents the sequence of operations that Spark needs to execute.

ex:-
 df1 = df.filter(col('Salary') > 50000)
 df2 = df1.select('Name', 'Salary')
 df2.show()

## Why is it called Directed Acyclic Graph?
- Directed: Operations follow a specific direction.
- Acyclic: There are no circular dependencies in the graph.
- Graph: It represents relationships between operations.
Interview definition:

DAG is a directed acyclic graph that represents the sequence and dependencies of operations in a 
Spark application. Spark uses it to organize and optimize execution.

## - Cores: CPU cores determine how many tasks an Executor can execute concurrently.
## - Memory: Memory determines how much data an Executor can hold temporarily while processing.
One important point: More cores don't automatically make Spark faster. Memory, partition sizes, data skew, and other factors also matter.
