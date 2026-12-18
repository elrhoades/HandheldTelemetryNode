# Handheld Telemetry Node

A US 902–928 MHz handheld for Open Orbit CubeSat Team field use. It supports digital push-to-talk (PTT), text messaging, and positioning on offline maps. The design targets field use without an individual operator license. This project is intended as a practical exercise in embedded design, PCB layout (KiCad), and LTspice.

Prototype 1 supports conducted RF characterization with an SDR and bench instruments. Prototype 2 adds a second handheld for direct communication and group enrollment. Additional handhelds follow device validation, test, and characterization.

## Concept of Operations

Team members tune to the same RF channel in the 902–928 MHz band. PTT, messaging, and telemetry reach designated recipients on that channel through participating relays. User-configured aliases identify handhelds by their associated persistent device address and display.

| Field activity | Handheld behavior |
| --- | --- |
| Speak to the team | Press PTT and speak. If the floor is available, listeners hear the transmission and see the originating speaker’s name. Reachable relays can extend coverage. |
| Navigate | View the local GPS fix on an offline map. Enable sharing to broadcast position. A peer that stops reporting remains at its last known point with a stale indication. |
| Send a direct message | Select a contact. Direct text and its delivery receipt travel between the two handhelds. |
| Message a group | Members monitoring the chat can confirm receipt independently. A relay holding a message can deliver it to an eligible member after the sender leaves, within the original retry window. |
| Record a track | Record the local track and selected peer tracks for later export. |

## Requirements

### Communication

#### Device identity and audience

| ID | Requirement |
| :---: | :--- |
| COM-01 | Support live direct and group PTT, messaging, and telemetry between compatible handhelds. |
| COM-02 | Allow the operator to assign local aliases to the handheld’s own persistent MAC address and those of other devices. |
| COM-03 | Identify sending and receiving devices in packets only by their persistent MAC addresses. |
| COM-04 | Include the originating device's persistent address in every PTT, messaging, and telemetry packet. |
| COM-05 | Allow users to configure audience for PTT, messaging, and telemetry independently. |
| COM-06 | Address public PTT, messaging, and telemetry to a common address distinct from device-specific persistent addresses. |
| COM-07 | Address direct PTT, messaging, and telemetry to one handheld by persistent address. |
| COM-08 | Address group PTT, messaging, and telemetry to a discrete list of persistent addresses. |

#### Group membership and sessions

| ID | Requirement |
| :---: | :--- |
| COM-09 | Any device may initiate a group through a request made to a discrete list of persistent addresses. |
| COM-10 | Require independent devices to acknowledge group registration before being added to the recipient list. |
| COM-11 | Require groups to proliferate updated recipient lists following registration or disenrollment notification. |
| COM-12 | Devices initiate a fresh session upon joining a group, without requesting earlier history. |
| COM-13 | Preserve group membership through a temporary loss of radio contact. |
| COM-14 | Announce withdrawal to the group when the operator leaves. |
| COM-15 | After withdrawal, reply directly to the sender of each packet received for the former group with a withdrawal notice. |
| COM-16 | Clear a group chat’s local history upon withdrawal. |

#### Live voice and telemetry

| ID | Requirement |
| :---: | :--- |
| COM-17 | Grant the PTT floor to one speaker at a time per connected voice group, including public. |
| COM-18 | Preserve speech from the PTT button press when the user obtains the floor. |
| COM-19 | Do not acknowledge addressed PTT and telemetry packets upon receipt. |
| COM-20 | Allow telemetry, messaging, and acknowledgement packets to progress during sustained PTT. |

#### Message delivery and history

| ID | Requirement |
| :---: | :--- |
| COM-21 | Acknowledge each addressed messaging packet upon receipt, including duplicate copies. |
| COM-22 | Display each received message once. |
| COM-23 | Retry eligible unacknowledged messages when communication resumes. |
| COM-24 | Retain the latest 100 messages per chat by default (provisional, prefer user-configurable limit). |

### Radio

| ID | Requirement |
| :---: | :--- |
| RF-01 | Operate the field network in 902–928 MHz as a non-hopping digital transmission system under 47 CFR § 15.247. |
| RF-02 | Limit conducted power at the field antenna feed to 30 dBm, with the reduction required for antenna gain above 6 dBi. |
| RF-03 | Provide top-facing, user-accessible 50 Ω antenna ports for each band. |
| RF-04 | Route each radio band over a fixed PCB path with transmit/receive switching inside its front-end module. |
| RF-05 | Provide an unpopulated π matching footprint at each antenna feed. |
| RF-06 | Clock the AT86RF215 from an external 26 MHz temperature-compensated crystal oscillator. |
| RF-07 | Use −10 dBm nominal mean conducted power during a packet at each AT86RF215 differential transmit port as the drive reference (provisional). |

