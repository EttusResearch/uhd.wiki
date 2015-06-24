# Intel NIC Notes

This does not cover tweaking NIC performance for improving turn-around time - refer instead to: http://code.ettus.com/redmine/ettus/projects/public/wiki/Latency

Link will not come up when connecting Intel GbE 82579LM and e1000e (in Thinkpad T430s) to any SFP connector.
This has also been observed when connecting to an N210 from someone else's Thinkpad (exact NIC unknown, but using e1000e driver).

Link DOES come up when first booting laptop (i.e. H/W default configuration), and under windows.

This is a power management issue when not running on AC power.

Workaround:

    echo on | sudo tee /sys/bus/pci/drivers/e1000e/00*/power/control

_This section is old - please ignore_

Work-around is to download latest driver source (at writing: 2.1.4-NAPI) and increasing delay between checks of link state (default is 10 times 10 us; increase to 10000us or an order of magnitude more). One hint may be that WHQL testing requires Windows drivers to initialise in < 100us, and the e1000e may have simply copied that requirement for fast link negotiation. By default, 10 & 100 half/full duplex links are also advertised, and since SFP is fixed to GigE, the PHY might require a longer period to work out what's going on.

Further testing is required, as this work-around appears to impair the NICs ability to negotiate a link with connections that previously worked (requiring a re-load of the original unmodified driver).

Useful tools are:
* ethtool

However: using ethtool to force link negotiation produces "Hardware error" in the kernel log (http://www.cyberciti.biz/tips/linux-network-card-restart-autonegotiation.html)
ethtool will report the interface does not exist when the link is not up, and certain parameters cannot be changed when the interface is brought up with 'ifconfig <ethX> up' (unfortunately this makes it awkward to check the status of the hardware or make modifications to its configuration).
E.g. http://www.cyberciti.biz/faq/linux-change-the-speed-and-duplex-settings-of-an-ethernet-card/



## Connecting to a device

Cable must be connected before re-loading module, will only work until cable is disconnected, and will no longer work after that (until module re-load).

    sudo modprobe -r -e e1000e
    sudo modprobe e1000e debug=3 autoneg_advertised=32 link_retry_pause=500000 fc_autoneg=0

The following module arguments were added:

    autoneg_advertised
    link_retry_pause
    fc_autoneg
    autoneg_wait
    link_retries

Original pause was 1000000, but halving this still works (link check loop exits on iteration #7, as opposed to #4).

This also seemed to work, but the driver would sometimes not report the link as up to the OS, so networking wouldn't work:

    sudo modprobe e1000e debug=3 autoneg_wait=1

The patch has been created against version 2.1.4 of the e1000e driver found here: http://sourceforge.net/projects/e1000/files/e1000e%20stable/2.1.4/e1000e-2.1.4.tar.gz/download.

## Power management

Interesting thread on determine power state (in the context of ethtool reporting 'No such interface' while there is not active link): http://comments.gmane.org/gmane.linux.network/200689
Another reported issue, PM defines for compilation, and reference to interrupt throttling: http://communities.intel.com/thread/31223 
