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
Each Task has an identifier that uniquely identifies it. Task invocation is performed by [Executor](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Executor.java) on a data extracted from the Log object.

```java
public interface Executor {

    <I extends Comparable<? super I>, V> void submit(Graph<V> graph, Log<I, V> log);
}
```
Executor is the entity that links two worlds (software and data) together. [Graph](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Graph.java) represents the overall goal of the application a user wants to run and the [Log](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java) represents the data part.

Graph links tasks in a hierarchical way denoting which Task's result serves as input for the upstream Task. A Task does not have any state and can be upgraded at any time along with the Graph whoch hold the business knowledge on what the application does.

If a Task can not run or fails with exception Executor stop progressiong the calculation until all required data is available. It's always possible to mask the failing Task by manually inserting a value with the failing task id. This becomes important when dealing with issues in production until bugfixed version becomes available. 


If one data for one of the configured inputs is not awailable calculation stops and will not progress until the data will be available in the Log.

Executor is an entity that merges abstract definition of the calculation (Flow object) and data persistence layer (Log object) to perform calculation.
```java
public interface Executor {

    Future submit(Flow flow, Log log);

    Future resubmit(Flow flow, Log log);
}
```
There are 2 similar methods that perform calculation with different semantics. 
+ submit will perform calculation from the sources (from nodes that generate initial data)
+ resubmit will try to find required data in the existing Log first and will start calculation when it was stopped

Calculation could be stopped at any time. There are no consequences. It is possible to restart calculation from any point in time. All required data has been stored in the Log object. 

### Evolving software 
Multiple versions of services can coexist in the running application. Registry takes care of generating calculation Flow correctly. New versions of the services can be deployed at any time and runtime availability of new services is up to the implementation of the Registry interface.

At the same time multiple Flow objects can coesist at run time as they do not share anything. The data a Flow is going to manipulate is residing in the Log.

The actual Task interface implementation defines how exactly the service will be called.

Baqla has split services, runtime and configuration in to a separate artefacts allowing to influence the way system behaves at run time. It also allows obtaining multiple outcomes of a single application. 
An application then becomes just a configuration that should be transformed into a Flow object by Registry. We simply do not have application as such. It is just a configuration that could be changed at any time and dynamically deployed into a running system. Baqla allows building fully reconfigurable application.
 