### Network

#### Coverage and forwarding

| ID | Requirement |
| :---: | :--- |
| NET-01 | Support a direct link of at least 1 km in an open field with both handhelds at chest height (provisional). |
| NET-02 | Support at least 10 active nodes on the field network (provisional). |
| NET-03 | Update group routes as links become available or are lost. |
| NET-04 | Participate in forwarding on the selected channel for messaging and telemetry according to the user-configured audience. |

#### Enrollment and delivery

| ID | Requirement |
| :---: | :--- |
| NET-05 | Send the initial group invitation to each contact individually. |
| NET-06 | Register an invited handheld only after its operator accepts. |
| NET-07 | Direct and group messaging will require receipts or retries. |
| NET-08 | Direct and group PTT and telemetry will not require receipts or retries. |
| NET-09 | Public PTT, messaging, and telemetry will not require receipts or retries. |
| NET-10 | Mark an addressed message delivered to a recipient only after that recipient confirms the complete message. |
| NET-11 | Expire unconfirmed and pending messages 10 minutes after creation, counting time powered off (provisional). |
| NET-12 | Restore the chat session and unexpired pending deliveries after a power cycle. |

### Telemetry

| ID | Requirement |
| :---: | :--- |
| TEL-01 | Allow the operator to enable or disable outgoing position reports and configure audience. |
| TEL-02 | Send position reports to the selected telemetry audience every 10 seconds while sharing is enabled (provisional). |

### Maps

| ID | Requirement |
| :---: | :--- |
| MAP-01 | Provide offline maps with terrain or landmark detail for field navigation (provisional). |
| MAP-02 | Display the local GPS position and heading and remote positions and headings received for the selected audience. |
| MAP-03 | Allow the operator to zoom the map. |
| MAP-04 | Support north-up and heading-up views, including while stationary. |
| MAP-05 | Update a node’s map position and active track log only when its fix is newer than its last accepted fix. |
| MAP-06 | Mark a remote position stale when its fix reaches 5 minutes of age (provisional). |
| MAP-07 | Keep a node’s last known position on the map until the operator removes it. |

### Logging

| ID | Requirement |
| :---: | :--- |
| LOG-01 | Allow the operator to record the local track and selected remote tracks. |
| LOG-02 | Allow the operator to export recorded tracks. |

### User Interface

| ID | Requirement |
| :---: | :--- |
| UI-01 | Use a non-touch display, with user-adjustable brightness (provisional). |
| UI-02 | Provide physical controls for menu navigation, operable by one gloved hand (provisional). |
| UI-03 | Allow the operator to select among discrete RF channels (provisional). |
| UI-04 | Display the active operation. |
| UI-05 | Indicate when another speaker holds the PTT floor. |
| UI-06 | Identify devices by local alias during routine operation. |
| UI-07 | Allow the user to configure local aliases for each device address |
| UI-08 | Assign a generic local alias to each device address without a user-configured alias. |
| UI-09 | Turn the display off after 2 minutes of inactivity (provisional). |
| UI-10 | Allow the operator to wake the display. |

### Power

| ID | Requirement |
| :---: | :--- |
| PWR-01 | Provide at least 8 hours of field operation per charge (provisional). |
| PWR-02 | Use two 3500 mAh 18650 cells in parallel for a nominal pack voltage of 3.7 V (provisional). |
| PWR-03 | Prefer a common regulated 3.3 V supply for the electronics. |
| PWR-04 | Support USB-C charging during operation within the cells’ charge-temperature limits. |
| PWR-05 | Display estimated battery state of charge. |

### Environment

| ID | Requirement |
| :---: | :--- |
| ENV-01 | Operate from −40 °C to +50 °C ambient (−40 °F to +122 °F, provisional). |

## Addressing and Mesh

Each handheld loads its persistent MAC address at startup. The AT86RF215 address registers reset to zero. Microchip’s evaluation board stores its address in an AT24MAC602 EEPROM. Packets retain the originating device address through relays. The receiving handheld displays its local alias for that address, using a generic alias until the operator assigns one.

