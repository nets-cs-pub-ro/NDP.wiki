To get started with the NDP Switch on NetFPGA code, first clone the NDP repository. The code is in the switch/netfpga/ directory. You need a [NetFPGA-SUME](https://www.netfpga.org) to run this project.
All the information related on how to set up a NetFPGA-SUME box can be found in the [NetFPGA-SUME Wiki](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki).

_The NDP switch is a layer 2 learning switch with NDP capabilities. The forwarding table is limited to 16 entries._

## Building the bitfile

First, you need to have access to the NetFPGA-SUME codebase. This is because the NDP Switch on NetFPGA is based on the [Reference Switch Lite](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki/NetFPGA-SUME-Reference-Learning-Switch-Lite) project.

If you are **NOT** a member of the NetFPGA beta program, then you need to register [here](http://netfpga.org/site/#SUME_reg_form) to get access to the [NetFPGA-SUME-live repo](https://github.com/NetFPGA/NetFPGA-SUME-live)

If you have already access to the NetFPGA-SUME-live repo, then you just need to run the provided script:

    sh install_ndp.sh

The scripts will perform the following operations:
1. Clone the NetFPGA-SUME-live repository (**IMPORTANT**: you will be asked to insert your github credentials in order to successfully execute the command.
2. Checkout the NetFPGA-SUME release 1.5. This is because, the NDP switch has been successfully tested with that specific NetFPGA version.
3. Add the NDP specific modules located in ./ndp_modules/* in the freshly cloned NetFPGA-SUME-live library.
4. Patch some NetFPGA specific files to compile the NDP project.
5. Create both the NDP and NetFPGA cores (**WARNING**: this operation will take around 10 minutes, depending on the system).
6. Create the NDP bitfile (**WARNING**: this operation will take around 1 hour, depending on the system).

When the process is finished, the NetFPGA configuration bitfile for NDP will be found in ./NetFPGA-SUME-live/contrib-projects/ndp/bitfiles. Please, refer to the [NetFPGA-SUME Wiki](https://github.com/NetFPGA/NetFPGA-SUME-public/wiki) for any information related to NetFPGA-SUME programming and bring up.

## Running the NDP switch
Once the NetFPGA has been programmed with the freshly generated NDP, the board should behave as described in the apposite section of the NDP paper.

If you plan, to use the try the NDP switch in a FAT TREE topology, then keep in mind that the switch **DOES NOT** implement any kind of spanning tree mechanic. To perform the tests described in the paper, we disabled the broadcast on some specific ports in order to avoid closed loops.
Specifically, figure below represents the configuration we have used:


![Topology](https://www.cl.cam.ac.uk/~ga288/figures/ndp-topology-paper.png)

Once you have the bitfile created with the install_ndp.sh script, then you have an NDP switch that 








