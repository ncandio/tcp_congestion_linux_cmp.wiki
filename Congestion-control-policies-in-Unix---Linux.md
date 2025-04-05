# Early Internet and Congestion Collapse

## Introduction
In the vibrant beginnings of the ARPANET and the budding Internet during the 1970s and early 1980s, the absence of congestion control in TCP led us to confront a significant challenge known as "congestion collapse." This term describes a perplexing scenario wherein increased network traffic ironically reduced the efficiency of data transmission.

## Early Development: Jacobson's Algorithm and TCP Tahoe (1988)
The landscape began to transform in 1988 when Van Jacobson, through his groundbreaking paper "Congestion Avoidance and Control," tackled this issue head-on. He introduced several innovative mechanisms that laid the groundwork for more efficient networking:

- **Slow Start**: Initiate transmission cautiously and then exponentially ramp up the rate.
- **Congestion Avoidance**: Transition to linear growth once a specified threshold is crossed.
- **Fast Retransmit**: Expedite the recovery process from packet loss.

## TCP Reno (1990)
The next leap forward came with TCP Reno in 1990, which built upon Tahoe's foundations by incorporating:

- **Fast Recovery**: This clever approach allowed systems to skip returning to slow start upon detecting packet loss through duplicate ACKs.

## TCP Vegas (1994)
Developed at the University of Arizona, TCP Vegas embraced a fresh perspective:

- By utilizing Round-Trip Time (RTT) measurements, Vegas could identify congestion before packet losses occurred, striving for an optimal number of packets in transit.

## TCP SACK and TCP New Reno (Mid-1990s)
Advancements continued with TCP enhancements that significantly boosted efficiency:

- **Selective Acknowledgment (SACK)**: This feature improved the handling of multiple packet losses more effectively.
- **TCP New Reno**: Offering an even more robust Fast Recovery mechanism, this version adeptly managed multiple losses in a single transmission window.

## Explicit Congestion Notification (ECN) (2001)
In 2001, ECN emerged as a game-changer, allowing network devices to signal congestion explicitly without the need to drop packets, further improving reliability.

## High-Speed TCP Variants (2000s)
As bandwidth rapidly expanded, traditional congestion control methods struggled to keep up. Here’s where specific variants stepped in:

- **BIC and CUBIC (2004-2006)**: These were optimized for high-speed networks, with CUBIC eventually becoming the standard for Linux.
- **Compound TCP**: Microsoft’s innovative solution for Windows integrated both delay-based and loss-based approaches.
- **FAST TCP**: Developed by Caltech, this delay-based algorithm catered specifically to high-speed networks.

## Datacenter-focused Variants (2010s)
Recognizing the unique demands of datacenters, specialized variants emerged:

- **DCTCP (Data Center TCP)**: Offered detailed congestion feedback tailored for datacenter environments.
- **Swift**: This design targeted ultra-low latency in datacenter networks, enhancing performance.

## Bufferbloat Solutions
Addressing the prevalent bufferbloat issue—characterized by excessive buffering in networks—led to exciting developments:

- **CoDel and FQ-CoDel**: Innovations in Active Queue Management that counteract bufferbloat.
- **BBR (Bottleneck Bandwidth and RTT)**: Google introduced this model-based approach in 2016, measuring both bandwidth and RTT effectively.

## Recent Developments (2020s)
The journey of congestion control continues with remarkable advancements, including:

- **BBRv2/v3**: Google’s ongoing refinement of the BBR model.
- **L4S (Low Latency, Low Loss, Scalable Throughput)**: This innovative architecture paves the way for ultra-responsive low-queue networks.
- **TCP Prague**: A promising implementation designed to support L4S.

## Standardization and Implementation
Throughout this dynamic evolution, the Internet Engineering Task Force (IETF) has played a pivotal role in standardizing these protocols. Different operating systems have eagerly adopted various algorithms:

- Linux is known for its swift adoption of the latest algorithms, such as CUBIC and BBR.
- Windows has embraced Compound TCP and, more recently, CUBIC.
- BSD derivatives and macOS have generously explored their own unique trajectories.

This incredible history reflects a powerful example of how the engineering community has continually innovated and adapted to meet the real-world challenges of networking, fostering a vibrant and effective Internet for all!