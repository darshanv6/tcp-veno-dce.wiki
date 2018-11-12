<h1>Welcome to the tcp-veno-dce wiki!</h1>
<h2>About DCE</h2> 
Direct Code Execution (DCE) is a framework over ns-3 that provides a feature to run simulations using real Linux network stack. Besides, it provides a feature to use real network applications (such as iperf) inside ns-3 environment without changing their code. This feature helps to leverage the functionalities of existing network tools available for Linux inside the ns-3 environment. <br>
<h2>​Validate the ns-3 implementation of TCP Veno </h2>
TCP Veno is also targeted to improve the performance of TCP in wireless environments. It is a combination Vegas and Reno, and hence, named as Veno. <br>
In this project, the aim is to validate ns-3 TCP Veno implementation by comparing the results obtained from it to those obtained by simulating Linux TCP Veno.<br>
<h2>Resources:</h2>
 <li> <a href="https://www.nsnam.org/overview/projects/direct-code-execution/">Direct Code Execution overview</a>
 <li> <a href="https://elixir.bootlin.com/linux/v4.4/source/net/ipv4/tcp_veno.c">Linux kernel code</a>
 <li> <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=1177186>TCP Veno paper</a> 
 <li> <a href="ns-3.xx/src/internet/model/tcp-veno.{h, cc}">ns-3 code for TCP Veno</a>
 <li> <a href="https://www.nsnam.org/docs/dce/manual/html/index.html">DCE Manual</a> 

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-1">Week 1</a></h2>
<li> Create the wiki page
<li> Study the paper ns-3 code for TCP Veno<br>

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-2">Week 2</a></h2>
<li> Getting started with DCE
<li> Running sample scripts using DCE

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-3">Week 3</a></h2>
<li> Learning the syntax for writing DCE code 
<li> Creating a topology and testing it 

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-4">Week 4</a></h2>
<li> Runnning the gfc-dumb bell topology using Linux and ns3
<li> generating graphs and comparing both cwnd and queue size of Linux and ns3

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-5">Week 5</a></h2>
<li> going through the code of Linux kernel of tcp-veno
<li> going through  the code of ns3 tcp-veno
<li> Spot the parameters which are being implemented in linux code and check whether those parameters are implemented in ns3 it not do the changes and run the code and get the graphs

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-6">Week 6</a></h2>
<li> Difference with bandwith and delay 
<li> Difference with Sack,Fack,Dsack
<li> Implementing experimental setup given in the papaer of tcp-veno 
<li> Trying with enabled Prr,disabled ECN,Data Size=1460, Beta value in NS3 code 

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-7">Final</a></h2>
<li> with Low bandwith and delay 
<li> enabled Sack, disabled Fack,Dsack
<li> correcting beta value in ns3 source code,enabled PRR and disabled ECN 