# Z-558 V2.1 Payment Announcement Box
## Photo-Based Technical Analysis

### Purpose

This note explains what can be learned from the supplied front and back PCB photographs and how the main sections likely work together. The board is a Walnut Medical Z-558 V2.1. The photos support a clear functional model, but they do not support a complete net-by-net schematic.

The most likely product is a rechargeable cellular audio annunciator. A cellular module receives or manages an event, firmware selects an announcement, and an audio amplifier drives a speaker. The photographs do not prove how the payment event is authenticated, which service sends it, or whether voice playback comes from stored audio, text-to-speech, or another source.

### What is visible

| Observation | Likely function | Confidence |
|---|---|---|
| Board label Z-558 V2.1 and Walnut Medical | Board identity and revision | High |
| Shielded module marked A7672S | Cellular modem and embedded interfaces | High |
| U3 marked 8002A beside the speaker connector | Mono speaker amplifier | High |
| P1 next to the SIM holder | SIM interface | High |
| P2 marked with positive and negative polarity | Battery connection, probably a one-cell pack | Medium-high |
| P3 USB-C connector | Charging/power input; data use is possible but unconfirmed | High for connector, low for data route |
| P4 marked SPK | Speaker connector | High |
| SW1–SW6 tactile switches | User controls | High; assignments unknown |
| Small coaxial-looking J1 near the modem | Likely cellular antenna connection | Medium |
| F1 and TVS/ZD-labeled positions | Input or interface protection | Medium; exact parts unknown |
| TP4056 | Candidate charger from the user hint | Unconfirmed by the photos |
| Other U/Q designators and A–D pads | Small control, protection, or test circuitry may be present | Unknown |

The back-side image shows routed tracks and plated connections, but the lighting, solder mask, and component coverage prevent reliable tracing of most individual nets. No exact pin map is claimed here.

### High-level block diagram

![Z-558 V2.1 functional block diagram](../diagrams/system_block_diagram.png)

The block diagram separates observed hardware from uncertain functions. In particular, the TP4056 block is dashed because it comes from the user hint rather than a readable chip marking. The location of application logic is unknown; it may run on the A7672S or on another controller that cannot be identified from these photographs.

### How the product likely works

1. A USB-C supply powers the input and charges the battery through a single-cell charging section.
2. The battery supplies the system rail when the box is operating from battery power.
3. The A7672S registers on a cellular network using the SIM holder and an antenna connection.
4. A remote application may send an event to the device. The photos do not reveal the service protocol or its security checks.
5. Firmware or other application logic selects an announcement. The audio interface then feeds U3, marked 8002A.
6. U3 drives the speaker connector. The six tactile switches provide local controls, but their functions are not readable from the board.

This sequence describes a plausible product workflow, not verified firmware behavior.

### Cellular module, SIM, and antenna

The A7672S marking is readable on the shielded module. SIMCom identifies the A7672 family as an LTE Cat 1 module and lists a 3.4–4.2 V supply range, SIM, UART, USB, GPIO, and analog-audio interfaces. That set of features fits the visible SIM holder, antenna-style connector, and speaker amplifier. It does not prove which interface pins this board uses. [SIMCom product page](https://www.simcom.com/product/A7672.html)

The SIM holder is labelled P1. The small connector J1 looks like a coaxial RF connector, but the photographs do not confirm its impedance, antenna type, or matching network. The antenna and SIM paths should therefore be treated as functional blocks only.

### Power and charging

P3 is USB-C. F1 and nearby protection-labeled parts suggest that the incoming supply has some form of current or transient protection. The exact component ratings are unreadable. P2 has polarity markings and is likely the battery connection.

TP4056 is a user-supplied hint, not a verified board marking. If that part is used, it is a single-cell linear CC/CV charger. The Top Power datasheet describes a 4.2 V charge target and resistor-programmed current; a 2.4 kΩ program resistor is a datasheet example near 500 mA, not a value recovered from this board. [Top Power TP4056 datasheet](https://www.toppwr.com/uploadfile/file/20241228/676f612b9f2dd.pdf)

A bare TP4056 does not create a separate system power-path output. If the modem and amplifier run while charging, their load can affect charge termination. A protected cell/pack and an appropriate power-path design should be confirmed before treating the model as a build specification. The modem supply must also remain within the A7672S range during cellular transmission; the exact burst current and capacitor network need to come from the matching module hardware guide.

### Audio section

The U3 marking reads 8002A. IDCHIP describes the 8002A as a mono bridge amplifier. Its typical application lists Ci = 0.39 µF, Ri = 20 kΩ, Rf = 68 kΩ, and CB = 1 µF; these are reference values, not measurements from the PCB. The 8002A uses two active bridge outputs, so the speaker connects across the two output terminals. Neither speaker lead should be treated as ground. [IDCHIP 8002A datasheet](https://www.idchip.cn/uploads/soft/230808/1-230PQ02553.pdf)

The likely signal path is A7672S audio output, coupling or filtering components, U3, then P4. The SIMCom module family supports analog audio, but the photos do not show the exact audio pins or confirm that the board uses that mode. The nearby passive components cannot be valued reliably from the image.

### Controls and service points

Six tactile switches are visible along the lower board edge. They may select volume, language, repeat, or other functions, but no function labels are present. The safest model is six control inputs into application logic, with the controller and pin mapping left open.

USB-C D+/D− may be unused, may connect to the modem for service, or may connect to another device. The photos do not settle that question. Pads marked A–D appear to be test or programming points; their signals should not be driven until identified.

### Confidence and open questions

**Confirmed by readable markings:** board model and revision; A7672S module; U3 8002A; SIM holder; USB-C; SPK connector; six switches; P2 polarity marks.

**Strong functional inference:** the board combines cellular connectivity, battery power, local controls, and a speaker announcement path.

**Not confirmed:** TP4056 identity; charger current; battery chemistry/capacity/protection; load-sharing topology; modem pin routing; exact audio mode; SIM and RF protection details; purpose of the other ICs; switch assignments; payment server/protocol; firmware or audio storage.

### Checks that would resolve the unknowns

1. Read the charger and protection-device markings under magnification.
2. With the board unpowered, trace P3 VBUS to the charger input and P2 to the charger battery node.
3. Identify whether P2 is a protected pack and whether a separate system power-path stage exists.
4. Measure the modem rail during network registration and transmission and compare it with the module hardware guide.
5. Trace the A7672S audio output to U3 and both U3 outputs to P4.
6. Map each switch and A–D test pad with power removed before connecting signals.
7. Confirm whether USB-C D+/D− connect to the modem or remain unused.

### References

- [SIMCom A7672 product page](https://www.simcom.com/product/A7672.html) and [official technical-files listing](https://www.simcom.com/technical_files-p6.html?filetype=0&pro_cat=0&pro_li=88&time=0)
- [Top Power TP4056 datasheet](https://www.toppwr.com/uploadfile/file/20241228/676f612b9f2dd.pdf)
- [IDCHIP 8002A datasheet](https://www.idchip.cn/uploads/soft/230808/1-230PQ02553.pdf)
- Local PDFs and their download provenance are recorded in [the datasheet folder](../datasheets/README.md).
