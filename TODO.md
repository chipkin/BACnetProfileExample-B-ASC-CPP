# TODO

Open items and known limits at 1.5.1. Nothing here stops the example from
building, running or answering a client as [README.md](README.md) describes. Where
a line has a `ref:` tag, quote it when you contact Chipkin support.

## Known gaps

- **`common/` sends a frame the stack marks as a broadcast to the one address the stack
  gave, as a unicast.** The shared `common/`
  helper (the same copy is in every example of the series) does this, so a router or
  gateway's reply that cl. 6.4.2 requires to be a broadcast goes only to the
  requester. No effect on this controller has been observed. Fix: change `common/`,
  then copy it into every example.
- **The device hears its own broadcasts.** The operating system delivers a datagram
  sent to the subnet broadcast address back to the sending socket, so the start-up
  I-Am, every I-Am heartbeat and any Who-Is answer are received by the device
  itself. The stack logs this as `Error:` lines (see the README); it is harmless on
  a controller with no router port, like this one. (ref: stack #4604)
- **On Windows the Wire Tests cannot hear the heartbeat on the wire.** A second
  socket cannot share the example's UDP port there, so `dcc_test.py` counts the
  example's own `TX ... (broadcast) ... I-Am` console lines instead; on Linux and
  macOS it checks the wire as well.

## Not implemented, on purpose

- **No ReadPropertyMultiple, COV, alarming, scheduling, trending or
  ReinitializeDevice.** A B-ASC does not require them (ANSI/ASHRAE 135-2024 Annex
  L.4.3); [B-AAC](https://github.com/chipkin/BACnetProfileExample-B-AAC-CPP) adds
  most of them.
- **The DeviceCommunicationControl password is set at start-up**
  (`--dcc-password`), not over the network, and it crosses the wire in plaintext:
  it is a guard against accidents, not a security boundary.
- **The Device's `Object_Name` and instance are set at start-up** (`--deviceName`,
  `--deviceID`), not over the network, and are not kept across a restart. Start the
  example with the same options each time.
- **Commanded values are not kept across a restart.** Every output starts at its
  `Relinquish_Default` with an empty `Priority_Array`.
- **The valve, relay and drive are simulated.** Replace `ActuatorSimulationTick()`
  with your own output driver and feedback sampling to use real hardware
  (TUTORIAL.md explains how).
