This page is meant to get you started with RFNoC. Note that it is still in its early alpha stages at this point, anything can be broken and anything can change. Working on RFNoC is only recommended to advanced users of UHD and USRPs.

Here, the assumption is that you are using the git repository directly. You should not be running RFNoC using a source tarball, and there will be no installers available until the project has reached some kind of maturity.

## Installing UHD/RFNoC Branch

To install the RFNoC version of UHD, you need to use the main uhd repository.  If you don't already have a local copy, you can create a new one with:

`git clone https://github.com/EttusResearch/uhd.git`

In that local repository, you simply need to switch to the rfnoc-devel branch on the UHD repository by running `git checkout rfnoc-devel` or `git checkout -b rfnoc-devel -t origin/rfnoc-devel`.
* <https://github.com/EttusResearch/uhd/tree/rfnoc-devel>

Run cmake, make and make install as you would with a regular UHD build. It is not necessary to uninstall a previous installation beforehand. You might need to disable USRP1 support, though.

## Getting the default FPGA image

Of course, the whole point of RFNoC is to create your own FPGA images. However, we recommend you start with our default image, which is pre-built with a set of blocks (FFT, an FIR, etc.). To get this, simply run

    $ uhd_images_downloader

as you would with your standard source build. We will be updating the default image occasionally, and you can run `uhd_images_downloader` again after running `git pull` and re-installing. The `usrp_x310_fpga_HGS.bit` file is modified with respect to master branch's version.

Next, you need flash the image to your device. You can either run `usrp_x3xx_fpga_burner` with your usual settings (it will select the default RFNoC image if you downloaded them as discussed before), which will permanently install the image on the device (i.e., it will always be available after powering on and off).

Alternatively, you can simply JTAG the image to the FPGA using the `usrp_x3xx_fpga_jtag_programmer.sh` script which can be found in `tools/`. After power cycling, this will be lost and you will need to flash again. Running this tool requires an installation of Xilinx tools (specifically, impact). See the `--help` output for more information.

## Accessing the FPGA code

The simplest way is to update the fpga-src submodule in the UHD repository. After checking out the `rfnoc-devel` branch, run:

    $ git submodule init   # This only needs to be run the first time
    $ git submodule update

to have the latest RFNoC FPGA branch checked out inside your `fpga-src` subdirectory. If you switch between branches, the following post-checkout hook will be useful:
```{.sh}
#!/bin/bash
if [[ "$3" == "1" ]]; then
        git submodule update
fi
```

Place this code into `.git/hooks/post-checkout` inside your repository and activate it by making the file executable (`chmod +x`).

## Testing the installation

OK, you now have everything in place to start hacking! If you have followed all the steps above, you now have:
* UHD/RFNoC downloaded and installed
* FPGA code available
* A valid RFNoC image on your X300/X310

Before continuing, run this command to see if everything is in order:

    $ uhd_usrp_probe --init-only

If everything worked, you will see a lot of output (The RFNoC code is currently very verbose). The final lines of the output should look something like this:
```
-- ========== Full list of RFNoC blocks: ============
-- * 0/Radio_0
-- * 0/Radio_1
-- * 0/AddSub_0
-- * 0/FIR_0
-- * 0/FFT_0
-- * 0/Window_0
-- * 0/NullSrcSink_0
```
*Note*: The actual names and number of blocks can differ. However, it should start with the radios, and then a couple more lines of block IDs should follow.


## Getting started with UHD development

A good place to start looking how to use RFNoC from UHD is the examples directory. There are a few new examples:

* `rx_samples_to_file` can be configured to put an RFNoC block in between radio and host.
* `rfnoc_nullsource_ce_rx` Is an example that chains a null source to another block and streams the data to the host.

These examples demonstrate a lot of the core features of RFNoC.


## Getting started with GNU Radio + RFNoC