| Audience | Destination | Delivery |
| --- | --- | --- |
| Public | Common address on the selected channel | PTT, messaging, and telemetry use broadcast delivery without receipts or retries. |
| Direct | One contact’s persistent MAC address | The recipient acknowledges addressed messaging packets, including duplicates. PTT and telemetry use no receipts or retries. |
| Group | Registered recipients’ persistent MAC addresses | Group routes follow available links. Each recipient confirms its own complete message. PTT and telemetry use no receipts or retries. |

A packet receipt confirms arrival of one packet. Delivery requires confirmation of the complete message from the recipient. Duplicate copies appear once in the chat. Pending direct and group messages expire 10 minutes after creation, including time powered off. A relay holding a group message can deliver it after the sender leaves, up to the original expiry.

Invitations go to each contact individually. Acceptance adds that contact to the roster. Joining starts a fresh session. Temporary loss of contact preserves membership. On withdrawal, the handheld announces its departure and clears local group history. If it later receives traffic for that group, it sends a withdrawal notice directly to the sender.

**Mesh candidates.** Microchip Lightweight Mesh supports coordinator-free startup, on-demand routes, and multicast. Its published examples use other radios. RIOT provides an AT86RF215 driver and an IP routing stack. Its documented RPL configuration uses a routing root. Stack selection depends on field PHY support, audience-based forwarding, and airtime during PTT.

## Position and Display

Position reports carry the originating device address, fix time, position, and heading for the selected audience. The map and track log use fix time to discard older reports received through relays. At the provisional 10-second reporting interval, a five-minute-old fix is 30 intervals old. The map retains the last point until the operator removes the node. A newer fix replaces the point and determines its current age.

Heading-up operation at rest requires a heading source that works while stationary. GPS course over ground alone cannot supply that orientation. The display supports manual brightness adjustment and turns off after two minutes of inactivity (provisional).

## RF Hardware

The MCU exchanges packet frames with the AT86RF215 over SPI. Each band uses a fixed PCB path with transmit/receive switching inside the FEM. The field network uses the sub-GHz port.

| Use | Radio port | Johanson filter-balun | Skyworks FEM |
| --- | --- | --- | --- |
| 902–928 MHz field network | RFP09/RFN09 | 0896BM15E0025, 1.25 dB typical loss | SKY66122-11, bidirectional |
| 2.4 GHz experiments | RFP24/RFN24 | 2450FB15A050, 1.5 dB maximum loss | SKY66112-11, bidirectional |

**Transmit drive.** At the provisional −10 dBm radio output, FEM input follows `P_in = P_radio − L_balun − L_PCB` (powers in dBm, losses in dB).

| Band | Input estimate before PCB loss | Manufacturer reference at 25 °C |
| --- | --- | --- |
| 915 MHz | −11.25 dBm typical | At 3.3 V, typical small-signal gain is 33 dB and typical saturated FSK output is +27 dBm. OFDM Option 1 MCS3 is rated +27 dBm typical at −10 dB error vector magnitude (EVM). |
| 2.4 GHz | −11.5 to −10 dBm from balun loss alone | Typical output is +21 dBm at −1 dBm input with VCC1 at 1.8 V and VCC2 and VDD at 3.0 V. When VCC1 is raised to 3.0 V, Skyworks recommends input at or below −2 dBm to limit TX current. |

At 915 MHz, small-signal extrapolation gives `−11.25 + 33 = +21.75 dBm` before PCB and output losses. OFDM peaks can enter compression before mean output reaches the saturated FSK rating. At 2.4 GHz, 1.5 dB is the balun’s maximum loss. The +21 dBm FEM rating uses a higher input drive and different supply conditions. Output at the prototype operating point requires measurement on both bands.

**Drive control.** Set the drive using the radio’s `RFn_PAC.TXPWR` field (approximately 1 dB per step). Calibrate the register code for each band and waveform.

**Antenna.** The provisional 915 MHz antenna is a top-mounted, center-fed dipole with 6 dBi assumed peak gain. Installed gain and pattern depend on the antenna, enclosure, and user. Each band has a separate top-facing, user-accessible 50 Ω port for its antenna or conducted measurements.

**Antenna matching.** Retain the balun matching and FEM output networks. Reserve an unpopulated π matching network at each antenna feed. Maintain a continuous RF path through the series position using a bypass or 0 Ω link. Leave both shunt positions open. Tune with the antenna installed in the enclosure. Balun pin 6 is ground at 915 MHz and unconnected on the 2.4 GHz part.

