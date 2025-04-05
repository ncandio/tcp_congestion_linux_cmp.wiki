# The Evolution of TCP Congestion Control Protocols

TCP (Transmission Control Protocol) congestion control is a fascinating story of network engineering that evolved in response to real-world challenges. I'll outline the key developments in this area for your wiki.
Early Internet and Congestion Collapse
In the early days of the ARPANET and nascent Internet (1970s-early 1980s), congestion control wasn't built into TCP. As network traffic grew, the Internet experienced what became known as "congestion collapse" - a phenomenon where increased traffic paradoxically resulted in decreased useful work done by the network.
Jacobson's Algorithm and TCP Tahoe (1988)
The first major breakthrough came in 1988 when Van Jacobson addressed this problem in his seminal paper "Congestion Avoidance and Control." Jacobson introduced several key mechanisms:

Slow Start: Begin transmission conservatively, then exponentially increase rate
Congestion Avoidance: Linear growth once a threshold is reached
Fast Retransmit: Quicker recovery from packet loss

These algorithms were implemented in the 4.3BSD Tahoe release, creating the first TCP with congestion control.
TCP Reno (1990)
The next significant development was TCP Reno, which improved upon Tahoe by adding:

Fast Recovery: After detecting packet loss through duplicate ACKs, avoid returning to slow start

TCP Vegas (1994)
Developed at the University of Arizona, TCP Vegas took a different approach:

Used RTT (Round-Trip Time) measurements to detect congestion before packet loss occurs
Attempted to maintain an optimal number of packets in transit

TCP SACK and TCP New Reno (Mid-1990s)

Selective Acknowledgment (SACK): Allowed more efficient handling of multiple packet losses
TCP New Reno: Enhanced Fast Recovery to handle multiple packet losses from a single window

Explicit Congestion Notification (ECN) (2001)
ECN introduced a mechanism for network devices to signal congestion explicitly without dropping packets, standardized in RFC 3168.
High-Speed TCP Variants (2000s)
As bandwidth increased dramatically, traditional congestion control proved inefficient for high bandwidth-delay product networks:

BIC and CUBIC (2004-2006): Optimized for high-speed networks, CUBIC became the default in Linux
Compound TCP: Microsoft's approach for Windows, combining delay-based and loss-based approaches
FAST TCP: Caltech's delay-based algorithm for high-speed networks

Datacenter-focused Variants (2010s)
Special environments like datacenters required specialized approaches:

DCTCP (Data Center TCP): Fine-grained congestion feedback for datacenter environments
Swift: Designed for ultra-low latency in datacenter networks

Bufferbloat Solutions
The bufferbloat problem (excessive buffering in networks) led to:

CoDel and FQ-CoDel: Active Queue Management techniques
BBR (Bottleneck Bandwidth and RTT): Google's model-based approach (2016) that measures both bandwidth and RTT

Recent Developments (2020s)

BBRv2/v3: Google's continued refinement of BBR
L4S (Low Latency, Low Loss, Scalable Throughput): A new architecture for ultra-responsive low-queue networks
TCP Prague: Implementation designed to support L4S

Standardization and Implementation
Throughout this evolution, the IETF (Internet Engineering Task Force) has played a crucial role in standardizing these protocols, while different operating systems have implemented variations:

Linux typically adopts newer algorithms quickly (CUBIC, BBR)
Windows has used Compound TCP and, more recently CUBIC
BSD derivatives and macOS have their own evolutionary paths

This history represents a remarkable example of Internet engineering responding to real-world challenges through continuous innovation and adaptation.