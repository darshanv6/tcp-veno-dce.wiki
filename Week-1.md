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

## Congestion Control Based on Connection State

There are several algorithms used by Veno from different TCP used and how it modifies them:
a) Slow Start Algorithm(SS): During the starting phase of connection TCP Reno sets its window size to one.After each packet is ack the window size keeps on increasing by one. this results in exponential increase of the sending rate over time until packet loss is experienced Veno uses same initial slow start algorithm as Reno 

b) Additive Increase Algorithm: another factor along with the window size is window threshold parameter if the window size is below the threshold then slow start algorithm adjusts the window size if it is more than the threshold then window increase rate will be reduced to prevent congestion 

> If ( N < β)       // available bandwidth not fully utilized set cwnd = cwnd+1/cwnd when each new ACK is received

> else if (N => β)  // available bandwidth fully utilized set cwnd = cwnd+1/cwnd when every other new ACK is received

where N = backlog packets and β = buffer exceeds

c) Multiplicative Decrease Algorithm:In Reno, there are two ways to detect packet loss. A packet can be declared to be
lost if it has not been acknowledged by the receiver when a timer expires. If that is the case, the slow-start algorithm is initiated and again with ssthresh set to cwnd/2 and cwnd reset to one. The expiration of timer is interpreted as an indication of severe congestion. Veno does not modify this part of the algorithm.

Reno also employs another algorithm, fast retransmit, to detect packet loss. Each time the receiver in a Reno connection receives an out-of-order packet, it retransmits the last ACK to the sender. In Reno, when the sender receives three duplicate ACKs, it
declares the corresponding packet to be lost even if the timer
has not expired. A complementary algorithm to fast retransmit,
called fast recovery, is then employed to alleviate the conges-
tion as follows.
1) Retransmit the missing packet
> set ssthresh = cwnd/2
> set cwnd = ssthresh + 3
2) Each time another dup ACK arrives, increment cwnd by
one packet.
3) When the next ACK acknowledging new data arrives, 
> set cwnd to ssthresh (value in step 1).

Veno modifies only the part in step 1 where ssthresh is set.
Specifically

> if (N < β) // random loss due to bit errors is most likely to have occurred

> ssthresh = cwnd*(4/5);

> else ssthresh = cwnd/2; // congestive loss is most likely to have occurred other words, if the connection is not in the congestive state (N < β), Veno assumes that the loss is random.

In summary, Veno only refines the additive increase, multiplicative decrease (AIMD) mechanism of Reno. All other parts of Reno, including initial slow start, fast retransmit, fast recovery, computation of the retransmission timeout, and the backoff algorithm remain intact. Only the sender stack is modified.

A final point to be noted is that the clock resolution in the conventional TCP is 500 ms, which is too coarse grained for the measurement of RTT for calculation of the Actual and Expected rates. In Veno, a millisecond resolution timestamp is recorded for each transmitted segment once the connection leaves the initial slow start stage.