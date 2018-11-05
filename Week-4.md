<h3>Creating a topology</h3>

[[https://github.com/darshanv6/tcp-veno-dce/blob/master/topology.jpg|alt=Topology]]

Part (a) corresponds to a dumbbell topology & part (b) corresponds to gfc topology. We have chosen gfc topology where TCP Veno will be implemented. 
`Advantages of gfc topology

The advantages of using this topology are many. Firstly, every node is free to broadcast its own data across the network, and every other node is generally able to receive these broadcasts. Nodes use the destination address included with the data packets to determine whether the data is intended for them. This transmission principle enables direct cross-traffic among controllers, which means that communication does not have to be routed through a dedicated master or managing node. In synchronized production segments, for instance, this feature makes it possible to synchronize the rotary encoders on every drive with a master encoder. For distributed safety architectures, direct cross-traffic among safety components is a basic prerequisite. The advantages are many: time savings, simplified systems and a reduction in control tasks that allows the use of less expensive controllers in many areas. 

<h3> Comparison on TCP Veno on Linux and ns-3</h3>

[[https://github.com/darshanv6/tcp-veno-dce/blob/master/IMG-20181104-WA0001.jpg|alt=Topology]]

As observed, linux graph increases its cwnd at a slower pace compared to ns-3 graph. Due to the steep climbs as seen in the ns3 graphs, the multiplicative decrease on packet losses causes its net throughput to be lesser than the corresponding linux implementation. Here, ns3 graph is seen to be more aggressive as it demands high bandwidth, which is characteristic of TCP Reno. Meanwhile, linux graph shows that the implementation in linux makes efficient use of the available bandwidth, allowing it to give a better performance than the ns-3 implementation.


