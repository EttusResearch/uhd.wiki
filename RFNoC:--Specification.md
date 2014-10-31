# RFNoC Development Spec

# 1. Feature Definition

These improvements/extensions to the UHD API and the FPGA fabric will allow users to work with RFNoC blocks on the FPGA of a Generation 3 device (at the moment: X300, E300).
Given an FPGA image with RFNoC components and these changes, the user can connect components on the FPGA to suit their needs.

## 1.1 Definitions

* *Block*: In this context, a block is short for an RFNoC-Block, which is anything signal processing related connected to the crossbar. Blocks include custom signal processing components, such as FFTs, filters etc., but also the radios.
* *(Crossbar) Port*: On the crossbar, this describes a locally connected block. Every crossbar on the FPGA has up to 16 ports (0 through 15), a certain number of which are available to connect computation engines (blocks). Sometimes abbreviated to just 'Port'.
* *Block port*: Because we are only using 4 bits to address blocks locally, every block has 4 bits left to address block ports. This means every block can have up to 16 different in- and outputs, which are named "block ports".
* *Transmission/Reception*: The host is always taken as reference. This means "transmission" (or tx) always describes data going from host to device, and "reception" or rx describes data coming from device to host, even if there is no actual radio transmission.
* *NoC-Shell*: A Verilog/FPGA structure to wrap user-generated FPGA code. See Section 3.2.1. This makes sure a block behaves according to the RFNoC standard.


## 1.2 Problems and use cases

### 1.2.1 What is wrong with the current setup?

In its current state, the X300 implementation class is very much hard-coded around a specific setup,
which means there's two radios, and little else. Using RFNoC requires a whole arsenal of new commands,
such as:

* Access to block registers
* Access to the crossbar
* Querying SIDs of connections, and addresses of components (e.g. which SID is the controller for block 1 using, what's the address of block 2)

Another shortcoming is the existence of many hardcoded constants in the current code base.

Also, since some major changes are necessary to facilitate building RFNoC-based applications, it would be a good time to
change or clean up some other items.


#### 1.2.1.1 Backward compatibility

Maintaining backward compatibility will not always be possible, but the general guideline
is to never break backward compatibility where possible.

### 1.2.2 What is required of such a new API?

For the usage of UHD, the user must be able to do all these:

* Create streamers to any (sensible) endpoint (radios, filters...)
* Reconnect and reconfigure blocks on the fly, during runtime
* Configure individual blocks. There are generic ways to do this (e.g. poking registers)
  and specialized ways for some blocks.
* Common settings must be accessible through simpler API calls than explicit register settings.
* The user has no obligations to know about SIDs. Customer-facing API calls
  should, in general, mask away SIDs (unless the user requests to know).

There shall be ways for the user to write and add their own blocks.
For this extension "API", the following constraints are set in place:

* Users can write new blocks by adding FPGA code.
* These blocks must use AXI interfaces for data, and connect with the settings bus
* We provide a NoC-Shell which takes care of flow control and some of the most
  common registers
* There are two ways to describe the new block to the UHD API: Either by a textual
  description in a simple database, or by writing dedicated block control classes.
  The latter enables the user to add their own control functions (e.g. if the user
  implementes a filter with variable taps, allow them to have a function to set
  taps instead of forcing them to use pokes).

Also, we will include some debugging features:
* Print a list of all known SIDs, along with an identifier of who's using them

### 1.2.3 Use Case: Receiving through a filter block

An example of this would be the case where the signal coming from the radio is filtered first, on the device,
then sent to the host:

```
+-------+     +------+           +------+
|       | AXI |      |  Ethernet |      |
| Radio +-----> FIR  +-----------> Host |
|       |     |      |           |      |
+-------+     +------+           +------+
```

This requires the following steps:
* Configure radio to send to a specific address (not host)
* Run all necessary radio configuration steps (initialize clock, set frequency, ...)
* Set up flow control on radio and FIR filter block
* Open a rx stream from host to FIR
* Optional: Configure the FIR filter taps


### 1.2.4 Use Case: Averaged Periodograms (Spectrum Analysis)

```
+-------+     +-----+      +-------------+   +---------------+               +----------------+
|       |     |     |      |             |   |               |   Ethernet    |                |
| Radio +-----> FFT +------+  Mag-Square +---> Bin Average   +--------------->    Host        |
|       |     |     |      |             |   |               |               |                |
+-------+     +-----+      +-------------+   +---------------+               +----------------+
```

There are several interesting problems in this application:

* The FFT operates on *vectors*, which means we need a way to handle those
* The Magnitude-Square block changes the type, as the input is complex and the output is real. This means that output packets will only be half as
  large as input packets. For optimal operation, the final packet size is close to the MTU of the Ethernet connection.
* The average block needs a user-defined register to set the averaging time (alpha)


### 1.2.5 Use Case: 802.11a Receiver

Here, the entire demodulation is done on the FPGA and the output is data packets.
The actual processing may be split up into several blocks. At some point, the data flow will change
from an infinite-stream type to a bursty type, which is where we start using end-of-burst bits.


## 1.3 Additional Requirements

### 1.3.1 Block Addressing (SID to block mapping)

For packets going to the crossbar, the destination addresses is interpreted as:

```
+---------------------+---------------------+---------------------+---------------------+
| Crossbar Address (8 Bits)                 | Port (4 Bits)       | Block Port (4 Bits) |
+---------------------+---------------------+---------------------+---------------------+
```

When using 8-Bit format to represent sids, a packet going to address 2.0, 2.1, 2.2, ...,
2.15 all go to the first port on the crossbar (because the 4 Bit port address is zero,
only the block port is different).

### 1.3.1 FPGA Changes / Crossbar

* Nice API to set which remote address maps to which output port (eth, pcie...)
* Static mapping local address -> port, so that every packet that gets to the crossbar is always passed to the
  correct port. Example: If the crossbar gets a packet with SID 0.3.2.128, and the remote address matches what
  the crossbar is programmed to (in this case, if it's address 2), then the packet gets routed to port 128/16==8.

### 1.3.2 FPGA Changes / NoC-Shell

By definition, any block must have the same behaviour (this includes the radios). This will be called
"NoC-Shell" behaviour as it is set by the FPGA module "nocshell".

* Defined registers to query buffer size, block type
* Readback registers to query:
** Block identifier (this needs a special bit whether or not it's using the NoC-Shell)
** Input buffer size(s) (for flow control, plural if there's more than one input)

### 1.3.3 FPGA Changes / General

* Consistent honoring of header bits (no categorization based on SID!)
** 00 Data, 01 Flow Control, 10 Command, 11 Command Response or Error (depends on EOB bit)

## 1.4 Limitations

* This design will allow to set up any topology of devices, but actual automatic
  setup of more than one device is not discussed here (automatic topology discovery etc.).

## 1.5 Code Examples

This section includes some mock-up code to show how this can be used.
These snippets aren't meant to compile as such, and may leave out irrelevant lines, such as
includes for external libraries etc.


### 1.5.1 Periodogram code


```c++
// We still need multi_usrp
#include <uhd/usrp/multi_usrp.hpp>
#include <uhd/usrp/rfnoc/fft_block_ctrl.hpp>


// The assumption is that we have loaded an FPGA image with the following components:
// - Radios
// - FFT block (on port 6)
// - Mag-square block (on port 7)
// - Vector-average block (on port 8)
int UHD_SAFE_MAIN(int argc, char *argv[]){
    // SETTING UP DEVICE
    // Setting up the device still works, but we split options into their own string:
    std::string address = "addr=192.168.10.2";
    std::string options = "master_clock_rate=32e6";
    uhd::usrp::multi_usrp::sptr usrp = uhd::usrp::multi_usrp::make(address, options);

    // Set channel definitions.
    // We only need one channel, which connects to the vector-average block:
    usrp->set_channel("VectorAvg_0");

    // However, we can also define channels for all the computation engines
    // we require. This will make 'make()' check if all of these exists,
    // and if not (e.g. because you loaded the wrong FPGA image), you will
    // get a similar error message as if you had no USRP connected.
    usrp->set_channel("MagSquare_0");
    // Channels are 'pushed back' by default, so now, the vector average is
    // channel 0 and the mag square channel 1.
    // If we had multiple USRPs, we might need to specify the device index:
    usrp->set_channel("0/FFT_0");
    // Some channels would like to have some options:
    usrp->set_channel("Radio_0", "antenna=RX2,gain=30");

    // Also, this would throw an error if a set of blocks doesn't exist
    // (e.g., we could have an FPGA image without a MagSquare. Then, this
    // will throw an error).

    // CONFIGURING BLOCKS
    // Before we can do anything, we need to set up the computation engines.
    // Say the FFT needs to be configured for forward or reverse. Also,
    // assume that the FFT has it's own controller object. This means it can
    // populate the property tree, so this is a valid way to set things:
    usrp->get_device()->get_tree()->access<bool>("/mboards/0/xbar/FFT_0/direction/value").set(true);

    // Actually, hidden away behind this, we have a device3 object.
    // To expose its new functions, use this:
    uhd::device3 _dev = usrp->get_device3();
    // device3 is-a device, so we can still do _dev->get_tree(), for example.

    // device3 allows direct access the block controller objects. Instead of
    // using the property tree, this would also work:
    fft_block_ctrl::sptr fft_ctrl = usrp->get_device3()->get_block_ctrl<fft_block_ctrl>("FFT_0");
    // fft_block_ctrl is derived from block_ctrl, but amends it
    // by certain functions that only make sense for FFTs.

    // From here on, fft_ctrl can be used to control the block;
    fft_ctrl->set_fft_direction(true);
    // There are at least two reasons to allow this direct access.
    // First, we are allowing users to create their own interfaces,
    // and we don't want to block them from accessing their own
    // block controller classes.
    // Second, a block controller might want to do things that don't
    // map to properties, and we can call functions on them to do whatever:
    fft_ctrl->do_something_thats_not_really_a_property(/* variable number of arguments */);

    // Now lets assume the vector average block does *not* have its own block
    // ctrl class. The vanilla block_ctrl is already quite powerful, so that's
    // fine:
    block_ctrl_base::sptr vecavg_ctrl = usrp->get_device3()->get_block_ctrl("VecAvg_0");
    // Let's say we need to set an averaging constant. If the vector average
    // block had its own block controller class, we could call set_avg_constant(),
    // but we don't have that. We do know that the average constant is set by
    // setting register 200. So:
    vecavg_ctrl->sr_write(200, 0xD00D); // Set the averaging constant to 0xD00D
    // However, we need a list of valid blocks around somewhere, or UHD
    // wouldn't know how to name blocks (that's where the name VectorAvg came
    // from). We can also include names of registers in there, and do this:
    // tbi

    // The mag-square doesn't need any settings for this example.

    // CONFIGURING THE NETWORK
    // Here, we have a simple, static flow graph. All NoC blocks must
    // follow certain standards regarding their settings registers; which
    // allows us to use helper functions to connect stuff:
    usrp->connect(
                "0/Radio_0", 0, // Block port zero
                "0/FFT_0", 0
    );
    usrp->connect("0/FFT_0", 0, "0/MagSquare_0", 0);
    usrp->connect("0/MagSquare_0", 0, "0/VectorAvg_0", 0);
    // connect_blocks() does a whole bunch of things. First, it figures out SIDs of the
    // blocks. It then uses the block_ctrl object to create the connection. On the source
    // block (left side), it sets the destination SID, and it configures flow control for both
    // sides. Also, blocks know who their upstream block is.
    // The similarity to GNU Radio's connect() call will allow easy integration with GRC etc.

    // CREATE STREAMERS
    // This looks a lot like before:
    // OTW format is limited by who we're talking to. VectorAvg_0 might only support sc16.
    stream_args_t stream_args("fc32", "sc16");
    // We have four possible channels if we use channel_defs, but let's only connect to channel 0.
    // (in fact, connecting to the other blocks would require disconnecting them, as they already
    // have destinations set)
    stream_args.channels = std::vector<size_t>(1, 0);
    rx_stream::sptr rx = usrp->get_rx_stream(stream_args);
    // tbw: Access the the actual stream args
    // stream_args.vector_len is a new member, for vector-based data. It's value was
    // set in get_rx_stream, by the block controller.

    // Note that we point to float *, because that's the item type (not float)
    std::vector<float**> buff_ptrs;
    // ...allocate pointers...

    // Stream commands still exist:
    uhd::stream_cmd_t stream_cmd(uhd::stream_cmd_t::STREAM_MODE_NUM_SAMPS_AND_DONE);
    stream_cmd.num_samps = total_num_samps;
    stream_cmd.stream_now = false;
    stream_cmd.time_spec = uhd::time_spec_t(seconds_in_future);
    rx_stream->issue_stream_cmd(stream_cmd);
    // Wait, how does this work? Well, the stream command is passed to the block
    // controller object of the vector average. This block can't do anything with stream
    // commands, but it knows which block is upstream, because we used connect()
    // earlier. The stream command thus gets passed upstream, until it reaches the radio.

    // Recv works just as before:
    size_t num_rx_samps = rx_stream->recv(buff_ptrs, samps_per_buff, md, timeout);
    // In the background, the rx streamer makes sure that only full vectors get
    // written to the buffer.
}
// vim: sw=4 et:
```

### 1.5.2 Null source to host

Check out [`rfnoc_nullsource_ce_rx.cpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/rfnoc/host/examples/rfnoc_nullsource_ce_rx.cpp)
for a working example that uses the API. This program uses a 'null source' to create data, then sends
it through a block of the user's choice, then to the host.


## 1.6 References

-


# 2 High-Level Description #################################################################

## 2.1 Device Initialization Phase

After power-up, the device needs to configure itself. All motherboard-related configuration is basically
unchanged. However, the configuration of the radios is replaced by the following sequence:

1. Query the number of ports on the crossbar. Using that, query all ports on the crossbar to see who's connected.
2. Create a block controller object for every block, and allocate a SID for the controls. This block controller object is of type
   `block_ctrl_base` (see below), and can be specialized towards the functionality of every block (i.e., it has different functions
   for a radio block than for an FFT block).
3. Every block's controller object populates the property tree.

Setup of the radio is then done inside the block controller object for the radio. The same goes for other blocks
that need setting up (e.g., filter taps might need initializing, ...).

## 2.2 Accessing Blocks

### 2.2.1 Block Naming and Block IDs

In an FPGA image, blocks connected to the crossbar receive unique names, which are created by a name
given by the block itself (e.g. an FFT block would simply call itself 'FFT') and a number, separated
by an underscore. For continuity, radios don't get numbers, but letters.

In an FPGA image with both radios, two FFTs and a FIR filter block, the block names will be as such:

    Radio_0
    Radio_1
    FFT_0
    FFT_1
    FIR_1

These block names serve several purposes:
* Easy to remember strings instead of port numbers
* If a wrong image is loaded this helps to create meaningful error messages (e.g. "Block `FIR_0` does not exist in this FPGA image.")

In a scenario with multiple USRPs, the motherboard index can be prepended to
unambiguously identify blocks:

    0/Radio_0
    1/FFT_0

A string of this kind is called 'Block ID'. Whenever blocks need to be identified
(e.g., for channel setups, or to access block controller classes), the block ID
is used. In order to facilitate working with block IDs, a class `block_id_t` is
introduced:

[`block_id.hpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/rfnoc/host/include/uhd/usrp/rfnoc/block_id.hpp)

### 2.2.2 Block Control

For controlling purposes, it is necessary to allow users to access blocks for purposes
other than streaming. Two mechanisms will be made available:

1. Property Tree based control

To stay in tune with current UHD design, using the property tree is be the correct choice.
At initialization, every block controller object gets the opportunity to populate the property tree.

For the radios, this allows to maintain backward compabitility, as they can simply populate the property
tree in the same way they had so far. For other objects, they may populate the tree under the following
path:

    /mboards/MB_INDEX/xbar/BLOCK_NAME/

Where `MB_INDEX` is the board index (as before), and `BLOCK_NAME` is the block name (see previous section).
The following properties must be set:

Tree Path               | Value
------------------------|--------------------------------------
`/noc_id`               | The 64-Bit NoC ID
`/input_sig/N`          | The input signature on port N, is of type `uhd::rfnoc::stream_sig_t`
`/output_sig/N`         | The output signature on port N, is of type `uhd::rfnoc::stream_sig_t`
`/input_buffer_size/N`  | `size_t` value storing the input buffer size for port N in bytes

*Note:* Radios must also populate these elements, although they (and they alone) may also populate other paths in the property tree!

2. Direct access to the block controller objects

In some cases, it can be helpful for the developer to be able to access blocks directly.
This is able through the amended `device3` object:

    device3::get_block_ctrl(block_name);

Using a device3 object, the developer can thus directly access block members:

```
device3::sptr DEV;
// Set up DEV
// The assumption is that fft_block_ctrl is a derived class which
// has a set_forward() method
DEV->get_block_ctrl<fft_block_ctrl>("0/FFT_0")->set_forward(true);
```

## 2.3 Channel Definitions

*Channel definitions* replace subdevs, which then become obsolete. Since any block can potentially become
an endpoint for a streaming channel, subdevs are not adequate at describing RFNoC configurations.

Channel definitions map a channel index (an integer number) to a device endpoint, optionally specifying some arguments.
Unlike previous implementations, these arguments are not part of the endpoint address, but provided separately.

A typical channel definition could look like this:

Channel 0 -> Radio A, Set gain to 11, frequency to 1.982 GHz, use antenna RX2
Channel 1 -> Radio B, Set gain to 42, frequency to 2.1 GHz, use antenna TX/RX

Or like this:

Channel 0 -> FFT Block, Forward FFT, Set length to 64
Channel 1 -> OFDM Modulator, use FFT of length 128

Channels can be bidirectional, but only if the corresponding endpoint supports both modes.
For a radio, a single channel could be used to receive and transmit.
For a filter, the TX and RX directions can be used to loop back
the data from this block and perform filtering on the device instead of the host.

*Format:*

A channel is defined by a block address (e.g. `1/FFT_1`) and an argument string, which
is a comma-separated list of key/value pairs.

Setting channels is done through the property tree; this will extend (and thus make obsolete) the `rx_chan_dsp_mapping`
and `tx_chan_dsp_mapping` properties currently in place to map channels to subdevices.
Every motherboard has a new property path, `channels`, with one sub-property for every channel
with index N:

Property Path         | Data Type
----------------------|----------------------------
`/channels/N`         | `rfnoc::block_id_t`
`/channels/N/args`    | `device_addr_t`

To find out who is assigned to channel 1, simply query

    _tree->access< uhd::rfnoc::block_id_t >("/channels/1").get()

to return its block ID. Note this property tree path may not be available.

### 2.3.1 Channel Definition Files (Advanced Topic)

A channel definition file is in fact a long string (with newlines), typically stored in a file.
This file has a complete description of all channels and block arguments.

Channel definition files have a very simple syntax, no XML or fancy markup is required.

    device addr=192.168.10.2
        option1=value1
        option2=value2
    channel 0/FFT_0/
        option1=value1
        option2=value2

Format description:

- First, devices are listed.
- A device definition starts with a line `device ADDR`
- After the device definitions come the channel definitions
- A channel definition starts with `channel BLOCK_NAME`
- Every definition can have options, which are listed indented by four spaces as key=value pairs, each on its own line.

Channels can be used as placeholders to configure blocks that will have no streamer connected.
This allows configuring *everything* in the channel definition file.

## 2.4 Convenience functions

Given enough standardization, it is an easy thing to provide convenience functions to the user to
perform routine tasks.

### 2.4.1 `multi_usrp::connect()`

Connects two blocks. Performs the following steps:

* Set up destination SID on upstream block
* Query buffer size on downstream block and configure flow control on both blocks
* Register one block as downstream from the other. This way, the device has a representation of how blocks are connected.

There are more functions like these.

See [`multi_usrp.hpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/master/host/include/uhd/usrp/multi_usrp.hpp)
and [`multi_usrp.cpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/master/host/lib/usrp/multi_usrp.cpp) for details.

## 2.6 FPGA Behaviour

This section only lists FPGA features that differ from the current implementation.

### 2.6.1 Addressing

The crossbar is rewired to understand the updated addressing format. (See Section 1.3.1).
The ports are allocated as such:

Port | Endpoint
-----|-----------
0    | Eth0
1    | Eth1
2    | PCIe
3    | Radio A
4    | Radio B
5-15 | Computation Engines 0 through 11

Note: The crossbar only has as many ports as there are things connected. If only one block
is connected, then only ports 0 through 5 exist.

In this way, all blocks are connected to a contiguous range of ports. It is desired to be able
to read the number of ports from the crossbar, then iterate from port 3 up to the max number of
ports and automatically read what's connected.

### 2.6.2 Crossbar

When the crossbar receives a packet, it follows these rules:

1. Check crossbar address (first 8 Bits of destination address). Is it for me?
   If yes, continue with step 3.
2. If it's not for me, look up which port to send the packet to and send it out.
3. Send packet to the appropriate port based on the block address.

The crossbar may be accessed from the device to set up the routing table and query stats.


## 2.5 GNU Radio Integration

*This has been replaced by the current GNU Radio implementation and will be reiterated upon in the future*.


# 3 Detailed Description ###################################################################

## 3.1 Required C++ components

These are all C++ classes which need to be implemented.

### 3.1.1 `uhd::device3`

Spec has moved to the implentation: [`device3.hpp`](https://github.com/EttusResearch/uhd/blob/rfnoc-devel/host/include/uhd/device3.hpp)

### 3.1.2 Block controller classes

#### 3.1.2.1 `block_ctrl_base`

This is a class representing a block and comes with a functions to control it.
This block is not meant to be spawned directly.
It provides functions to write and read settings registers, as well as a lot of typical
functions required by blocks, such as configuring flow control, reading buffer sizes, etc.
It also populates the property tree as mentioned in Section 2.2.2.

The block declaration can be found here:
[`block_ctrl_base.hpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/rfnoc/host/include/uhd/usrp/rfnoc/block_ctrl_base.hpp)

In an actual application, the user will use a derivative of `block_ctrl_base`.
A default derivative, `block_ctrl`, is provided which will work for any RFNoC block.

#### 3.1.2.2 `block_ctrl` (derives from `block_ctrl_base`)

The only feature of this block is that it provides a public `make()` function.
It is used to provide a shared pointer to `block_ctrl_base`.

Header file:
[`block_ctrl.hpp`](https://github.com/EttusResearch/uhddev-rfnoc/blob/rfnoc/host/include/uhd/usrp/rfnoc/block_ctrl.hpp)

These classes can be compared to blocks in GNU Radio: In GNU Radio, you never
directly instantiate a `gr::block`, only derivatives of such a block. However,
the class `gr::block` already provides a lot of the functions required by any
GNU Radio block.

Thus, the class `gr::block` corresponds to `block_ctrl_base`, and `block_ctrl`
to an actual block implementation. The only difference is that in UHD, the block only
does control, all signal processing is handled in the FPGA, which allows `block_ctrl`
to be an empty class.

However, since we want to allow the user to add his or her own block control classes
(for more intricate RFNoC blocks), this API allows adding classes without having
to write to the UHD source tree.

#### 3.1.2.3 `radio_block_ctrl` (derives from `block_ctrl_base`)

The radios are examples where it is necessary to write subclasses of `block_ctrl_base`,
since they contain a lot of their own logic.

Ideally, we can have a single `radio_block_ctrl` class, assuming all products
behave the same way (i.e., if radio.v is the same for all products).


#### 3.1.2.4 Other predefined controller objects (`null_source_ctrl`, derived from `block_ctrl_base`)

As an example for developers, there will be some other block controllers for computation engines
that we will supply with the standard FPGA image.

#### 3.1.3 Registering own specialized block controller objects

When a developer writes their own computation engine, they can use a class of type `block_ctrl_base`
to control their block from within an application, or they can derive from `block_ctrl` to create
their own class that controls this block.

* Register blocks similarly to what we do with USRP devices
* Use `dynamic_cast` to turn the result of `get_block()` into your own block


#### 3.1.4 The block controller object instantiation process

1. Check if a specialized controller object was registered, if so, use that to make()
2. If not, check if it has a NoC-Shell bit set. If yes, use `block_ctrl::make()`
3. As a last resort, use `block_ctrl::make()`

#### 3.1.5 `multi_usrp`

See above.

## 3.2 FPGA: Changes and new components

### 3.2.1 NoC-Shell

The NoC-Shell is an FPGA component that is used to wrap user-defined RFNoC-blocks.
By using the NoC-Shell, it is guaranteed that a block exhibits certain behaviours,
as it provides flow control, connections to the settings bus, etc.

Using the NoC-Shell is not a requirement, but there are few reasons not to use it.

#### Settings bus

Each RFNoC block has a settings register bus with an 8-bit address space. The address space is split into two halves: 0-127 for NoC shell, 128-255 for user registers.

##### NoC Shell Registers

RFNoC blocks can have up to 16 block ports. The four flow control registers are replicated once for each block port.

Control Registers:

Register | Description | Value
---------|---------|---------------------------------------------------------------------------------------------------
0-15     | Upstream Flow Control: Cycles per ACK | Number of clock cycles between sending out ACKs
16-31    | Upstream Flow Control: Packets per ACK
32-47    | Downstream Flow Control: Buffer size | The number of packets that fit into the FIFO of the next block
48-63    | Downstream Flow Control: Enable      | If set to one, use flow control
...      | |
126      | Clear sequence counter | Setting this clears the sequence counter and should be done before streaming
127      | Reserved for readback | Register (see below)

Readback (status) registers:

Register | Description | Value
---------|-------------|---------------
0        | NOC-ID      | A 64-Bit unique block identifier
1        | Buffer Alloc 0 | A tuple of eight 8-Bit values, each encodes the input FIFO size as 2^x lines, or `8*2^x` bytes. For unused ports, this is zero.
2        | Buffer Alloc 1 | A tuple of eight 8-Bit values, each encodes the input FIFO size as 2^x lines, or `8*2^x` bytes. For unused ports, this is zero (block ports 8 through 15)
3        | Readback from user | Depends on user readback address setting

If the user block does not have any readback functionality, readback from user will
always return zero.

##### User Registers

Register | Description | Value
---------|---------|---------------------------------------------------------------------------------------------------
128      | Set next destination | (optional) A 16-Bit value with the address of the next destination for the data, used with AXI Wrapper
129-130  | AXI Stream config bus | (optional) Address space for AXI Wrapper's optional AXI Stream configuration bus. Replicated based on number of config buses.
...      | |
255      | User readback address |  (optional) Address for user readback registers. Use in conjunction with NoC Shell readback register set to 3

#### List of valid NoC-IDs

Find the list of NoC-IDs in the XML descriptors in `include/uhd/usrp/rfnoc/blocks`.

### 3.2.2 Crossbar

* We need an API call from UHD to set up the routing table inside the crossbar

## 3.3 Changes to the streamer architecture

* `xxxx_packet_handler` gets function to query SID
** This is a small and simple change, very non-invasive and can go into master right now
* To receive vectors that are larger than a single packet, major changes are necessary. The `super_recv_packet_handler` needs to:
** Know how many packets per vector there are
** Wait until the correct number of packets are available
** When a packet is dropped (e.g. overflows), all packets corresponding to one vector must be dropped


vim: ft=markdown: