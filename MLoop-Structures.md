MLoop provides several structures to interact between SML functions and the Hadoop Pipes framework. These structures play an important role in the library.

### MapContext
The MapContext structure provides two utility functions for manipulating the map task: storing the address of MLoopMapper C++ class, an implementation of Mapper C++ abstract class; emitting the intermediate (key,value) pair to the Hadoop Pipes framework.

####Interface
val **setAddress**: MLton.Pointer.t -> unit  
val **emit** : string * string -> unit

###Description
**setAddress adress**  
store the address of MLoopMapper C++ class. This method is reserved for the internal use. The developer has nothing to deal with it.  
**emit (key,value)**  
  emit the intermediate (key, value) pair to the Hadoop Pipes framework.
