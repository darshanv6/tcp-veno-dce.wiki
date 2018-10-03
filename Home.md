<h1>Welcome to the tcp-veno-dce wiki!</h1>
<h2>About DCE</h2> 
Direct Code Execution (DCE) is a framework over ns-3 that provides a feature to run simulations using real Linux network stack. Besides, it provides a feature to use real network applications (such as iperf) inside ns-3 environment without changing their code. This feature helps to leverage the functionalities of existing network tools available for Linux inside the ns-3 environment. <br>
<h2>​Validate the ns-3 implementation of TCP Veno </h2>
TCP Veno is also targeted to improve the performance of TCP in wireless environments. It is a combination Vegas and Reno, and hence, named as Veno. <br>
In this project, the aim is to validate ns-3 TCP Veno implementation by comparing the results obtained from it to those obtained by simulating Linux TCP Veno.<br>
<h2>Resources:</h2>
 <li> <a href="https://www.nsnam.org/overview/projects/direct-code-execution/">Direct Code Execution overview</a>
 <li> <a href="https://elixir.bootlin.com/linux/v4.4/source/net/ipv4/tcp_veno.c">Linux kernel code</a>
 <li> TCP Veno Paper (Link:<br>
https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=1177186)<br> 
 <li> ns-3 code for TCP Veno (Path: ns-3.xx/src/internet/model/tcp-veno.{h, cc})

<h2>Week 1</h2>
 <input type="checkbox" name="req1" value="req1"> Create the wiki page<br>
 <input type="checkbox" name="req2" value="req2"> Study the paper ns-3 code for TCP Veno (Path: ns-3.xx/src/internet/model/tcp-veno.{h, cc})<br>