IntelliJ is a fine development environment for working on the Firrtl repo. This page is a good place to put tips and tricks associated with that.

### Problem: IntelliJ reports compile error when trying to run or debug.
There is a known problem where IntelliJ errors during compilation complaining about file like ```FIRRTLParser.java```
So far the following hack seems to get around the problem.  
 1. Install the IntelliJ Antrl plug-ing.  I am not sure that this is necessary but it might be
 1. run sbt from the command line and compile everything, try: ```test:compile```
 1. In IntelliJ, in the Project View go into the following directory ```target/scala-2.11/src_managed/main/antlr4 right click and mark the directory as excluded.
   1. Alternatively: (this seems less reliable and is required each time sbt is run from the command line) In IntelliJ, in the Project View go into the following directory ```target/scala-2.11/src_managed/main/antlr4/firrtl/antlr/``` and delete the java files that are there.
 1. IntelliJ should now be able to compile and run tests

If you have a better solution to this problem please post it.  I think what is happening here is that antlr run by the command line files creates the java files then builds a jar for doing the firrtl parsing.  IntelliJ mistakenly sees these files and believes them to be in conflict with the jar.  Again, there is probably a better explanation and a better fix.  Have at!
