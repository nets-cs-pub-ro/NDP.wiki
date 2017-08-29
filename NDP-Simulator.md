To get started with the simulator code, first clone the NDP repository. The simulator code is in the sim/ directory. The code has mostly been developed on MacOSX, but should compile fine on Linux/Windows too.

## Building the simulator
Running make in the sim directory will compile the TCP, NDP, htsim and network source files. The code here is not datacenter specific. The output of this phase should be libhtsim.a which is needed to build the datacenter code (the library is statically linked in all the htsim_ executables in datacenter/).

To build the output parser tool (parse_output) run make parse_output. This will create an executable with the same name.

Next, go to the datacenter folder and run make. This should compile all the datacenter topologies that htsim supports as well as create many executables (called htsim_...) that are meant to run different exeperiments. An htsim_X executable results from a corresponding main_X source file that sets up and runs the experiment.

## Running your first experiment

Now that we've compiled the simulator, let's get started. Type the following command:

    ./htsim_ndp_permutation -strat perm -nodes 16 -conns 16 -cwnd 30

This will create a FatTree topology containing 16 servers (k=4) where all links run at 10Gbps. The experiment will run a permutation traffic matrix containing 16 connections, where each server sends and receives exactly one long running NDP connection. The initial window used by the NDP senders is set to 30. Finally, packets are spread across the available paths using the perm strategy: each source will send packets on a random permutation of paths in a round-robin manner. After all paths have been visited, the permutation is regenerated. This ensures that there is no long-lived congestion at any of the ports in the core of the network.

By default, all experiments will output results in a file called logout.dat. To parse these results, run the following command: 

    ../parse_output logout.dat -ndp -show

The output should be look like this:

    9857.16 Mbps val 354 name ndp_sink_15_13(0)
    9856.08 Mbps val 350 name ndp_sink_14_1(0)
    9855.36 Mbps val 346 name ndp_sink_13_9(0)
    9856.80 Mbps val 342 name ndp_sink_12_14(0)
    9855.36 Mbps val 338 name ndp_sink_11_3(0)
    9855.00 Mbps val 334 name ndp_sink_10_7(0)
    9855.72 Mbps val 330 name ndp_sink_9_15(0)
    9856.80 Mbps val 326 name ndp_sink_8_10(0)
    9855.72 Mbps val 322 name ndp_sink_7_2(0)
    9857.52 Mbps val 318 name ndp_sink_6_5(0)
    9859.32 Mbps val 314 name ndp_sink_5_4(0)
    9855.72 Mbps val 310 name ndp_sink_4_8(0)
    9855.36 Mbps val 306 name ndp_sink_3_6(0)
    9855.72 Mbps val 302 name ndp_sink_2_12(0)
    9859.32 Mbps val 298 name ndp_sink_1_0(0)
    9856.08 Mbps val 294 name ndp_sink_0_11(0)
    Mean of lower 10pc (1 entries) is 1231875000.000000 total mean 1232055000.000000  mean2 0.000000

