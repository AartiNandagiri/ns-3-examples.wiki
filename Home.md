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
### Results
1. Congestion Window as a function of time
![Congestion Window as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/1Cwnd.png)

2. Average throughput as a function of time
![Average throughput as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/1TputvsBuffer.png)

## Example 2
Performance of TCP is evaluated in the presence of background traffic. The network consists a source sending TCP packets to a sink through two intermediate routers. The bottleneck link is shared by a flow of video traffic. A trace of packets for the movie Jurassic Park is sent over the network. 
### Topology


Bottleneck link: 1Mbps capacity, 3ms delay

Other links: 10Mbps capacity, 1ms delay
### Performance metrics
We examine the throughput of the TCP flow at R1.
### Simulation
The TCP flow starts first followed by the UDP flow after 10 seconds. We run the simulation for 200 seconds.
### Results
1. TCP throughput as a function of time
![TCP throughput as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/2TputvsTime.png)

## Example 3
Performance of Random Early Detection (RED) is evaluated against First In First Out (FIFO) with droptail. The network consists of five clients sending TCP packets to their corresponding servers through two routers. We first run the simulation with FIFO on R1 and then replace it with RED.
### Performance metrics
We examine the queue length (buffer occupancy) at R1.