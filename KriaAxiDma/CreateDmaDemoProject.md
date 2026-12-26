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

**A Note On Terminology** Some of the ARM Documentation uses the terms Manager/Subordinate when describing AXI systems. The AMD/Xilinx IP documentation uses the terms Master/Slave. The terms are interchangeable, they both refer to the exact same thing. I am using the AMD/Xilinx convention here so as to match the convention used in the IP Block documentation and in Vivado. This is to help make it easier to follow the tutorial and avoid confusion, especially for those for whom English is a second language.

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

If you look at the AXI Direct Memory Access block you will see two unconnected pins, mm2s_introut & s2mm_introut. These pins are the interrupt outputs for the read and write channels. They aren't configured in Vivado but instead through writing values into the control registers. However, they must still be connected to the pl_ps_irq[1:0] bus on the ZYNQ block. To do this we need to concatenate the two 1-bit signals into a 2-bit wide bus signal.

Right-click on the block design and select Add IP. Type "Concat" and then select the Concat option from the list. Rename it to "InterruptsConcat". Connect the mm2s_introut & s2mm_introut to the in0[0:0] & in1[0:0] pins respectively. Connect the dout[1:0] pin to the pl_ps_irq[1:0] pin on the ZYNQ block.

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

At this point we have added all of the IP blocks we need that come with Vivado. To complete the block design we need to add in our FIFO and AXI Stream Handler.

### Ring Buffer FIFO

The core of our basic FIFO design is going to be a simple ring buffer FIFO queue. So let's add that first. Go to the sources tab (to the right of the block design), right click and select Add Sources.

On the first page of the Add Sources wizard ensure that the radio button for "Add or create design sources" is selected and click Next. On the next page click Create File and name it "ring_buffer_fifo". Once the file is in the list of files click Finish to save it without adding anything more to the file.

The complete VHDL of the ring buffer FIFO we will use can be found on GitHub at
https://github.com/ntavendale/KriaProjects/blob/main/KriaAxiDma/firmware/vhdl/ring_buffer_fifo.vhd. Copy and paste the contents of this into the file you have just created. We are going to show the entity section here:

```
entity ring_buffer_fifo is
  generic (
    FIFO_WIDTH : Integer := 32;
    FIFO_DEPTH : Integer := 128
  );
  port (
    i_clk   : in std_logic;
    i_reset : in std_logic;

    -- Write port
    i_write_enabled : in std_logic;
    i_write_data    : in std_logic_vector(FIFO_WIDTH - 1 downto 0);

    -- Read port:
    -- if using this fifo pull i_read_enabled high to indicate that
    -- a data point is being read, and removed, from the head
    i_read_enabled : in std_logic;
    -- there is valid data in the head position that can be read
    -- and o_read_data will contain it
    o_read_valid   : out std_logic := '0';
    o_read_data    : out std_logic_vector(FIFO_WIDTH - 1 downto 0);

    -- Flags
    o_empty      : out std_logic;
    o_empty_next : out std_logic; -- fifo not empty yet, but will be on next read
    o_full       : out std_logic;
    o_full_next  : out std_logic;-- fifo not full yet, but will be on next write

    -- The number of data elements in the FIFO
    o_element_count : out Integer range FIFO_DEPTH - 1 downto 0
  );
end ring_buffer_fifo;
```

This is a basic FIFO that will reject writes when full, even if write_enabled is pulled high. It defaults to 128 data points, each 32 bits wide. These can be overridden by whatever instantiates it.

### Handling The AXI Stream Data

This is where it starts to get really fun. The AXI-4 and AXI-4 LITE protocols are fairly complex and it's best to use IP to handle them if we can. We could create everything we've done so far in VHDL but designing, building, and testing it all would take far too long, even with AI tools - and there's no guarantee a Large Language Model could deliver better quality results than the IP blocks that come with Vivado.

