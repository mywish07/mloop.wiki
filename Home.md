Welcome to the MLoop wiki!

MLoop is a project which aims to create a library for Standard ML to run in parallel with Hadoop.  
MLoop provides a simple way to write parallel programs in Standard ML by extending Hadoop Pipes. The SML executable file interacts with Hadoop Framework to process the task. Hadoop Framework initializes the job, divides it into smaller tasks which can be run in parallel. Each task will be handled by the SML function.