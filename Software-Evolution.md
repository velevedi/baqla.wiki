#### Assumptions on building applications using Baqla:
+ Application could be split into multiple services (called [Task](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Task.java))
+ Each service is stateless software module (state is persisted in the Log structure)
+ Services can agree the format of the data they are willing to process
+ Services could be linked to each other in a graph without cycles
+ The same service can participate in multiple applications and can be called multiple times by different modules
+ Software deployment is out of scope of Baqla functionality. The only requirement is visibility of the services at runtime

A Task is a unit of work that will be performed on the data available in the Log. This interface is a convenient way to integrate existing software into the framework. 
```java
public interface Task<V> {

    String id();

    <I extends Comparable<? super I>> V callOn(Set<Log.Entry<I, V>> entries);
}
```
Each Task has an identifier that uniquely identifies it. Task invocation is performed by [Executor](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Executor.java) on the data extracted from the Log object.

```java
public interface Executor {

    <I extends Comparable<? super I>, V> void submit(Graph<V> graph, Log<I, V> log);
}
```
Executor is the entity that links two worlds (software and data) together. [Graph](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Graph.java) represents the overall goal of the application a user wants to run and the [Log](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java) represents the data part.

```java
public interface Graph<V> {

    String name();

    Set<Task<V>> nextTasks(Set<String> taskIds);

    Set<Task<V>> previousTasks(Set<String> taskIds);

    Set<Task<V>> initialTasks();

    Set<Task<V>> finalTasks();
}

```

Graph links tasks in a hierarchical way denoting which Task's result serves as input for the upstream Task. A Task does not have any state and can be upgraded at any time. A Graph is a collection of tasks that forms the business knowledge on what the application does.

If a Task can not run or fails with exception, Executor stops progressing the calculation until all required data is available. It's always possible to mask the failing Task by manually inserting a value with the failing task id. This becomes important when dealing with issues in production until bugfixed version becomes available. 

It is absolutely safe to stop calculation process at any time. There are no consequences. It is possible to restart calculation from the failing point. 

All required data has been stored in the Log object and storing a new value in a Log becomes a save point for the calculation process.

### Evolving software 
Multiple versions of Graphs can coexist in the running application. The state is persisted in the Log and new versions of the Tasks can be deployed at any time making it easy to evolve software.

The actual Task interface implementation defines what actions will be performed on the data stored in the Log.

Baqla splits tasks that will be performed on the data, tasks coordination and data allowing independent life cycles for all three parts of the appliocation.

One byproduct of using Baqla is the ability to have multiple results calculated for the data.
 