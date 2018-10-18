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
> <b>Output of program</b>
