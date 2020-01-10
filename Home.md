We live in a contstantly evolving world. Software is not an exemption, it changes all the time to satisfy new business requirements. 
There are many ways to achieve software evolution and Baqla is one of them.

Baqla is a software evolution framework that allows simultaneous expansion of the software and the data it manages.

### Data Evolution

Baqla employs a model that is based on the idea of putting the data into the heart of a system. Not the software but
the data itself is the value of an application. Data is recognised as a key to a software system.

Baqla models data as a Log which consists of multiple sequential Entries. [Log](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java) is a data structure that allows adding
new Entries only.
No deletion is allowed. [Entry](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java#L109-L140) is an immutable piece of data that can not be changed once created. Log entry is a
wrapper on top of the data that needs be stored in the Log. 

The Log structure stores the data as it appears in the system. We just put one Entry on top of another which allows
us to see what exactly happened to the data. We can also copy Log's data to another Log using fork operation, in this case all the data from the source Log will be copied into the newly forked Log object.

That's it. If one needs to store data he just uses [Log](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Log.java) object to do that. All complexity of data persistence is hidden behind the actual implementation of the Log interface.

Using this model we can easily evolve the data side of a software system without worrying about losing any data.
We can even have several forks of the same source Log storing data at the same time. We can run different versions
of the same application on a forked Logs and compare results afterwards.

Log data structure allows rerunning of a program starting from any moment in the past.


### Software Evolution

The realities we are facing are: 
* we can't store software modules implementation
* software changes very often,
* software can fail
* software can generate incorrect data
* we need to roll back to a working system fast

Baqla models an application as a set of micro services (called [Tasks](https://github.com/velevedi/baqla/blob/master/baqla/src/main/java/com/velevedi/baqla/Task.java)) grouped together to achieve a result (the Unix style).
Each micro service that is part of the application needs to implement Service interface.

Baqla combines services together via linking them into a Directed Acyclic Graph (DAG). Each node of that graph is
a calculation Task that keeps references to the input and output Tasks. Task object is a wrapper on top of the
actual Service implementation. A Task can use data from other tasks and can source calculation output to the
upstream Tasks.

All Tasks required by an application form a Flow. Flow object is a complete definition of what this application
should run. Repository keeps all ready to run services available for calculation. It is also responsible for building
Flow object based on the configuration provided. Repository links together actual services available in the system
with the configuration to form a ready to run application.

Executor runs Flow with data stored to Log object. Each new invocation of the Flow object results in a new Log created.

With the model above we can have application configuration (Flow object) as a releasable artifact. The configuration
itself (XML, JSON, etc.) defines the way the application should process the data.

