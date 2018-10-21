# Week 2 Synopsis

## Introduction

> <b>What is Direct Code Execution?</b>
* Light weight virtualization of kernal and application processes interconnected by simulated 
  networks.
><b>Benefits</b>
* Implementation realism
* in controlled topologies or wireless environments
* Model availability
* Debugging a whole network with in a single process

> <b>Why DCE?</b>
* We need to investigate a protocol but the model isnt available
* We dont want to maintain two versions of implementation btw ns-3 and socket applications
* We want to evaluate a protocal implemented in Linux Kernal but it doesnt scale much.
* We want reproducible experiments so this how DCE helps us
> <b>Functions</b>
* Less development effort
* Reproducible environment for linux kernal experiments
* Development platfrom <br>
1. Debugging facility using gdb 
2. Code coverage using gcov

***

> <b>Working with DCE </b>
* Things to do before running a example check wheather u have installed the dce properly by buliding it once again using this lines <br>
1. `export BAKE_HOME=`pwd`/bake` <br>
2. `export PATH=$PATH:$BAKE_HOME`<br>
3. `export PYTHONPATH=$PYTHONPATH:$BAKE_HOME` <br>
4. `cd dce-linux-dev`<br>
5. `bake.py build`<br>

> <b>Debugging ur Code using gdb </b>
1. `./waf shell` <br>
2. `gdb build/bin/sample`<br>
3. `start` <br>
4. `press ctrl+x+a`<br>
5. `Now you can debug your program by executing it line by line. You can use n command to execute next line.`

***
> <b>Running a program in DCE</b><br>
  Once DCE is successfully installed, example files can be executed using iperf
1. `cd source/ns-3-dce<br>
2. `./waf --run dce-iperf<br>
<br>
  The above commands create directories that contain the outputs of different executables, take a look at the server (node 1) output:
<pre>
$ cat files-1/var/log/*/stdout
------------------------------------------------------------
Server listening on TCP port 5001
TCP window size:  124 KByte (default)
------------------------------------------------------------
[  4] local 10.1.1.2 port 5001 connected with 10.1.1.1 port 49153
[ ID] Interval       Transfer     Bandwidth
[  4]  0.0-11.2 sec  5.75 MBytes  4.30 Mbits/sec
</pre>
and the client output below:<br>
<pre>
$ cat files-0/var/log/*/stdout
------------------------------------------------------------
Client connecting to 10.1.1.2, TCP port 5001
TCP window size: 16.0 KByte (default)
------------------------------------------------------------
[  3] local 10.1.1.1 port 60120 connected with 10.1.1.2 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0- 1.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  1.0- 2.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  2.0- 3.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  3.0- 4.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  4.0- 5.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  5.0- 6.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  6.0- 7.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  7.0- 8.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  8.0- 9.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  9.0-10.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  0.0-10.2 sec  5.88 MBytes  4.84 Mbits/sec
</pre>
The command line option –stack=linux makes the simulation use the Linux kernel stack instead of ns-3 network stack.<br>
Server output<br>
<pre>
$ cat files-1/var/log/*/stdout
------------------------------------------------------------
Server listening on TCP port 5001
TCP window size: 85.3 KByte (default)
------------------------------------------------------------
[  4] local 10.1.1.2 port 5001 connected with 10.1.1.1 port 60120
[ ID] Interval       Transfer     Bandwidth
[  4]  0.0-11.2 sec  5.88 MBytes  4.41 Mbits/sec
</pre>
Client output<br>
<pre>
$ cat files-0/var/log/*/stdout
------------------------------------------------------------
Client connecting to 10.1.1.2, TCP port 5001
TCP window size: 16.0 KByte (default)
------------------------------------------------------------
[  3] local 10.1.1.1 port 60120 connected with 10.1.1.2 port 5001
[ ID] Interval       Transfer     Bandwidth
[  3]  0.0- 1.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  1.0- 2.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  2.0- 3.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  3.0- 4.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  4.0- 5.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  5.0- 6.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  6.0- 7.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  7.0- 8.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  8.0- 9.0 sec   512 KBytes  4.19 Mbits/sec
[  3]  9.0-10.0 sec   640 KBytes  5.24 Mbits/sec
[  3]  0.0-10.2 sec  5.88 MBytes  4.84 Mbits/sec
</pre>