However, the AXI Stream protocol is fairly simple. AXI-4 and AXI-4 LITE are bidirectional but the AXI Stream protocol is unidirectional from a single master to a single slave. In order to stream data to and from our FIFO we will need to implement both master and slave interfaces.

Go to the sources tab (to the right of the block design), right click and select Add Sources. On the first page of the Add Sources wizard ensure that the radio button for "Add or create design sources" is selected and click Next. On the next page click Create File and name it "axi_stream_io". Once the file is in the list of files click Finish to save it without adding anything more to the file.

The complete VHDL of the stream I/O block can be found here:
https://github.com/ntavendale/KriaProjects/blob/main/KriaAxiDma/firmware/vhdl/axi_stream_io.vhd.

You can copy and paste this source code into the file you have just created.

**NOTE:** Vivado uses naming conventions for AXI Streams, so when using the files provided don't change the names of the stream inputs and outputs.

#### AXI Stream Input (Slave) Interface

The first thing we need to do is get data in. To do this we need to implement an AXI Stream input that receives data. This interface consists of one output signal and four inputs.

```
    s_axis_tready : out std_logic := '0';
    s_axis_tvalid : in std_logic;
    s_axis_tlast  : in std_logic;
    s_axis_tdata  : in std_logic_vector(FIFO_WIDTH - 1 downto 0);
    s_axis_tkeep  : in std_logic_vector((FIFO_WIDTH / 8) - 1 downto 0);
```

When we are ready to receive data we will assert s_axis_tready high. This lets the AXI Stream port that is sending the data know we are ready to receive it. Each clock cycle in AXI is called a beat and each beat will contain valid data as long as the sender has s_axis_tvalid set high.

s_axis_tdata is the AXI data stream. It is parallel data so we won't need to implement a state machine to read it. s_axis_tkeep indicates which bytes in the data are valid for the current beat.

s_axis_tlast is the signal that lets us know the current beat is the last one containing valid data. When s_axis_tlast goes high we read in the current data and then no more until it is low again with s_axis_tvalid set high.

#### AXI Stream Output (Master) Interface

Once the data is in and has been pushed through our FIFO we then need to send it out. To do this we need to implement an AXI Stream output that can send data. This interface consists of one input signal and four outputs.

```
    m_axis_tready : in std_logic;
    m_axis_tvalid : out std_logic;
    m_axis_tlast  : out std_logic := '0';
    m_axis_tdata  : out std_logic_vector(FIFO_WIDTH - 1 downto 0);
    m_axis_tkeep  : out std_logic_vector((FIFO_WIDTH / 8) - 1 downto 0) := (others => '1');
```

When we are ready to send data we will assert m_axis_tvalid high. This lets the AXI Stream input on the other end know that the m_axis_tdata vector has valid data. However, we have to wait for the receiver to set the m_axis_tready input high before we can start updating m_axis_tdata with each beat.

Finally, when the FIFO is empty, we will set m_axis_tlast high with the last data entry.

### PMOD Output

There is one more output and that is to the external PMOD interface.

```
   led: out std_logic_vector(7 downto 0)
```

With every s_axis_tlast signal we get we will update this vector to turn on the LEDs on the PMOD LED peripheral in sequence.

Once the two VHDL files are created in Vivado, the sources panel should look something like this:

<p>
  <img src="media/Sources.png"><br>
  <em>Sources Panel</em>
</p>

### Add The Custom Sources To The Block Design

Right-click on the axi_stream_io file in the Sources panel. From the pop-up menu, select Add Module to Block Design. You should now see a new IP block on the block design like so:

<p>
  <img src="media/AxiStreamIO.png"><br>
  <em>Our custom AXI Stream I/O Block</em>
</p>

First let's wire up the aresetn and aclk pins. The aresetn is the reset signal and it will come from the Processor System Reset block, Reset_Sync. Connect the peripheral_aresetn[0:0] pin on the Reset_Sync block to the aresetn pin of the axi_stream_io block.