**Frequency reference.** Use a 26 MHz TCXO to limit frequency drift over the operating temperature range. DC-couple its ground-referenced, 0.6–1.6 V peak-to-peak clipped sine output to TCXO and ground XTAL2. Opposite 1 ppm reference errors produce 1.83 kHz relative offset at 915 MHz. The PHY frequency-offset budget includes initial tolerance, temperature drift, and aging.

## Radio Performance

### US field operation

The field transmitter uses a fixed channel selected by the operator. The design targets § 15.247 digital transmission system. Formal certification is outside the initial prototype scope. The § 15.23 authorization exception requires personal use, non-kit construction, no marketing, and at most five units.

| Constraint | Design basis |
| --- | --- |
| Minimum 6 dB bandwidth, § 15.247(a)(2) | At least 500 kHz measured at the transmitter output. Nominal PHY bandwidth screens candidates. |
| Conducted power, § 15.247(b)(3–4) | Maximum 30 dBm for antenna gain up to 6 dBi. Reduce by the gain above 6 dBi. |
| Spectral density, § 15.247(e) | At most +8 dBm in any 3 kHz during continuous transmission. Use the same power determination method as for conducted output. |
| Band edges and spurious emissions, § 15.247(d) | Outside 902–928 MHz, the 100 kHz attenuation criterion is 20 dB for the peak-power method or 30 dB for the RMS-power method, subject to § 15.209. The third harmonic spans 2706–2784 MHz, inside a § 15.205 restricted band with radiated limits. |
| Antenna and exposure | For a Part 15 field device, § 15.203 generally requires a permanent antenna or unique coupling and prohibits a standard user antenna jack. Handheld exposure depends on antenna placement, transmit duty, and separation from the user under § 2.1093. |

At an illustrative +21.75 dBm at the antenna feed, a hypothetical flat spectrum across 1.094 MHz would put `21.75 + 10 log₁₀(3/1094) ≈ −3.9 dBm` in 3 kHz. Actual peak density depends on the transmitted spectrum. Measure at the antenna feed after the FEM, output network, and matching footprint.

### Field PHY and channels

The provisional field design uses one PHY across all channel presets. Both OFDM candidates use 120 µs symbols. The wider Option 1 waveform leaves more room above the 500 kHz DTS minimum. Compliance depends on measured 6 dB bandwidth.

| Field candidate | Modulation and coding | Payload rate | Nominal bandwidth |
| --- | --- | ---: | ---: |
| MR-OFDM Option 1 MCS3 | QPSK, rate ½ | 800 kbit/s | 1094 kHz |
| MR-OFDM Option 2 MCS4 | QPSK, rate ¾ | 600 kbit/s | 552 kHz |

A provisional 1.5 MHz spacing gives 17 channel centers from 903 to 927 MHz. The gaps below use nominal bandwidth. Band-edge emissions and receiver selectivity determine which presets are usable.

| PHY | Gap between adjacent spectra | Clearance at each band edge | Typical rejection at first / second channel offset |
| --- | ---: | ---: | --- |
| Option 1 MCS3 | 406 kHz | 453 kHz | 21 dB at 1.2 MHz / 48 dB at 2.4 MHz |
| Option 2 MCS4 | 948 kHz | 724 kHz | 40 dB at 0.8 MHz / 51 dB at 1.6 MHz |

Microchip Table 10-23 gives chip-level rejection at 868 MHz, 25 °C, and 3.0 V with a modulated interferer.

### PTT airtime

At 16 kbit/s constant bitrate, a 20 ms mono Opus frame contains 40 bytes. One frame per radio packet gives 50 packets/s while speaking. RF-07 sets the modulated chip output to −10 dBm nominal. Airtime depends on frame length and PHY settings and is independent of transmit drive at a fixed PHY rate.

For sizing, assume a 75-byte PHY payload (PSDU): 40 bytes of audio, 21 bytes of MAC header (frame control, sequence number, one PAN ID, and two 64-bit addresses), 8 bytes for the original speaker across relays, 4 bytes of other application fields, and a 2-byte frame check sequence. This is an example addressed frame. A different destination format or an explicit recipient list changes its length.

Both candidates use 120 µs symbols. With one-symbol interleaving, the short and long training fields occupy 4 + 2 symbols. The 36-bit PHY header uses MCS0 and takes 3 symbols for Option 1 or 6 for Option 2. The payload requires `ceil((8 × PSDU_bytes + 6 tail bits) / data_bits_per_symbol)` symbols, including padding.

