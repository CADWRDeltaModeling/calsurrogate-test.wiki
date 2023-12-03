This repo contains a CalSIM study that has been modified to use the calsurrogate libarary and a TensorFlow ANN for Emmaton.

# What you need
In order to use this example you need the following:
* A recent version of the WRIMS GUI that has been modified. At this time, the version is an amalgam of a 2023-10-28 compile plus a modification to one of the jar files ... which is to say it is pretty far from being an open source product or even version controlled. So right now this is for collaborators.
  * TensorFlow Java jni jar file and dll. This is embedded in the /lib of the WRIMS distribution mentioned above and doesn't get modified.
* To recompile and work on the calsurrogate library, you need that [calsurrogate java code](https://github.com/water-e/calsurrogate) GitHub page. Note that this is only compilable with Java 1.8 right now.
* This study.

# Use cases
## Using the example as-is
For users with some CalSIM experience the example should run as-provided. You would not download the calsurrogate library, but you would need the updated GUI and calsim3-dcr example from thie repo
## Recompiling calsurrogate
If you recompile calsurrogate (don't include the jni directory) you need to put the jar file in the /lib directory of the wrims gui. This limits the "plugin" feel and we will fix that at some point. 
## Recompiling the plugin code
In order to keep the calsurrogate library independent of the larger CalSIM compile, the bridge code is in the /Run/External directory, with two more subdirectories /wrimsv2/external included in the path to provide Java package structure. In order to compile that code you would go to /Run/External and issue a command like this: 
`javac -source 1.8 -target 1.8 -classpath d:\path\to\wrimsv2_gui\lib\calsurrogate.jar;d:\path\to\wrimsv2_gui\lib\WRIMSv2.jar .\wrimsv2\external\*.java`






