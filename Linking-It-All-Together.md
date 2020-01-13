All applications built using Baqla will look similar. Let's have a look at the very simple application that performs
`y = a + b`. It demonstrates ideas Baqla employs to perform calculations. 
```java
1.        Sum sum = new Sum("sum");
2.        Graph<Integer> graph = GraphBuilder.<Integer>directedGraph("doc test")
3.                .connect(new Constant("id1", 5), sum)
4.                .connect(new Constant("id2", 3), sum)
5.                .build();
6.
7.        Log<Integer, Integer> log = new ListLog<>(new ArrayList<>());
8.
9.        executor.submit(graph, log);
10.       executor.submit(graph, log);
11.
12.       Set<String> finalTasksNames = graph.finalTasks().stream()
13.                .map(Task::id)
14.                .collect(Collectors.toSet());
15.
16.       List<Log.Entry<Integer, Integer>> result = log.stream()
17.                .sorted(reverseOrder())
18.                .filter(e -> finalTasksNames.contains(e.source()))
19.                .filter(new OneValuePerSource<>())
20.                .collect(Collectors.toList());
21.
22.       assertThat(result.size(), is(1));
23.       assertThat(result.get(0).source(), is("sum"));
24.       assertThat(result.get(0).value(), is(8));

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
<img src="https://github.com/velevedi/baqla/wiki/images/linking1.jpg" align="center"/>
</p>

Services could developed and deployed at the time when they are ready. Registry holds references of services at run time.  Log stores data. Linking it all together produces a platform where the applications could be dynamically configured, deployed and run.

### Benefits
+ Simple and lightweight framework for anyone who needs dynamic services orchestration.
+ Any part, simply any, of the framework can be rewritten in a way that suits required task. Just implement an interface.
+ Baqla is an integration platform that allows easy integration of existing software.