| PHY | Payload bits/symbol | Training + header + payload symbols | Airtime per packet | One speaker | With one relay |
| --- | ---: | ---: | ---: | ---: | ---: |
| Option 1 MCS3, 800 kbit/s | 96 | 6 + 3 + 7 | 1.92 ms | 9.6% | 19.2% |
| Option 2 MCS4, 600 kbit/s | 72 | 6 + 6 + 9 | 2.52 ms | 12.6% | 25.2% |

Occupancy is `airtime × 50 × transmissions per packet` in the same contention area. The relay column assumes one same-length forward per packet. Floor control, radio turnaround, contention, telemetry, and text require additional time.

### 915 MHz link budget

At the provisional −10 dBm chip output, the 1.25 dB typical balun loss gives −11.25 dBm at the SKY66122-11 input before PCB loss. For each OFDM mode, use the mean conducted power at the assembled TX antenna feed that satisfies the waveform’s EVM and emissions limits. This power remains unmeasured at the specified drive.

At 915 MHz and 1 km, free-space loss is `20 log₁₀(4πdf/c) = 91.7 dB`. With both antennas aligned for 6 dBi peak gain, received power at the antenna feed is `P_RX = P_TX,feed − 79.7 dB − L_excess`. Link margin is `P_RX − S_RX,feed`, using sensitivity referred to the same feed.

| PHY | TX reference at 3.3 V | Typical chip sensitivity | 1 km free-space example |
| --- | --- | ---: | --- |
| Option 1 MCS3 | SKY66122-11 specifies +27 dBm typical at −10 dB EVM | −104 dBm | If +21.75 dBm reaches the antenna feed, EIRP is +27.75 dBm and received power is about −58.0 dBm. |
| Option 2 MCS4 | Mode-specific output at −10 dBm chip drive is undetermined | −104 dBm | Received power is 79.7 dB below the measured TX feed power. Each 1 dB of TX backoff reduces margin by 1 dB. |

**Receive path.** The FEM LNA precedes the balun and the AT86RF215. At 915 MHz the nominal signal gain to the chip is `16 − 1.25 = 14.75 dB` before PCB loss. For sensitivity, use the cascaded noise factor at the FEM antenna port:

`F_system = F_FEM + (L_balun × F_radio − 1) / G_FEM`

Gain, loss, and noise factors in this equation are linear power ratios. The estimates assume matched stages at room temperature, LNA enabled, negligible loss ahead of the FEM, and unchanged demodulator SNR requirement.

| Band | FEM RX gain / noise figure | Balun loss | Chip noise figure | Estimated system noise figure |
| --- | --- | --- | ---: | ---: |
| 915 MHz | 16 dB / 2.6 dB typical | 1.25 dB typical | 4.5 dB | 2.76 dB |
| 2.4 GHz | 11 dB / 2.7 dB typical | 1.5 dB maximum used | 4.3 dB | 3.19 dB |

Microchip Table 10-18 gives −104 dBm chip sensitivity for both field OFDM modes at 868 MHz, 3.0 V, and 25 °C with a 250-byte payload and less than 10% packet error rate. Applying the 915 MHz noise-figure improvement gives an estimated antenna-port sensitivity of `−104 − (4.5 − 2.76) ≈ −105.7 dBm`. At +21.75 dBm TX feed power, the 1 km free-space margin is approximately **47.8 dB** with two aligned 6 dBi antennas. Loss before the LNA subtracts directly from this margin. Installed antenna gain, ground reflections, and interference also affect the field link.

Measure assembled sensitivity by injecting calibrated OFDM packets at the RX antenna feed and recording packet error rate versus input power for each mode. Using that measured sensitivity in the budget includes the FEM, balun, and PCB losses once.

## Power

The provisional pack has two 3500 mAh cells in parallel (1S2P). Nominal pack voltage is 3.7 V and capacity is 7.0 Ah. USB-C supplies the charger and operating load through the power path. The electronics target a regulated 3.3 V rail. Regulator selection depends on the usable cell-voltage range and peak transmit current.

| Device | Recommended supply range or limit | Consequence |
| --- | --- | --- |
| AT86RF215 | 1.8–3.6 V on DEVDD and EVDD | 3.3 V nominal is within range. |
| SKY66122-11 | 3.0–5.0 V | Skyworks provides 3.3 V TX specifications. |
| SKY66112-11 | 3.3 V maximum on VCC1, VCC2, and VDD | A 3.3 V nominal setpoint leaves no positive tolerance. Include regulator accuracy, ripple, and load transients in the maximum pin voltage. |

