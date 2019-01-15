# ns-3-examples
Examples for TCP Performance Evaluation in ns-3
## Example 1
Performance of TCP is evaluated when there is no background traffic. The network consists of a source node sending TCP packets to a destination node through two intermediate routers. 
### Topology

   N1------R1-------R2------N2

Link between routers: 1 Mbps capacity, 3 ms delay

Other links: 10 Mbps capacity, 1 ms delay
### Performance metrics
We examine the effect of buffer size on the TCP throughput at R1. We also monitor the rate of change of congestion window over time.
### Simulation
We run the simulation for 10 seconds to get steady-state results. 
### Results
1. Congestion Window as a function of time.
![Congestion Window as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/1Cwnd.png)

The graph shows that TCP receives acknowledgements at a constant rate in the absence of background traffic.

2. Average throughput as a function of time.
![Average throughput as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/1TputvsBuffer.png)

The graph shows that TCP does not perform well with small buffers. Larger buffers will not improve the performance of TCP as well.

## Example 2
Performance of TCP is evaluated in the presence of background traffic. The network consists of a source node (N0) sending TCP packets to a destination node (N2) through two intermediate routers. There is another flow of UDP packets from node N1 to node N3. Thus the bottleneck link is shared between the TCP flow and a UDP flow (video traffic). A trace of packets for the movie Jurassic Park is sent over the network. 
### Topology
![Network topology](https://github.com/AartiNandagiri/ns-3-examples/blob/master/2Topology.png)

Bottleneck link: 1 Mbps capacity, 3 ms delay

Other links: 10 Mbps capacity, 1 ms delay
### Performance metrics
We examine the throughput of the TCP flow at R1.
### Simulation
The TCP flow starts first followed by the UDP flow after 10 seconds. We run the simulation for 200 seconds.
### Results
1. TCP throughput as a function of time.
![TCP throughput as a function of time](https://github.com/AartiNandagiri/ns-3-examples/blob/master/2TputvsTime.png)

The graph shows that after 10 seconds due to the background video traffic, the throughput starts to vary. 
## Example 3
Performance of Random Early Detection (RED) is evaluated against First In First Out (FIFO) with drop-tail. The network consists of five clients sending TCP packets to their corresponding servers through two routers. We first run the simulation with FIFO on R1 and then replace it with RED.
## Network topology

Bottleneck link: 50 Mbps capacity, 10 ms delay

Other links: 100 Mbps, 1 ms delay

The maximum queue size at R1 is set to 100 packets.

RED parameters are set as follows: 

  -minimum threshold = 20 packets

  -maximum threshold = 80 packets

  -maximum packet drop probability = 0.1

  -weight parameter = 0.002

### Performance metrics
We examine the queue length (buffer occupancy) at R1.
### Simulation
The start time for the sources is set using an exponential distribution. We run the simulation for 20 seconds.
### Results
1. Evolution of buffer occupancy under FIFO and RED.
![Buffer occupancy comparison](https://github.com/AartiNandagiri/ns-3-examples/blob/master/qc.png)

The graph shows that buffer occupancy of RED is smaller than that of FIFO. The buffer is constantly full during congestion in case of FIFO whereas RED prevents the buffer from getting full.