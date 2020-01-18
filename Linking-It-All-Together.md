All applications built using Baqla will look similar. Let's have a look at the very simple application that performs
`y = a + b`. It demonstrates ideas Baqla employs to perform calculations. This example has been oversimplified to be able to explain ideas in details. 
```java
1.   Sum sum = new Sum("sum");
2.   Graph<Integer> graph = GraphBuilder.<Integer>directedGraph("doc test")
3.                .connect(new Constant("id1", 5), sum)
4.                .connect(new Constant("id2", 3), sum)
5.                .build();
6.
7.   Log<Integer, Integer> log = new ListLog<>(new ArrayList<>());
8.
9.   Executor executor = = new IncrementalExecutor();
10.
11.  executor.submit(graph, log);
12.  executor.submit(graph, log);
13.
14.  List<Log.Entry<Integer, Integer>> result = GraphUtils.extractResults(graph, log);
15.
16.  assertThat(result.size(), is(1));
17.  assertThat(result.get(0).source(), is("sum"));
18.  assertThat(result.get(0).value(), is(8));

```
Let's look closely at the example above.
+ _Lines 1-5_ Configuring of the application from existing set of tasks. Tasks could be loaded from any registry available at run time. Graph creation could be replaced with a factory that could convert external representation into Graph object.
+ _Line 7_ Creating an instance of the Log object. In this example we have chosen an implementation which uses List as a backing store.
+ _Lines 9-12_ shows Executor, an entity that joins together Log (the data side) and Graph (the software side) together to perform calculation. In our particular example we use incremental executor to perform calculation. This executor does only one level (of the Graph supplied) of calculations at a time. This is why we have 2 invocations of _submit_ method.
+ _Line 14_ is where calculation results are being extracted from the Log object
+ _Lines 16-18_ checking results are correct

Looks very bulky for a simple `y = a + b` but this code has:
1. Tasks initialization
2. Persistence layer initialized in the form of Log
3. Calcualtion performed
4. Results extracted and verified

All applications will look similar even complex calculations will be different only with the Graph initialization.

What is the application then? The application is a configuration in the form of Graph which tells how to calculate. Configuration could be deployed without stopping existing applications. Application configuration becomes deployable artefact which could be tracked over the time to see what has changed. Multiple versions of Graph could run on a single Log.

Tasks could developed and deployed at the time when they are ready. Log stores data. Linking it all together produces a platform where the applications could be dynamically configured, deployed and run.

### Benefits
+ Simple and lightweight framework for anyone who needs dynamic services orchestration.
+ Any part, simply any, of the framework can be rewritten in a way that suits required task. Just implement an interface.
+ Baqla is a platform that allows easy integration of existing software.


