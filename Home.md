# ns-3-examples
Examples for TCP Performance Evaluation in ns-3
## Example 1
Performance of TCP is evaluated when there is no background traffic. The network consists a source sending TCP packets to a sink through two intermediate routers. 
### Topology

   N1------R1-------R2------N2

Link between routers: 1 Mbps capacity, 3ms delay

Other links: 10 Mbps capacity, 1ms delay
### Performance metrics
We examine the effect of buffer size at R1 on the TCP throughput. We also monitor the rate of change of congestion window over time.
### Simulation
We run the simulation for 10 seconds to get steady-state results. 


