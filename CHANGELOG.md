# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 66 tests selected, was 65. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 46 PASS, 20 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.6.0] - 2026-12-09

### Changed

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **README in the series order:** a new "What is the B-ASC profile?" section
  comes first; the DeviceCommunicationControl section moves under "The
  scenario". The README names the `STACK_OPTION_PROFILE_B_ASC` preset.
- **Links to the stack documentation on bacnetstack.com:** the profile and BIBB
  pages, DeviceCommunicationControl, building the examples and presets,
  troubleshooting and debug logging, the new-device checklist, serving property
  values, the property and service callbacks, the Network Port and the
  `BACnetStack_Tick()` lifecycle. The README's "What is BACnet?" now points to
  the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **`main.cpp` sections are numbered 1..7** by what they do (the actuator
  simulation is section 2). The property callback comment and the commandable
  loop comment are shorter; history notes and titles copied from B-SA are gone.
- **One password check:** `CASExampleHelper::PasswordMatches()` (common/ 3.7.0)
  compares the DeviceCommunicationControl password; the local
  `PasswordAccepted()` is gone.
- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- The discovery Wire Test describes the three Network Port reads it checks
  instead of citing tracker numbers.
- **Plain words instead of undefined terms** ("Simulation", "BACnet Surface",
  "Failure Mode", "Peer", "Profile Function"); the README defines the Wire Tests.
- **TUTORIAL.md** lists what the Network Port needs you to serve, and no longer
  names a stack file that is gone.
- **TODO.md** is new: known gaps and what is not implemented on purpose.
- `common/` 3.7.0 also keeps the device clock it hands the stack
  (`SetClockOffsetSeconds`, `GetDeviceTime`), for the examples that execute
  TimeSynchronization; this example does not, so nothing changes here.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- The DeviceCommunicationControl comments (code, README, TUTORIAL) said an unset
  `errorCode` sends `SERVICES` / `success(84)`. With stack 6.1.2 it sends
  `SECURITY` / `password-failure`, and any code other than
  optional-functionality-not-supported or service-request-denied goes out as
  `SECURITY` / `password-failure`.
- The password comment referred to an accumulator loop that was not there.
- A declined `Object_Name` reads back as `"Object <type>,<instance>"`, not
  `"undefined"` (code comment and TUTORIAL).
- `GetPropertyUnsignedInteger` no longer has a branch for the Network Port's
  `APDU_Length`: the stack answers it for a BACnet/IP port and never asks.
- TUTORIAL.md "Add a second analog input": a forgotten `Units` branch reads back
  as `no-units`, without an error, as the table above it says.
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.5.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **CAS BACnet Stack updated** to 6.x `1e7dffe2b` (still version 6.0.23).
- **An I-Am also reaches a client on another UDP port.** At this stack
  version, a broadcast the stack sends without a destination address, such as
  the I-Am that answers a Who-Is, or an I-Have, is addressed by the example. It
  still goes to the local subnet broadcast address, and is now also sent
  unicast to the last client heard from a UDP port other than the example's own,
  so a tool on the same computer on another port hears the answer. Only the
  messages the stack addresses itself (network layer messages, I-Am, I-Have)
  are copied. Vendored `common/` updated to 3.6.1; see `common/CHANGELOG.md`.
- **README**: the profile example table is the same in every example; the
  blocked examples are marked with their open stack issue.

### Fixed

- `tests/veribacnet/README.md` told the reader to start the example without
  `--dcc-password`, but the VeriBACnet project declares a DeviceCommunicationControl
  password; the steps now start it with the matching test password.

## [1.5.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (`69b6249f`).

### Added

- **`--deviceName <text>`** sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance, so two units can be installed together (BACnet
  requires both to be configurable, cl. 12.1.1.3 and 12.1.1.4). The default is
  unchanged (`Chipkin Example B-ASC`). A name must be 1 to 255 bytes with no control
  characters, otherwise the example warns and keeps the default. The name is not
  writable over the network.

### Changed

- **`--xml` works.** The help listed it but the example never read it; each received
  and sent frame now prints as an XML block.
- Vendored `common/` updated to 3.5.0 (adds an optional `--deviceName` help line).
- The self-tests' default `--port` is 47827, this example's own port in the series.
- The PICS objects-and-properties block cites the CAS BACnet Stack's property
  profiles; no row changed.

### Fixed

- **Requests no longer go unanswered on Windows**: a request arriving just as the UDP
  receive timed out was silently dropped.
- **PICS: `Database_Revision` is 8**, not a stack default of 0. The stack counts the
  objects added at start-up (cl. 12.11).

## [1.4.0] - 2026-10-16

Built on CAS BACnet Stack 6.x (`64b2cfac5`, 6.0.23), Protocol_Revision 30. Includes
the changes first developed as 1.2.1 to 1.3.0.

The example now performs the B-ASC Profile Function (ANSI/ASHRAE 135-2024 Annex L.4.3):
it allows other devices to modify its objects and responds to communication control
messages, with something for communication control to silence. The BACnet Surface is
unchanged (DS-RP-B, DS-WP-B, DM-DDB-B, DM-DOB-B, DM-DCC-B; the same eight objects).

