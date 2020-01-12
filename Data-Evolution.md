Log data structure is being used to provide data evolution semantics to a system that uses Baqla. [Log](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java) is an abstraction on a constantly groving data store for an application. An application can contain many service calls (called [Task](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Task.java)). Each service call provides calculation result which is stored in the Log along with the name of a task that generated it in the form of [Entry](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java#L109-L140) object. Entry has an index and a value. It is important to mention that the index can be any class that implements Comparable interface as the index value defines the order of entries in the Log. Log stores all intermediate results without any exceptions*.

Each instance of a running application will have it's own Log instance assigned. After the calculation has been finished it's possible to see all intermediate steps that resulted in the final value. It's possible to stop calculation at any time and restart it later. All data will be preserved within the Log. 

It's possible to run a task multiple times. The latest result will be used to progress further up the calculation graph.

Let's look at example below:
<p align="center">
<img src="https://github.com/velevedi/baqla/wiki/images/log1.jpg" align="center"/>
</p>
This example assumes we have tasks to run: A, B, C, D, E, F, G. Number indicates the task run within the same calculation invocation. As you can see task A has been called 5 times; B, C, D tasks have been called 2 times; E, F, G tasks have been called once only. 

Every time a task runs it will search required values by looking back from the top of the log down.
<br/>
<br/>
Let's say I want to check EURUSD exchange rate every minute and recalculate my report using the new values. In this case we will not remove any previously requested values*, we will simply put new entry into the log and rerun calculation on the log.
<br/>
<br/>

* Log represents a data structure that is constantly **growing** with data population going **upstream**.
* When we will perform **search** operations to find arguments for the tasks we will be searching **downstream** as we want to find newly available entries first.

Each Log has unique UUID assigned to it that never changes. New instance of the Log results in new UUID generated. It's up to implementor to decide how to perform calculations, either use the same Log instance multiple times or generate new Log every time appllication runs.
Log entry has id as well which is used to define the order within the Log object. So, using Log id and Entry id we can easily locate Task invocation result and we can replicate the whole calculation by navigating through the Log. 
<br/>
<br/>

```java
public interface Log<I extends Comparable<? super I>, V> 
        extends Iterable<Entry<I, V>>, Closeable {

    UUID id();

    UUID parent();

    Log<I, V> fork();

    Log<I, V> fork(Predicate<Entry<I, V>> filter);

    Iterator<Entry<I, V>> iterator();

    void add(String source, V value);
}
```
Main methods of the Log interface.


A Log can be forked into a new Log. In this case _parent()_ method will return an UUID of a parent Log it has been generated from. Forking is a way to establish data evolution. As soon as we know that a new version of a Task will be released 


Entry is an immutable piece of data that Log stores
```java
interface Entry<I extends Comparable<? super I>, V> 
        extends Comparable<Entry<I, V>> {

    String source();

    I index();

    V value();

}                                                      
```
Payload object of the Entry is taken as is. No parseing is done on it. Baqla simply passes that object tpo the upstream tasks for calculations. In case of complex search operations meta information is available. `taskId` method returns the indentifier of the task that generated that payload object. `inputIds` are identifiers of the tasks that have ben used for calculating payload.

It is possible to built a calculation graph just by navigating infomration available in the Entry objects.

One needs to understand that payload might not be the actual data but a reference to the data. The only requirement for this model  is one to one association between id and the data it references. See _FileLog_ example (in baqla-simple module) for a file based Log implementation.

#### Find Data
To find the data in the Log one needs to implement Filter interface.
```java
public interface Filter extends Predicate<Entry> {
    boolean complete();
}
```
It is basically a wrapper on top of Java's java.util.function.Predicate interface. `test` method implementation of this interface will have to evaluate entries in the Log. Search is a statefull operation. When filter wants to stop Log scanning it can return true from `complete` method. Log potentially can have many entries and having ability to stop Log scanning increases performance. 

See _LatestValuesForTasksFilter_ and _TaskIdFilter_ (in baqla-simple module) as examples of statefull and stateless searches. 

#### Copy Data
Copying data from one Log to another is simple and straightforward. One needs to provide Filter interface implementation to select what exactly needs be copied into the new Log.
<p align="center">
<img src="https://github.com/velevedi/baqla/wiki/images/log2.jpg" align="center"/>
</p>
As you can see from the example below Filter selects subset of data and copies it to the new location. Data copying can be done at any stage of the calculation on both sides (source log and destination log). 

#### Forking
Another important operation is forking of Logs. During this operation Baqla generates new Log object and copies only the latest versions of service calls results.
<p align="center">
<img src="https://github.com/velevedi/baqla/wiki/images/log3.jpg" align="center"/>
</p>
From this example you can see that new Log does not have anyh previous state and the only entries available are for the latest service calls results.
<br/>
<br/>

Up until now we were working mainly with the data that is stored inside the Log. Now we will look at the Log from "a high altitude". It should be clear that Log provides incremental updates to the data managed by an application. We can look at the Log object as a unit of information as well. The unit of data that can be manages as a single unit. Using forking we can provide data backup/restore points. We also can provide a way to run several application versions simultaneously.
Software part of the application does not have any state (except probably in memory). So, the only place which is critical is the Log whre we allow users to fork their latest available state.

For example: Let's look at application release process over the time
<p align="center">
<img src="https://github.com/velevedi/baqla/wiki/images/log4.jpg" align="center"/>
</p>

`+` Initially version 1.0.0 was released and was working for a period of time.
<br/> 
`+` Few bugs were found and bugfix release 1.0.1 went into production. 
<br/>
`+` At some stage business decides to build a new version with new functionality (version 2.0.0). 
<br/>
`+` But they were not sure in the successful result and let version 1.0.1 and 2.0.0 run in parallel to be able to see how new version behaves as the business this application serves is critical. 
<br/>
`+` Once they were happy with version 2.0.0 previous version of application has been stopped. 
<br/>
`+` Over the time new requirements were implemented and new version 2.1.0 went to production.
<br/>

Fork operation provides a way to save latest versions of the service calls results. It also persists the link between parent and child logs. If a Log has been forked from one of the logs `parent()` method will return id of the Log serverd as a source for this one.
<br/>
<br/>

#### Remarks
`*` Log is just an interface which can be implemented in a way that is specific for the application that uses it. 