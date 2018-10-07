# Week 1 Synopsis

## Introduction

TCP is a reliable connection-oriented protocol that implements flow control by means of a sliding window algorithm. TCP Tahoe and Reno, which make use of the slow start (SS) and congestion avoidance (CA) algorithms to adjust the window size, have enjoyed much success to date. 
The Reno algorithm, however, is increasingly being stretched by the emergence of heterogeneity on the Internet in which different segments of the network may have widely different characteristics. Reno treats the occurrence of packet loss as a manifestation of network congestion. This assumption may not apply to networks with wireless channels, in which packet loss is often induced by noise, link error, or reasons other than network congestion. This type of packet loss is called Random loss.  Misinterpretation of random loss as an indication of network congestion causes Reno to back down the sending data rate unnecessarily, resulting in significant performance degradation. TCP Vegas offers proactive congestion detection. TCP Vegas offers higher throughput compared to Reno but its performance degrades when they coexist with other Reno connections. 
In TCP Vegas, the Actual and Expected rates are: 

> Expected Rate = cwnd/BaseRTT
> Actual Rate = cwnd/RTT

where cwnd is the current TCP window size, BaseRTT is the minimum of measured round-trip times, and RTT is the smoothed round-trip time measured. The difference in the rate is: 

> Diff = Expected - Actual

When RTT>BaseRTT, there is a bottleneck link where the packets of the connection accumulate. Let the backlog at the queue be denoted by N. We have 

> RTT = BaseRTT + N/Actual
> N = Actual*(RTT - BaseRTT)
> N = Diff*BaseRTT

Vegas attempts to keep N to a small range by adjusting the TCP window size proactively, thus avoiding packet loss due to buffer overflow altogether. Unfortunately, this proactive window adjustment also puts Vegas at a disadvantage when there are coexisting Reno connections in its path since it is less aggressive than Reno’s policy, which continues to increase window size until packet loss occurs.

The second problem with Vegas is that the backlog it measures is not necessary the data backlog. In asymmetric networks where the bottleneck link is on the reverse path, the backlog N as indicated by the above equation may be due to the backlog of TCP acknowledgment on the bottleneck link. Because of this backlog, Vegas would not continue to increase the window size to allow a higher data-sending rate on the forward path even though its forward path is still congestion free. Reno, in contrast, probes for additional forward bandwidth by increasing window size continually. 

<b>Congestion Control Based on Connection State</b><br>
there are several algorithms used by veno from different TCP used and how it modifies them.<br>
a) Slow Start Algorithm(SS): During the starting phase of connection TCP Reno sets its window size to one.After each packet is ack the window size keeps on increasing by one. this results in exponential increase of the sending rate over time until packet loss is experienced veno uses same initial slow start algo as Reno <br>

b) Additive Increase Algorithm: another factor along with the window size is window threshold parameter if the window size is below the threshold then slow start algorithm adjusts the window size if it is more than the threshold then window increase rate will be reduced to prevent congestion 
<br>
> If ( N < B)       // available bandwidth not fully utilized<br>
  set cwnd = cwnd+1/cwnd when each new ACK is received<br>

> else if (N => B)  // available bandwidth fully utilized <br>
  set cwnd = cwnd+1/cwnd when every other new ACK is received<br>

where N = backlog packets and B = buffer exceeds