### Added

- **I-Am heartbeat**: an unsolicited I-Am broadcast every 5 s. DeviceCommunicationControl
  `disable-initiation` stops it (cl. 16.1.2); `enable`, or the end of the time duration,
  resumes it.
- **Actuator simulation**: the outputs act on the winning command and the inputs report
  it back. Analog Output 1 has `Min_Pres_Value` 10.0 and `Max_Pres_Value` 30.0 (out of
  range setpoints get `value-out-of-range`) and `Reliability` (`no-output` while the
  simulated valve actuator is disconnected).
- **Segmentation is supported** (`segmented-both`, `Max_Segments_Accepted` 16).
- Automated self-tests under `tests/` (`run_wire_tests.py`), which also run in CI.
- New documents: `TUTORIAL.md` (extending and reviewing the example) and
  `docs/PICS.md` (the conformance statement).

### Changed

- **The Device is now named "Chipkin Example B-ASC"** (was "Rainbow") so examples on one
  network can be told apart.
- **Protocol_Revision is 30** (was 24).
- The up/down keys disturb the simulated temperature; the valve brings it back.
- Build documentation uses the adapter's default source mode: `cmake -B build -S .`
  then `cmake --build build --config Release`, on every platform. If you have an older
  build tree, run `cmake -B build` again.
- README and PICS describe what can be observed, the simulation and the self-tests.
- `common/` updated to 3.4.0: a broadcast addressed to the socket's own address is sent
  to the subnet broadcast.

### Fixed

- **`--dcc-password` was advertised but ignored.** It is now read, and a start-up line
  says a password is required (never the password itself). With a password set, a wrong
  or missing one gets `password-failure`; the deprecated `disable` gets
  `service-request-denied`.
- **README overclaimed `disable-initiation`.** Per cl. 16.1.2 a device may still answer
  Who-Is and Who-Has, so README and PICS now say what is observable.
- **`Application_Software_Version` and `Firmware_Revision` were hardcoded** to "1.0.0";
  they now report the build's version and the CAS BACnet Stack version.

## [1.2.0] - 2026-09-15

Built on CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21). Includes the changes first developed
as 1.1.0.

### Added

- **Who-Has / I-Have (DM-DOB-B) is advertised.** The device always answered Who-Has but
  `Protocol_Services_Supported` said it did not. Who-Is/I-Am and Who-Has/I-Have are now
  reported.
- **`Description` on the Device is readable** (was `unknown-property`).
- **`Units` on the Analog Output** is served (the stack was substituting `no-units`).
- `--help` and `--version`.
- A recipe for adding a second analog input, a per-object-type checklist and a table of
  what the application must serve.
- README sections for the objects and properties, the example series and the footprint;
  releases publish `metrics-windows.json` and `metrics-linux.json` (binary size,
  start-up time, stack commit).

### Changed

- **The stack is linked through the `CASBACnetStack::Adapter` CMake target** instead of
  globbing the stack sources. `CAS_BACNET_STACK_LINK` selects `SOURCE`, `STATIC` or `DLL`
  mode.
- **Every `GetProperty*` callback gained a trailing `uint32_t* errorCode`**, so a
  callback that declines can name the BACnet error. `State_Text` with an out of range
  array index now returns `invalid-array-index`.
- `BACnetStack_AddNetworkPortObjectWithNetworkNumber()` is folded into
  `BACnetStack_AddNetworkPortObject()`; links are identified by Network Port object
  instance. `common/` is updated to 2.1.0.
- Documentation corrections: version banner and sample output match the shipped
  `common/`, terms defined at first use, and new sections on demo-only code in `common/`
  and the `BACnetStack_Tick()` contract.

### Fixed

- **The default device instance is now 389003**, not 389001, which belongs to B-SS.
  Two examples on one subnet no longer claim the same instance. `--deviceID` still
  overrides.
- DeviceCommunicationControl returned an unset error code when the request targeted a
  different device instance.

## [1.0.0] - 2026-06-16

### Added

- Initial **B-ASC (BACnet Application Specific Controller)** profile example for the CAS
  BACnet Stack in C++.
- **Device** object with its full identity, and Network Port 1 with BACnet/IP addressing.
- Read-only sensor objects: Analog Input 1, Binary Input 1, Multi-State Input 1.
- Commandable outputs: Analog Output 1, Binary Output 1, Multi-State Output 1, each with
  a 16-slot `Priority_Array` and `Relinquish_Default`.
- DS-RP-B, DS-WP-B, DM-DCC-B (with optional password; the deprecated plain `disable`
  returns `service-request-denied`), and Who-Is / I-Am discovery.
- All required properties for Protocol_Revision 24 on every object.
- Interactive keys (`h`, `q`, up/down) and the options `--port` and `--deviceID`.
- Cross-platform CMake build, with the CAS BACnet Stack as a git submodule (clone with
  `--recursive`), and a GitHub Actions workflow that builds Windows and Linux and
  publishes a release on a `vX.Y.Z` tag.
