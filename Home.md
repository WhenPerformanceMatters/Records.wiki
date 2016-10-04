## The five fundamental operations of Records
The core of Records is quite simple and provides five fundamental operations. The following page lists and explains them. All pictographs here show a snapshot of the memory after the API has been called. The illustration style is a blend of an [object diagram](http://cs.wellesley.edu/~cs111/fall97/lectures/ObjectDiagrams/object-diagrams.html) and a [class diagram](https://en.wikipedia.org/wiki/Class_diagram). It tries to emphasize when and where memory is allocated.


### 1. Analyzing the Blueprint
When calling Records.register(blueprint) for the first time the delivered blueprint will be analyzed via reflection. The BlueprintInspector creates a BlueprintClass object containing information about methods and possible variables. Identified variables have a type and a size in bytes to form the structure of a record. A record is just a piece of memory structured in a way defined by the blueprint.

![](http://www.whenperformancematters.net/Records/svg/Analyzing Blueprint.svg)


### 2. Constructing the RecordView class
Ones the BlueprintClass object is created, the RecordClassGenerator constructs a new RecordView class out of it. This class will implement the initial blueprint (interface) and has methods accessing the native memory of the system. All methods are implemented and declared as final.

![](http://www.whenperformancematters.net/Records/svg/Constructing RecordClass.svg)


### 3. Registering the Blueprint and RecordView
Until the blueprint and the new RecordView has not been registered, the Records API does not no the relation between the blueprint and the RecordView class. For this reason the Records.register(blueprint) method will perform the first three operations mentioned here at ones. The registration step is just a entry in the association table.

![](http://www.whenperformancematters.net/Records/svg/Registering Blueprint and Record.svg)


### 4. Allocating memory for a Record
The first steps only need to be performed once at run-time. Afterwards a new record can be created with the Records.create(blueprint) method. This creation process includes the allocation of enough memory to hold the content of a record and the instantiation of a RecordView object pointing to this part of memory. There exists other [methods](https://github.com/WhenPerformanceMatters/Records/blob/master/src/test/java/net/wpm/record/samples/RecordsSample_10_ReuseRecordViews.java) where a RecordView is reused to allocate a new record.

![](http://www.whenperformancematters.net/Records/svg/Allocating Record.svg)


### 5. Instantiating a RecordView
A RecordView is the only way to access the data of a record. Records them self can not be instantiated. Within the API docs and the samples the naming becomes ambiguous because a RecordView looks like a Record which looks like the Blueprint. To create a new RecordView object pointing to no record the method Records.view(blueprint) can be called. It the end this is the only way to access the data of a record.

![](http://www.whenperformancematters.net/Records/svg/Instantiating RecordView.svg)