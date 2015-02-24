MLoop provides several structures to interact between SML functions and the Hadoop Pipes framework. These structures play an important role in the library.

### MapContext
The MapContext structure provides two utility functions for manipulating the map task: storing the address of MLoopMapper C++ class, an implementation of Mapper C++ abstract class; emitting the intermediate (key,value) pair to the Hadoop Pipes framework.

####Interface