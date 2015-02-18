Welcome to **MLoop**!

MLoop is a project which aims to create a library for Standard ML to run in parallel with Hadoop. MLoop provides a simple way to write parallel programs in Standard ML with the Map and Reduce concepts of Hadoop. Running in the Hadoop cluster, parallel programs written with MLoop inherit great features of Hadoop: scalability and fault tolerance.

MLoop is an extension of Hadoop Pipes which delegates tasks to SML functions. The SML executable file interacts with Hadoop Framework to process the task. Hadoop Framework initializes the job, divides it into smaller tasks which can be run in parallel. Each task will be handled by the SML functions.