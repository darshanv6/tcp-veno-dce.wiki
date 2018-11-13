# Final

## Simulation of TCP Veno over Dumbbell Topology
## Trial and error approach

### Approach 5

The following results are obtained over dumbbell topology with five nodes on either side of the routers with parameters set as shown.

* Bandwidth between node and router : 4 Mbps
* Bandwidth between router and router : 10 Mbps
* Delay between two routers : 60ms
* Delay between node A and router : 120ms
* Delay between node B and router : 120ms
* Delay between node C and router : 120ms
* Delay between node D and router : 120ms
* Delay between node E and router : 120ms
* Initial congestion window size : 10
* dataSize :1460

Also during simulation ECN is disabled.
With enabling Prr the graphs obtained are shown below.
with enabling SACK in Linux and disabling FACK,DSACK in Linux as they are not implemented in NS3<br>
Different trail were done on the bases on FACK,SACK,DSACK, <br>Along congestion window size reduced to 0 but still the graph had a pattern similar to Linux stack but they did not coincide all the time. 

Using Linux and ns3 Stack, the congestion window and queue graphs are as follows.

### cwndA
![cwndA](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/CwndA.png)
### cwndB
![cwndB](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/CwndB.png)
### cwndC
![cwndC](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/CwndC.png)
### cwndD
![cwndD](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/CwndD.png)
### cwndE
![cwndE](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/CwndE.png)
### Queue 
![queue](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/Final/Queue%20comparison.png)
### Result 
The Graphs seems to be somewhat converging compared to previous results.
Next we trying to find how additive increase of Linux is so high than NS3 additive Increase <br>
Finding out why there are no timeout in linux