A good way of getting started with RFNoC in a more tangible fashion is to use GNU Radio. You will need the [gr-ettus](https://github.com/EttusResearch/gr-ettus) out-of-tree module (OOT) to be able to use RFNoC blocks in your local GNU Radio / GRC installation. This OOT contains a few blocks that allow you to configure your FPGA through GRC (*Note:* As these blocks mature, they will be upstreamed to gr-uhd).

In order to be able to build gr-ettus, you will need a very recent GNU Radio (at least version 3.7.6) and UHD installed from the rfnoc-devel branch.

> Please note: gr-ettus is a container used by Ettus Research to disseminate experimental, unstable or under-development features for gr-uhd.
> It is *not a replacement* for gr-uhd (in fact, the latter is a requirement for gr-ettus).

After installation, you can run the examples from `gr-ettus/examples/rfnoc`.

A couple of rules for building GNU Radio flow graphs:
* You always need a device3 object in your flow graph (it does not get connected).
* You should have at least two RFNoC blocks connected together, going `GNU Radio Block-> RFNoC Block -> GNU Radio Block` is not recommended (it will work, but with suboptimal performance).

### Installing gr-ettus, GNU Radio and UHD through PyBOMBS

Currently, PyBOMBS does not allow to choose branches, so installing the entire list of requirements with a single PyBOMBS command is not possible.

One way to do it is to install UHD manually from rfnoc-devel branch, then set `forcepkgs = uhd` in PyBOMBS. This will make PyBOMBS assume that UHD is already installed and leave it out of the requirements. Then you can run `pybombs install gr-ettus` and it will install both GNU Radio and gr-ettus.


## Building your own custom block

### Host code: C++ block control

At this point, every block needs a block controller class, written in C++. You will need to create the following functions:
* Public header: This goes into include/uhd/usrp/rfnoc. Follow the examples there, e.g. `fft_block_ctrl.hpp`
* Implementation: This goes into lib/usrp/rfnoc/, e.g. `fft_block_ctrl_impl.cpp`
* XML descriptor: This goes into include/uhd/usrp/rfnoc/, e.g. `fft.xml`

Use the Doxygen manual and the examples to navigate the API.

Add the files to the build system and install. You're ready to go -- once the FPGA image is ready!


### FPGA code: Writing and wiring up a RFNoC computation engine
#### Example Blocks
RFNoC related blocks generally reside in `fpga/usrp3/lib/rfnoc/`

Block | Filename | Description
-----------------|----------|------------
FIFO  | noc_block_axi_fifo_loopback.v | Simple FIFO loopback / passthrough block.
FFT   | noc_block_fft.v | Xilinx coregen based Fast Fourier Transform up to length 4096.
FIR   | noc_block_fir_filter.v | Xilinx coregen based Finite Impulse Response Filter, 41 taps, reconfigurable tap coefficients.
Window | noc_block_window.v | Windowing block for use with FFT block.
Vector IIR | noc_block_vector_iir.v | Single pole IIR with configurable coefficients that filters data along vectors (i.e. parallel streams of samples). Useful with FFT output.
Keep One in N | noc_block_keep_one_in_n.v | Keeps one packet every N packets.
AddSub | noc_block_addsub.v | Example of using multiple block ports in a single RFNoC block to add and subtract streams.
Null Source Sink | noc_block_null_source_sink.v | Generates dummy packets and can consume packets at a configurable rate. Useful for testing.
Packet Resizer | noc_block_packet_resizer.v | Resizes input packets to a configurable size (larger or smaller than source packets).
Split Stream | noc_block_split_stream.v | Replicates an input stream to a configurable number of output streams.

#### Writing Computation Engines
##### NoC Shell
RFNoC blocks or Computation Engines (CEs) in the FPGA use a NoC Shell instance to interface with the rest of RFNoC. NoC Shell implements RFNoC's core functionality: packet muxing and demuxing, flow control, and the settings register bus (i.e. write/read control/status registers). The NoC Shell has an interface to the RFNoC AXI stream crossbar and a user interface.

The user interface consists of four AXI stream interfaces and a settings register bus:
* str_sink: Input sample data packets
    * Data coming from host or another CE
* str_src: Output sample data packets
    * Data going to another CE or host
* cmdout: Command packets
    * Typically used to write settings registers in another CE 
* ackin: Acknowledge packets
    * Responses from command packet, contains value from selected readback register
    * For register readback, send command packet to set readback address and acknowledge packet will have readback register value
* set_data/addr: Settings register bus that provides write/read access to control/status registers

_Note: NoC Shell AXI stream interfaces expect CHDR packets with a proper header! See the manual for information on CHDR and SID._

AXI Stream is an ARM AMBA standard interface. Xilinx has an [AXI Reference Guide](http://www.xilinx.com/support/documentation/ip_documentation/ug761_axi_reference_guide.pdf) with more details on this standard.

##### AXI Wrapper
Many designs will want to use an AXI Stream interface with only sample data. However, the NoC Shell expects CHDR packets. To ease interfacing user code, the AXI Wrapper block provides the necessary logic to strip and insert the CHDR header, effectively converting packetized sample data into streaming sample data and vice versa. The example RFNoC blocks `noc_block_fft.v` and `noc_block_fir.v` show how AXI Wrapper is used to implement existing Xilinx AXI Stream based IP within a computation engine.

_Note: AXI Wrapper also supports AXI Stream buses for configuration. These buses are driven via the setting register bus and do not have back pressure. They also consume two user register addresses per bus._

##### Wiring up a computation engine
Hooking up computation engines to the RFNoC AXI Stream crossbar occurs in the files `rfnoc_auto_ce_inst_x300.v` and `rfnoc_auto_ce_inst_x310.v`. In the future these files will be automatically generated, but for now CEs need to be manually instantiated. Remember to adjust the parameter `NUM_CE` to match the number of instantiated CEs.

##### Building an image with RFNoC
The build process is based on the typical makefile approach for building FPGA images for other products except we use a different make target. Make sure to include the files associated with your CEs in the appropriate Makefile.srcs (likely `usrp3/lib/rfnoc/Makefile.src`).

Install Xilinx's Vivado 2014.4 FPGA design suite

Navigate to USRP FPGA toplevel directory (i.e. `usrp3/top/x300` or `usrp3/top/e300`)

Run `source setupenv.sh` then makefile

X310: `make X310_RFNOC_HGS`,
X300: `make X300_RFNOC_HGS`,
E310: `make E310_RFNOC`

Outputs will be placed in `build` directory