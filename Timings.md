# Timings

## B200

### test_timed_commands

Values are consistent between runs:
* Latency between peek64 on VITA time and reading back the value: 0.375000 us
* Difference between actual and expected time delta of reading back two VITA times at set times: 0.000000 us (i.e. it works)
* Difference between request streaming start time and first time stamp of first packet: 16.656250 us

### Tuning

_Tune time (MCR)_

average: 231.977152 ms (32MHz - default)
average: 329.581948 ms (25MHz)
average: 221.873205 ms (50MHz)

## Set TX/RX Freq

TX signal loss during quad cal: (guess) ~5ms

## N-Series

test_timed_commands

There is a small epsilon when reading back DSP time using a timed command because only 32-bit peeks are available.
time64_core_200 does peeks on the HI/LO at most three times in a loop to fetch a 'synchronised' HI/LO pair.
Therefore test_timed_commands will report a small error above/below the expected delta.

## WBX

Upper limit of tune (PLL lock): ~400us

More info on [[hardware:WBX Notes]]
