All applications built using Baqla will look similar. Let's have a look at the very simple application that performs
`y = a + b`. It demonstrates ideas Baqla employs to perform calculations. Example below is available at baqla-simple module.
```java
1.  Registry registry = new PojoRegistry().
2.                register("a", new Constant(2L)).
3.                register("b", new Constant(3L)).
4.                register("sum", new Sum());
5.
6.  Flow flow = registry.resolve(
7.    Files.readAllBytes(new ClassloaderResourceLocator().locate("simple-formula-flow.json"))
8.  );
9.
10. Executor executor = new SequentialExecutor();
11.
12. Log log = new ArrayLog(1000);
13.
14. executor.submit(flow, log).get();
15.
16. Set<String> resultTasks = flow.destinations().stream().
17.                map(Task::name).
18.                collect(toSet());
19.
20. List<Entry> results = log.find(new LatestValuesForTasksFilter(resultTasks));
```
Let's look closely at the example above.
+ _Lines 1-4_ show Registry generation. Using registry we build services we are going to work in our application. In more complex applications Registry with available services could be injected into an application.
+ _Lines 6-8_ show how registry generates Flow object out of the json configuration. At this stage we get Flow that could be used to calculate what has ben configured in the configuration file.
+ _Line 10_ shows Executor, an entity that joins together Log (the data side) and Flow (the software side) together to perform calculation. In our particular example we use sequential executor to perform calculation. Executor returns Future object to be able to inform calling thread when calculation finishes.
+ _Line 14_ is where calculation is being performed
+ _Line 16_ shows how to get final tasks where results could be taken from
+ _Line 20_ shows how to extract results from the Log

What is the application then? The application is just a configuration file which tells how to calculate. Configuration could be deployed without stopping existing applications. Application configuration becomes deployable artefact which could be tracked over the time to see what has changed.

<p align="center">
<img src="https://github.com/velevedi/baqla-dev/wiki/images/linking1.jpg" align="center"/>
</p>

Services could developed and deployed at the time when they are ready. Registry holds references of services at run time.  Log stores data. Linking it all together produces a platform where the applications could be dynamically configured, deployed and run.

### Benefits
+ Simple and lightweight framework for anyone who needs dynamic services orchestration.
+ Any part, simply any, of the framework can be rewritten in a way that suits required task. Just implement an interface.
+ Baqla is an integration platform that allows easy integration of existing software.


