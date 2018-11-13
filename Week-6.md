# Week 6 Synopsis

## Simulation of TCP Veno over Dumbbell Topology
## Trial and error approach

### Approach 4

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

Also during simulation ECN is disabled.
With enabling Prr the graphs obtained are shown below.

Using Linux and ns3 Stack, the congestion window and queue graphs are as follows.

### cwndA
![cwndA](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/CwndA.png)

### cwndB
![cwndB](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/CwndB.png)

### cwndC
![cwndC](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/CwndC.png)

### cwndD
![cwndD](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/CwndD.png)

### cwndE
![cwndE](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/CwndE.png)

### Queue 
![Queue Comparison](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/set3/Queue%20comparison.png)

### Result 
The Graphs seems to be somewhat converging compared to previous results.
Next we try disabling FACK,SACK,DSACK for linux stack and reduce more bandwidth.

### Approach 5

The following results are obtained over dumbbell topology with five nodes on either side of the routers with parameters set as shown.

* useEcn 1
* queue_disc_type ns3::FifoQueueDisc
* dataSize 1446
* delAckCount 2
* stopTime 30
* Bandwidth between node and router : 10 Mbps
* Bandwidth between router and router : 1 Mbps

### CwndA
![CwndA](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/CwndA.png)

### CwndB
![CwndB](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/CwndB.png)

### CwndC
![CwndC](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/CwndC.png)

### CwndD
![CwndD](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/CwndD.png)

### CwndE
![CwndE](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/CwndE.png)

### Queue Comparision
![CwndE](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/9/Queue-comparison.png)

### Result

By changing the bandwidth and enabling ECN, we have got graphs which match. But the queue size graph still varies a lot. 

### Approach 6

The following results are obtained over dumbbell topology with five nodes on either side of the routers with parameters set as shown.


* Bandwidth between node and router : 100 Mbps
* Bandwidth between router and router : 100 Mbps
* Delay between two routers : 0.00075ms
* Delay between node A and router : 0.00025ms
* Delay between node B and router : 0.00010ms
* Delay between node C and router : 0.00005ms
* Delay between node D and router : 0.00025ms
* Delay between node E and router : 0.00005ms
* Initial congestion window size : 10

Also during simulation ECN is disabled.
With disabling PRR the graphs obtained are shown below.
Disabling FACK,SACK,DSACK

Using Linux and ns3 Stack, the congestion window and queue graphs are as follows.

### cwndA
![cwndA](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/CwndA.png)

### cwndB 
![cwndB](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/CwndB.png)

### cwndC 
![cwndC](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/CwndC.png)

### cwndD 
![cwndD](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/CwndD.png)

### cwndE 
![cwndE](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/CwndE.png)

### Queue 
![queue](https://github.com/darshanv6/tcp-veno-dce/blob/master/Results/2.1/Queue%20comparison.png)
### Result 
The Graphs shows that disabling SACK affects Linux SACK more compared to FACK,DSACK.