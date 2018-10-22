<h1>Week 3</h1>

<h2>Write an ns-3 script</h2>

Here are a few DCE helper classes that can be used in ns-3 scripts : 

|Helper Class Name|Include Name|Description|
|-----------------|------------|-----------|
|DceManagerHelper|ns3/dcemanagerhelper.h|A DceManager is a DCE internal class which manage the execution of the executable you will declare to run within ns-3; the DceManagerHelper is the tool you will use within your script to parameter and install DceManager on the ns-3 nodes where you plan to run binaries.
|DceApplicationHelper|ns3/dceapplicationhelper.h|This helper can be used in order to define which application has to be run within ns-3 by setting the name of the binary its optionals arguments, its environment variables, and also optionally if it take its input from a file instead of stdin.
|LinuxStackHelper|ns3/linuxstackhelper.h|This helper is used to configure parameters of Linux kernel when we are using the advanced mode.|
|CcnClientHelper|ns3/ccnclienthelper.h|This helper is a subclass of DceApplicationHelper, its jobs is to create keys files used by ccnx executables in order to run them correctly within NS3.|
|QuaggaHelper|ns3/quaggahelper.h|This helper is a subclass of DceApplicationHelper. It will help you to setup Quagga applications|


**Note** that the table above indicates the name of includes, so you can look at the comments in them, but in reality for
DCE use you need to include only the file ns3/dce-module.h.

The directory named myscripts is a good place to place your scripts. To create a new script you should create a
new directory under myscripts, and put your sources and a configuration file for waf build system, this file should
be named wscript.