| Quantity | Design basis |
| --- | --- |
| Pack energy | `3.7 V × 7.0 Ah = 25.9 Wh` nominal. Over eight hours this allows about 3.24 W average at the pack before capacity derating. Conversion losses reduce the power available to the electronics. |
| 915 MHz FEM load | During TX, FEM input power is `3.3 V × I_TX` at the chosen waveform and drive. Weight TX, RX, and standby by duty cycle and include regulator losses. TX current at this operating point is unverified. |
| Display load | Weight screen-on power at the selected brightness and screen-off power by time in each state. The two-minute timeout alone does not determine duty cycle. |
| Cold operation | Check cell discharge rating and available capacity under TX load at −40 °C. Charging limits apply to the battery temperature. |

## Future Work

- **User-selectable PHY.** Qualify bandwidth, output power, spectral density, emissions, and the channel plan separately for each mode before enabling a user selection.
- **Recorded voice messages.** Consider store-and-forward audio clips after live PTT and text messaging.
- **400 MHz path.** A 70 cm path and the 915 MHz path share the same differential radio port, RFP09/RFN09. A future single-pole, double-throw (SPDT) switch could select separate 50 Ω paths after a balun specified for both bands. The present 915 MHz balun covers 863–928 MHz.
- **Raw I/Q over USB-C.** An LVDS-to-USB bridge would interface to the radio’s 64 MHz double-data-rate link. One full-rate stream carries `4 million complex samples/s × 4 bytes = 16 MB/s`.

## References

- Field radio rules and path loss. [47 CFR § 15.247](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/section-15.247) and [ITU-R P.525-5, §2.3](https://www.itu.int/dms_pubrec/itu-r/rec/p/R-REC-P.525-5-202411-I%21%21PDF-E.pdf).
- Authorization and measurement. [§ 15.201](https://www.law.cornell.edu/cfr/text/47/15.201), [§ 15.23](https://www.law.cornell.edu/cfr/text/47/15.23), [§ 15.31](https://www.law.cornell.edu/cfr/text/47/15.31), [§ 15.203](https://www.law.cornell.edu/cfr/text/47/15.203), [§ 15.205](https://www.law.cornell.edu/cfr/text/47/15.205), [§ 15.209](https://www.law.cornell.edu/cfr/text/47/15.209), and [§ 2.1093](https://www.law.cornell.edu/cfr/text/47/2.1093).
- Radio and reference schematic. [AT86RF215 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-42415-WIRELESS-AT86RF215_Datasheet.pdf), Fig. 3-1, §§4.5, 6.1.5, 6.4.3 and 6.15, Tables 6-51, 6-64, 6-88, 10-15, 10-16, 10-18 and 10-23. [ATREB215-XPRO-A board design files and user guide](https://www.microchip.com/en-us/development-tool/atreb215-xpro-a).
- Balun pinouts and matching. Johanson [0896BM15E0025](https://www.johansontechnology.com/docs/1821/0896BM15E0025_EpCmtEC.pdf), p. 3, and [2450FB15A050](https://www.johansontechnology.com/docs/796/2450FB15A050_VdAqien.pdf).
- FEMs. Skyworks [SKY66122-11](https://www.skyworksinc.com/-/media/SkyWorks/Documents/Products/2901-3000/SKY66122-11_204782G.pdf), Tables 1 and 4–7, Fig. 15, and [SKY66112-11](https://www.skyworksinc.com/-/media/4C7B484628BA46BDADCB2E2AACDFA1ED.pdf), Tables 2–6 and “Effect of Vcc1.”
- OFDM framing and timing. [Keysight MR-OFDM frame structure](https://helpfiles.keysight.com/csg/n7610b/Content/Main/802.15.4g%20MR_OFDM.htm) and [SUN-OFDM frame duration, § 3](https://doi.org/10.3390/electronics9101691).
- Audio. [Opus codec, RFC 6716](https://www.rfc-editor.org/rfc/rfc6716).
- Mesh addressing, packet format, and routing. [Microchip Lightweight Mesh, SDK and AVR2130/AVR2131 guides](https://www.microchip.com/en-us/development-tool/atmel-lightweight-mesh).
- Radio driver and IP routing. [RIOT AT86RF215 driver](https://doxygen.riot-os.org/group__drivers__at86rf215.html) and [RIOT RPL guide](https://guide.riot-os.org/networking/rpl/).
