Welcome to the NDP Repository. 

NDP is a redesign of the datacenter transport stack including switches, transport protocol and endpoint implementations. A great way to start learning about NDP is to watch this short [movie clip](https://www.youtube.com/watch?v=BO0QhaxBRr0). You can find a more detailed overview of NDP operation in the [overview](NDP-Overview) page and in the Sigcomm 2017 [paper](http://nets.cs.pub.ro/~costin/files/ndp.pdf). 

The purpose of this repo is to help researchers and practitioners experiment with NDP. The resources included in this repo include:
* The NDP implementation in the htsim simulator: [code](https://github.com/nets-cs-pub-ro/NDP/tree/master/sim),  [documentation](https://github.com/nets-cs-pub-ro/NDP/wiki/NDP-Simulator)
* The NDP stack implementation in Linux (based on DPDK): [code](https://github.com/nets-cs-pub-ro/NDP/tree/master/host_impl), [documentation](https://github.com/nets-cs-pub-ro/NDP/blob/master/host_impl/README.md)
* The NetFPGA switch implementation [code](https://github.com/nets-cs-pub-ro/NDP/tree/master/switch/netfpga),  [documentation](https://github.com/nets-cs-pub-ro/NDP/wiki/NDP-Switch-NetFPGA)
* The P4 switch implementation: [code](https://github.com/nets-cs-pub-ro/NDP/tree/master/switch/P4), [documentation](https://github.com/nets-cs-pub-ro/NDP/wiki/NDP-Switch---P4)
* The NDP switch software implementation over DPDK (broken currently; no plans to release).

NDP is the result of a three year collaboration between University Politehnica of Bucharest (Costin Raiciu, Alexandru Agache and Andrei Voinescu), University College London (Mark Handley) and University of Cambridge (Gianni Antichi, Marcin Wojcik and Andrew Moore). Funding for this work has been partly provided by Trilogy 2 FP7 and SSICLOPS H2020 projects (European Commission).
