# Creating The Axi Dma Demo Project From Scratch

This folder contains everything needed to recreate the Axi Dma Demo project and build it. But what if you want to recreate the project from scratch? Why would we do this?

There are several reasons:

1. We will learn exactly how to configure the various IP blocks in Vivado and understand what they do.
1. We will learn to implement and then use our very own IP blocks in our Vivado Designs.
1. We will become familiar with the ins and outs of Xilinx's proxy Dma Driver.
1. We will learn to interact with the stream data from our own applications.

## First Things First

I am using Vivado 2024.2, which you can download for free - you just need to create an AMD account first. I installed Vivado and Vitis, along with the board files. If you use a different version of Vivado to follow along you may need to change the steps accordingly.

I run Windows and my project files are all located in the C:\Development\KriaProjects\KriaAxiDma directory. If you run Linux, or want to use a different location, you will need to alter the steps shown here accordingly.

Vivado is confused by Windows style paths so I will often write file paths with a forward slash ("/") as the path delimiter, e.g. C:/Development/KriaProjects/KriaAxiDma. You should do the same where indicated if you are also running on Windows.

**A Note On Terminology** Some of the ARM Documentation uses the terms Manager/Subordinate when describing AXI systems. The AMD/Xilinx IP documentation uses the terms Master/Slave. The terms are interchangeable, they both refer to the exact same thing. I am using the AMD/Xilinx convention here so as to match the convention used in the IP Block documentation and in Vivado. This is to help make it easier to follow the tutorial and avoid confusion, especially for those who use English as a _second_ language.

So let's get started...

## Building The Firmware.

We will need to create a firmware project and export it from Vivado. Using DMA is going to mean using all three versions of the AXI protocol used by Xilinx - AXI-4, AXI-4 Lite and the AXI-4 Stream protocol. To implement all of these ourselves in HDL would take an exorbitantly long time, so we are going to leverage some of the IP blocks that are distributed with Vivado to do a lot of the heavy lifting for us. To leverage these IP blocks we need to create a Block Design and add our FPGA code to it.

We could do the entire thing, including the FIFO, using IP blocks in the Block Design but one of the most important ways to leverage the Kria SOM is to include our own custom firmware within it. So we will use the IP that comes with Vivado to handle the AXI-4 streams to get data in and out of the firmware from the DDR4 memory via DMA, while we use our own firmware to handle the AXI stream interfaces to run data through our own FIFO.

### Create The Project

Open Vivado. There are two ways you can create a new project:

1. You can click Create Project on the Quick Start panel or
1. You can use the File->Project->New... menu option

This will open the New Project wizard. Click Next on this wizard.

Now we have to give our project a name and location. We are going to call the project "axi_dma_demo" and we are going to use c:/Development/KriaProjects/KriaAxiDma/firmware as the project location. Make sure that the "Create project subdirectory" option is checked and click Next.

Now we specify the Project Type. This will be an RTL Project so select that option if it is not selected already. We aren't going to specify project sources at this time so make sure that the "Do not specify project sources at this time" option is checked. Now click Next once more.

We now need to select the part for our project. Vivado allows you to select from a list of parts or from a list of development board files. Select the Boards option, scroll down and then select the Kria KR260 Robotics Starter Kit SOM. Click Next.

<p>
  <img src="media/DefaultPartSelect.png"><br>
  <em>Default Part Selection</em>
</p>

Now we should see the summary screen indicating the type of project and the selected board. Click Finish to exit the wizard and create the project.

### Setting Up The Project Defaults

<p>
  <img src="media/VivadoProject.png"><br>
  <em>Vivado Project Screen</em>
</p>

Before we go any further we need to set up the project defaults. On the left hand side of the Vivado main form you will see a panel called Flow Navigator. The top section of the Flow Navigator panel is called **Project Manager**. Within **Project Manager** click on Settings to bring up the Settings dialog.