Next we need to wire up the clock signal, aclk. This signal will come from the PL/PS system in the ZYNQ block. There are two clock pins on this block, pl_clk0 & pl_clk1, but only pl_clk0 is used. Connect the pl_clk0 pin in the ZYNQ block to the aclk pin on the axi_stream_io block.

Now we need to connect the data input, s_axis. This is our AXI Stream input port, and its associated output port, M_AXIS_MM2S, is found on the AXI Direct Memory Access block, axi_dma. Connect the M_AXIS_MM2S port on the axi_dma block to the s_axis port on the axi_stream_io block.

Next we connect the data output, m_axis. This is our AXI Stream output port, and its associated input port, S_AXIS_S2MM, is found on the AXI Direct Memory Access block, axi_dma. Connect the S_AXIS_S2MM port on the axi_dma block to the m_axis port on the axi_stream_io block.

Lastly, we need to connect up the led vector. This is an external interface to the PMOD LED peripheral, so highlight the led[7:0] pin, right-click and select "Make External" from the pop-up menu. Highlight the external pin and rename it "led".

Once the axi_stream_io block is connected up, click on the Regenerate Layout button again. You should see something similar to this:

<p>
  <img src="media/BlockDesignFinal.png"><br>
  <em>The Final Block Design</em>
</p>

Once the block design is complete, we need to validate it. In the button bar at the top of the Block Design, click the button with the checkmark on it to validate our design.

<p>
  <img src="media/ValidateBlockDesign.png"><br>
  <em>The Final Block Design</em>
</p>

### Generating A Bitstream & Exporting The Hardware

Once the block design is complete and validated, we need to create a bitstream for the FPGA fabric on the MPSoC. In order to do this, we need to wrap our entire Block Design in an HDL layer so that the synthesis tools can parse and compile it.

Under Sources, highlight the axi_dma (axi_dma.bd) node that represents the block design. Right-click on it and select "Create HDL Wrapper". When the dialog appears, make sure the option selected is "Let Vivado manage wrapper and auto-update", then click OK.

When the wrapper is created, the axi_dma node will be called axi_dma_wrapper with a blue dot next to it, just like a regular VHDL file.

In order to properly synthesize the design and create a bitstream, the Block Design wrapper needs to be at the top of the design hierarchy. So right-click on the axi_dma_wrapper node and select "Set as top" from the pop-up menu. Once the sources finish updating, the axi_dma_wrapper node should be in bold font.

Now we are ready to create our bitstream. To do this click the Generate Bitstream button as shown below.

<p>
  <img src="media/GenerateBitstream.png"><br>
  <em>Generate Bitstream</em>
</p>

Since we have never synthesized or implemented this design before, it will show a dialog asking if we wish to do this first. Click Yes.

Depending on the PC you are running on, synthesizing & implementing a design along with generating a bitstream can take anywhere from 5 to 20 minutes. When the Write Bitstream operation is complete, choose the View Reports option.

**NOTE:** It took me several attempts to write the bitstream. After two errors, I realized my PC was unplugged from the network. Once I plugged it back in and got internet access, it worked. I don't know if this is a coincidence or the vagaries of Vivado, but it's something to keep in mind.

Now that we have a bitstream, it is time to export the hardware. Go to the File menu and select File->Export->Export Hardware. This will bring up the Export Hardware Platform wizard. Click Next.

On the Output page, ensure that the "Include Bitstream" option is checked. Click Next.

On the Files screen, set the XSA file name to "axi_dma". I like to export hardware to a subdirectory called output, so add "/output" to the end of the output folder name. In my case, that made it:

```
c:/Development/KriaProjects/KriaAxiDma/firmware/axi_dma_demo/output
```

Click Next to get to the summary screen and then click Finish to export the hardware. There should now be a file called axi_dma.xsa in the c:\Development\KriaProjects\KriaAxiDma\firmware\axi_dma_demo\output folder on your PC.