The first thing to do here is to click on the General option under Project Settings. On this screen you will see a Default Language option. Open the combo box and choose VHDL as the default language.

Next click on Synthesis. In the Settings section of the Synthesis screen there is an option to change the Incremental Synthesis setting. Click on the button labeled "..." and on the dialog that opens select the "Disable Incremental Synthesis" radio button. Click OK to save the Incremental Synthesis selection and then click OK again to save the Project Settings.

### Creating A Constraints File

Before we get into the nitty gritty of creating a firmware design we are going to need a constraints file for our KRIA SOM, just like any other FPGA. The Kria SOM consists of a System On Chip (SOC), the FPGA fabric of which is wired to external pins. To generate a bitfile Vivado is going to need a constraints file to map those pins to outputs in the block diagram.

Go to the Sources panel, right click on constraints and select Add Sources from the pop-up menu. Ensure that "Add or create constraints" is selected and click Next.

On the next screen click Create File. We don't need to get creative with the name, just call it "top" and click OK. Now, under the constrs_1 branch of the Constraints tree you should see a top.xdc file.

But what goes in it? For the purposes of this exercise we will reuse the existing [constraints file](https://github.com/ntavendale/KriaProjects/blob/main/KriaAxiDma/firmware/constraints/top.xdc). This file contains external clock definitions, the fan speed pin, and the pin outs for the PMOD 4 interface. In addition to these things there are also some settings related to bitfile compression.

### Add A Block Design And Set Up The ZYNQ UltraSCALE+

Under Project Manager, in the left most panel, go to the IP Integrator section and click "Create Block Design". Again, we aren't going to be too creative with our naming, so we will just call it "axi_dma". Click OK to create the block design.

Once the Block Design is created you should see a blank design with a "+" in the middle of the screen. Click the "+" symbol to bring up a searchable list of IP blocks. Type "zynq" into the search field and then double click the "Zynq UltraScale+ MPSoC" option. This will add a Zynq UltraScale+ IP block to the screen. Select the Zynq block in the block design (it will turn orange when you do), go to the Block Properties panel and rename the block to "ZYNQ".

There should be a green bar at the top of the block diagram. Go to this bar and select "Run Block Automation".

<p>
  <img src="media/BlockAutomation.png"><br>
  <em>Block Automation For Zynq UltraScale+ IP Block</em>
</p>

Ensure that the renamed ZYNQ IP Block is selected and that the "Apply Board Presets" option is checked. Click OK. Your ZYNQ block should now look like the one below.

<p>
  <img src="media/ZynqInitial.png"><br>
  <em>Initial Zynq Block</em>
</p>

Applying the board presets has added some more features to the ZYNQ block. Most obviously we see the two AXI high performance master ports: M_AXI_HPM0_FPD & M_AXI_HPM1_FPD. These ports allow the software running on ARM devices to read and write to and from memory mapped peripherals. In our design we will use them to write to the memory mapped registers that control DMA reads and DMA writes.

But what about the DMA data itself? For that we will need to add to the ZYNQ Block. Double click the ZYNQ block in the block design to get the Re-Customize IP form.

Go to PS-PL Configuration and open the Slave Interface. We will enable a single slave interface for reading and writing DMA data in and out of memory. Since DDR4 is single channel we only need the one. Enable the AXI HPC0 FPD slave interface.

<p>
  <img src="media/ReCustomizeForDMA.png"><br>
  <em>Enabling AXI HPC0 FPD slave interface</em>
</p>

Once we have done that there is one more thing we need to do. It's not strictly necessary, but it is a convenience feature. The default fan speed is full speed and the fan can get loud. So we want to enable fan control via PWM. To do this we need to take one of the Triple Timer Counters, TTC 0, and route it to the fan via Extended Multiplexed I/O.

Go to I/O Configuration -> Low Speed -> Processing Unit -> TTC. By default TTC 0-3 should all be checked. Expand TTC 0. Check the Waveout checkbox and select EMIO in the combo box next to it, like the figure below.

<p>
  <img src="media/ReCustomizeForFanSpeed.png"><br>
  <em>Routing TTC 0 to EMIO for fan control</em>
</p>

Once these two items have been configured click OK. The ZYNQ block should now look like this:

<p>
  <img src="media/ZYNQBlockFinal.png"><br>
  <em>Completed ZYNQ Block</em>
</p>

We now have a ZYNQ block with two master Axi ports for Axi-Lite DMA control, one slave Axi port for Axi-4 data in/out, and EMIO output for fan control (emio_ttc0_wave_o).

### Setting Up The Fan Controller

The fan speed is controlled with Pulse Width Modulation (PWM). To set the speed we are going to use the emio_ttc0_wave_o output. This output is a 3 bit counter [2:0]. We are going to route bit 1 of this counter through the Programmable Logic (PL) to the physical fan PWM pin. To extract bit 1 we are going to use a Slice IP block.

Right click anywhere in the block design's empty space and select Add IP from the pop-up menu. In the search bar type "Slice". You should get a few options coming up. The one you want is simply called Slice. Double click on it to add a slice to the block design. Go to the Block Properties and rename it to "fan_out_slice".

Now double click on it to bring up its configuration dialog. Since the emio_ttc0_wave_o output is a 3 bit counter the Din Width is set to 3. We are routing bit 1, and only bit 1, to the fan's PWM pin so Din From and Din Down To should both be set to 1. This should slice a single bit from the counter. The Dout Width is auto calculated and should be 1. Click on OK.

<p>
  <img src="media/SliceConfig.png"><br>
  <em>Slice configuration</em>
</p>

Now select the Dout[0:0] pin by clicking on it. It should turn orange. Right click on the pin and select "Make External" from the pop-up menu. This should create an external pin connected to Dout[0:0]. Highlight that pin and proceed to rename it "fan_en_b". If you go into the constraints file, top.xdc, you will notice that the fan_en_b output is associated with package pin A12.

Now finally connect the emio_ttc0_wave_o[2:0] output of the ZYNQ block to the Din[2:0] input of the fan_out_slice.

<p>
  <img src="media/FanOutSlice.png"><br>
  <em>Final Fan Out Slice</em>
</p>

### Adding In The System Reset

Any Programmable Logic of any complexity will need to be reset. Resets can come from the processor or from external events like button pushes. When they occur they need to be synchronized with the clock. For this we use a Processor System Reset IP Block.

Right click on the block design and select Add IP. Type "reset" into the search box when it appears and select Processor System Reset to add it to the block design. Using Block Properties rename this IP block as "Reset_Sync".

Now we can run the Connection Automation from the green bar at the top. Ensure All Automation is checked in the dialog (all checkboxes should be checked) and click OK. Connection Automation should connect the pl_resetn0 pin on the ZYNQ block to the ext_reset_in pin on the Reset block. It will also connect the pl_clk0 pin on the ZYNQ block to the slowest_sync_clk pin on the Reset block.

After connection automation completes we will need to manually connect the maxihpm0_fpd_aclk, maxihpm1_fpd_aclk & saxihpc0_fpd_aclk pins to the slowest_sync_clk pin on the Reset block. These are the clock signals for the two master Axi control ports and the Axi slave data port.

<p>
  <img src="media/InitialReset.png"><br>
  <em>Initial Reset Configuration</em>
</p>

### Adding In DMA

Now that we have set up the PS/PL interface, the system reset and the fan control, we need to add in the Direct Memory Access (DMA) that will read and write our data to and from the DDR4 memory.

Right-click on the block design and select Add IP. Type "Direct" into the search bar and then double-click on the "AXI Direct Memory Access" entry. Rename this IP block "axi_dma" and then once again click "Run Connection Automation" on the green bar at the top of the block design.

When the "Run Connection Automation" dialog appears, check the All Automation check box and click OK. If there is still a green bar at the top of the block design, repeat the Connection Automation steps a second time. Doing this will add some more IP blocks; you should now see two AXI SmartConnect IP blocks.

Before we get to them, let's configure the AXI Direct Memory Access. Double-click on the IP block to bring up the Re-customize IP dialog.

By default, the Xilinx AXI Direct Memory Access IP block uses Scatter-Gather (SG) mode, which automates multi-buffer and non-contiguous transfers using descriptor chains. We are going to use standard (Simple) DMA, which moves a single contiguous buffer per transfer, so uncheck the "Enable Scatter Gather Engine" option. We also want to increase the width of the Buffer Length Register to 24. The address width should be 64 bits. When the dialog is set up like the image below click OK.

<p>
  <img src="media/DmaConfig.png"><br>
  <em>Dma Configuration</em>
</p>

Now that we have configured our DMA, let's discuss the two AXI SmartConnect IP blocks added by Vivado when we ran Connection Automation. As seen in the previous dialog, the Memory Map Data Width and Stream Data Width are both 32 bits. However, if you remember back to when we set up the PS/PL interface, the data width of the ports for the DMA data and control signals is 128 bits. One of the jobs of the SmartConnects is to reconcile these differences by either padding the data going in or reducing the width of the data coming out. Let's look at the two individually.

The AXI Direct Memory Access has two data ports for accessing the memory. M_AXI_MM2S is the master port that initiates a read from the DDR memory to the Programmable Logic fabric on the SoC. MM2S means Memory Map to Stream. The second master data port, M_AXI_S2MM, is used to write data to the memory. S2MM means - you guessed it - Stream to Memory Map. Both of these ports are master ports since, whether reading or writing, it is the AXI Direct Memory Access block that will initiate and control the data transfer. Whether reading or writing, however, it will use a single slave port on the MPSoC, S_AXI_HPC0_FPD.

The SmartConnect handling the data can switch between the read and write masters on the AXI Direct Memory Access depending on which is needed. Since the DDR4 memory is single-channel, it can only do one at a time. We want to rename this SmartConnect "Axi_Data_SMC".

The AXI Direct Memory Access also has control ports. DMA reads and writes are started and stopped by writing control words to registers at certain addresses. The second SmartConnect takes the signals controlling the reads and writes coming from the two master ports on the PS/PL interface - M_AXI_HPM0_FPD and M_AXI_HPM1_FPD - and funnels them to the slave port, S_AXI_LITE. We want to rename this SmartConnect "AXI_Control_SMC".

### Interrupts

If you look at the AXI Direct Memory Access block you will see two unconnected pins, mm2s_introut & s2mm_introut. These pins are the interrupt controllers for the read and write channels. They aren't configured in Vivado but instead through wriitng values into the control registers. However they must still be connected to the pl_ps_irq[1:0] bus on the ZYNQ block. To do this we need to concatenate the two bit signals into a 2 bit wide bus signal.

Right-click on the block design and select Add IP. Type "Concat" and then select the Concat option from the list. Reame it to "InterruptsConcat". Connect the mm2s_introut & s2mm_introut to the in0[0:0] & in1[0:0] pins respectively. Connect the dout[1:0] pin to the pl_ps_irq[1:0] pin on the ZYNQ block.

<p>
  <img src="media/Interrupts.png"><br>
  <em>Interrupts Concatenation</em>
</p>

Now go to the button bar at the top of the diagram tab and click on the Regenerate Layout button. It's the small circle with the arrow.

<p>
  <img src="media/RegenerateLayout.png"><br>
  <em>Regenerate Layout</em>
</p>

Clicking this button will re-arrange the layout of the block design to look something like this:

<p>
  <img src="media/IPBlocksLayout.png"><br>
  <em>Layout of IP Blocks</em>
</p>
