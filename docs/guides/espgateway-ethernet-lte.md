# ESPGateway Ethernet LTE {#espgateway-ethernet-lte}

![ESPGateway Ethernet LTE](../img/guides/espgateway-ethernet-lte/espgateway-ethernet-lte.png)

!!! warning "Pre-release manual — draft for technical review"
    Revision 0.12, 22 December 2026. Product specifications, operating instructions and regulatory statements are awaiting confirmation for the production hardware and firmware. **PENDING** identifies information that must be completed before this manual accompanies a sold product. This draft does not establish FCC authorization or EU conformity.

> FCC SDoC review scope: Only product identification, operation/test configuration and applicable FCC information are submission blockers. General product-detail placeholders below are not SDoC requirements unless Intertek specifically requests them. Radio-module integration conditions are reviewed separately.

## Product identification {#product-identification}

This manual covers the ThingPulse ESPGateway Ethernet LTE. Match the model and hardware revision on your device to this manual before installation.

| Item | Production information |
| --- | --- |
| Product name | ESPGateway Ethernet LTE |
| Product designation on box | ESPGateway Ethernet LTE |
| GTIN-13 / EAN on box | `7649998893091` — product identifier, not an individual device serial number |
| SKU | `7649998893091` — the GTIN is used as the SKU; no separate SKU is assigned |
| Hardware origin stated on box | China (`Hardware Made in China`) |
| PCB marking | `THINGPULSE` — `ESP32 Ethernet Gateway with SIM760x and A7670x support` |
| Device serial / production batch number | Not assigned |
| PCB date marking | `2026/08/30` — confirmed hardware revision marking of the unit supplied to Intertek |
| Hardware and supplied firmware versions | Hardware revision `2026/08/30`; self-test firmware only; **PENDING** — self-test firmware version |
| Manufacturer (legal entity and full postal address) | ThingPulse GmbH, c/o Daniel Eichhorn, Bachtelweg 4, 8052 Zurich, Switzerland |
| US responsible party, where applicable | **PENDING** — US legal entity, address, telephone or internet contact |
| Product support | [ThingPulse support](../support.md) |
| Manual | <https://docs.thingpulse.com/guides/espgateway-ethernet-lte/> |

### Bottom nameplate {#nameplate}

The proposed 48 × 28 mm label fits on the underside of the enclosure. It identifies the LTE model by SKU and shows the USB-C input rating of **5 V DC, 2 A**.

![ESPGateway Ethernet LTE bottom label showing SKU 7649998893091 and USB-C input 5 V DC, 2 A](../img/guides/espgateway-ethernet-lte/nameplate.svg){ width="384" }

[Open the nameplate artwork (SVG)](../img/guides/espgateway-ethernet-lte/nameplate.svg)

**PENDING** — Verify the input rating on the assembled gateway and confirm the required radio module markings and regulatory notices before printing production labels.

## Intended use and package contents {#intended-use}

The ESPGateway Ethernet LTE is a programmable gateway for communicating with Wi-Fi or Bluetooth Low Energy (BLE) devices through its ESP32 module and uploading their data over LTE to a backend. It is intended for users who can develop and install their own application firmware.

**The device ships with self-test firmware only. You must write and install your own firmware to implement your application.** The supplied firmware is not a ready-to-use sensor gateway or MQTT application.

For example, your application could read temperature and humidity from a BLE sensor and publish those readings over LTE to an MQTT broker. This is an intended application example, not a function provided by the shipped self-test firmware.

For indoor use, placed on a desk or shelf or mounted to a wall using the enclosure mounting holes.

**PENDING:** documented use limitations, exact self-test coverage and radio modes exercised by the shipped self-test. No suitability for emergency communications or safety-critical applications has been established.

The supplied hardware consists of the enclosure, gateway PCB, LTE module, internal LTE antenna and external 2.4 GHz Wi-Fi antenna. No USB power adapter or USB cable is included; both must be supplied separately. The November production order specifies factory installation of the LTE module and antenna.

USB-C is the only power source. Battery power and Power over Ethernet (PoE) are not supported.

**PENDING — remaining packing-list details:** antenna part numbers, SIM requirements and printed safety/quick-start insert. Accessories must match the configuration assessed for this model.

## Technical specifications {#technical-specifications}

[Download the circuit schematic (PDF, 3 pages)](../img/guides/espgateway-ethernet-lte/ESPGateway-Ethernet-LTE-v1.0.3.pdf)

The schematic dated 2026-11-04 (revision 1.0.3) identifies the A7670G LTE assembly as U6. The PCB date marking remains `2026/08/30`. The PCB supports both SIM760x and A7670x assemblies, so check the fitted module to identify the modem.

| Parameter | Known information and remaining confirmation |
| --- | --- |
| Power input | 5 V DC, 2 A via USB-C only (proposed [nameplate](#nameplate) rating). SW1 switches the 5 V supply to the LTE assembly (U6, pin 5) and the 3.3 V regulator (Q2). |
| External power supply and cable | Not included; use a 5 V DC USB power supply capable of at least 2 A. **PENDING** — safety characteristics and approved cable limits |
| Ethernet | RJ45 (J1, HR911105A), LAN8720A-CP-TR controller (U1). PoE power is not supported; **PENDING** — supported data rates. |
| LTE assembly | [AND-Global BK-A7670G](https://www.and-global.com/list_23/662.html), listed with SIMCom A7670G-LLSE (LTE Cat 1). Photographed assembly: SIMCom A7670G, P/N S2-10AZT-Z33CL, carrier marked BKP-7670 V3; FCC ID marking 2AJYU-8BAE003. **PENDING** — reconcile LLSE supplier designation with fitted part number, production-variant coverage and review approval documents. The photographed modules and antennas match the sample supplied to Intertek. |
| Wi-Fi / Bluetooth module | ESP32-WROVER-IE photographed; FCC ID marking 2AC7Z-ESP32WROVERE. Schematic specifies ESP32-WROVER-IE-N16R8 (U3). **PENDING** — full ordering-suffix/production-sample match, grant review and enabled firmware modes. |
| USB-to-UART bridge | CH9102F (U5), connected to the USB-C data lines |
| Indicators and controls | Four WS2812E-V5 LEDs (LED1–LED4); LED colours, patterns and meanings are defined by the firmware implementer. Power switch SW1 and a button wired to GPIO4. The button has no function in the shipped self-test firmware. |
| SIM | Nano-SIM; remove the enclosure screws to access the internal slot with power disconnected. **PENDING** — card orientation, holder operation and carrier requirements |
| Operating / storage environment | Indoor use. **PENDING** — finished-gateway operating/storage temperature, humidity, altitude and ingress protection |
| Dimensions and mounting | Desk/shelf placement or wall mounting using the enclosure mounting holes. **PENDING** — enclosure dimensions, mounting hardware, orientation and clearances |
| Expansion interfaces | Two 10-pin, 2.54 mm headers (X1/X3) shown; **PENDING** — enclosure accessibility, electrical limits and supported accessories. |

### Radio bands and antennas {#radio-bands}

The supplier identifies the modem type as A7670G-LLSE. The photographed module is marked A7670G, P/N S2-10AZT-Z33CL, without the LLSE suffix; that variant mapping remains unverified. Until resolved, the following table is not a confirmed band list for the photographed device. The following are **module capabilities**, based on [SIMCom’s A7670G-LLSE datasheet, version 2021.11](https://datasheet.lcsc.com/datasheet/pdf/a6ff746802142b3caed58b61817fe57c.pdf?productCode=C21264512), not a declaration of the gateway’s approved operating bands.

| Cellular mode | Module-supported bands / nominal band designations |
| --- | --- |
| LTE-FDD | B1, B2, B3, B4, B5, B7, B8, B20, B28, B66 |
| LTE-TDD | B34, B38, B39, B40, B41 |
| GSM / GPRS / EDGE | 850, 900, 1800, 1900 MHz |

LTE Cat 1 supports module-level rates up to **10 Mbps downlink / 5 Mbps uplink**. Actual gateway throughput depends on the host interface, firmware, network and signal conditions. Confirm the LLSE marking on the production module before applying this band list to a different A7670G revision. “Global” does not guarantee service or authorization in every country.

The gateway uses an internal foil cellular antenna and an external 2.4 GHz Wi-Fi antenna. Antenna part numbers, gain by band, connectors and installation conditions remain **PENDING**.

| Release information | Status |
| --- | --- |
| Enabled cellular bands and modes | **PENDING** — confirm production firmware/network configuration against the module list above; include GSM/GPRS/EDGE in the assessment if enabled |
| Frequency ranges and maximum RF output power | **PENDING** — provide transmit/receive ranges and maximum power per enabled band/mode from the applicable module documentation and final assessment; state conducted power or EIRP and include relevant tolerances |
| Wi-Fi and Bluetooth | **PENDING** — enabled modes, frequencies and maximum powers for the ESP32 radio |
| Regional restrictions and simultaneous transmission | **PENDING** — establish permitted countries, radio combinations and installation restrictions |
| RF exposure and antenna-to-person separation | **PENDING** — use final assessment and authorization conditions; no generic separation distance is specified |

The LLSE datasheet does not specify RF output power. No value from a different A7670G hardware revision has been substituted. Module supply-voltage and temperature limits are also not finished-gateway ratings; see the [nameplate](#nameplate) for the proposed USB-C rating. Enclosure operating limits remain to be confirmed.

## Safety and installation {#safety}

The following safety text is proposed for review against the final product risk assessment.

- Read the completed instructions before connecting power. Use only the specified power source, cables and approved antennas.
- Disconnect power before installing or removing a SIM, antenna or expansion accessory, unless the final instructions explicitly permit that operation while powered.
- Keep the device dry and away from excessive heat. Do not operate outside the specified environmental limits. Keep ventilation openings clear.
- Do not use a damaged device, cable or power supply. Disconnect power if there is smoke, an unusual smell or visible damage, and contact support.
- Observe restrictions on radio equipment in hospitals, aircraft and potentially explosive environments.
- Install antennas according to the approved placement and separation instructions. Do not substitute antennas or change radio settings beyond the documented limits.
- Disconnect power before cleaning; use a dry cloth. Keep small parts away from children.

**PENDING before release:** add product-specific electrical, thermal, mechanical, ESD and RF exposure precautions; confirm accessible ports, mounting and power disconnection. Users open the enclosure by removing screws to install the nano-SIM; the final illustrated procedure remains to be completed.

## First-time setup {#setup}

**Draft sequence — validate on the production sample before use.**

1. Check the model, package contents and required power rating.
2. Disconnect USB power, remove the enclosure screws and open the enclosure to access the nano-SIM slot. Insert the nano-SIM, then close the enclosure and refit the screws before reconnecting power. Connect the supplied external Wi-Fi antenna to its designated connector. The LTE foil antenna is factory-installed inside the enclosure. **PENDING:** connector diagram, SIM orientation and holder opening/locking procedure.
3. Connect Ethernet if required by the documented self-test or your application. Do not use Ethernet as a power source. **PENDING:** cable requirements.
4. Position the device and antennas using the mounting clearances and RF separation specified above.
5. Follow the [browser flashing and self-test instructions](#self-test).
6. Develop application firmware for the ESP32 that communicates with your Wi-Fi/BLE devices and transfers data through the LTE assembly. **PENDING:** documented development environment, board configuration, pin assignments and programming procedure.
7. Install your application firmware using the documented programming procedure. **PENDING:** exact commands/tools, flashing settings and self-test recovery image.
8. In your application, configure the carrier/APN, backend endpoint and authentication. For an MQTT application, configure broker, topics and credentials, then verify that sensor readings arrive. These settings are application-defined; no factory configuration interface is documented.

## Browser flashing and self-test {#self-test}

Flashing installs the self-test firmware in place of the current application firmware. Keep a copy of your application before proceeding.

1. Connect the supplied external Wi-Fi antenna. For the Ethernet checks, connect the gateway to an Ethernet network with DHCP. For the optional cellular data test, install an active data SIM with power disconnected, then close the enclosure. The LTE antenna is internal.
2. Connect the gateway to the computer using a USB data cable and provide the specified 5 V DC / 2 A power capability. A charge-only cable cannot carry the flashing or test commands. **PENDING:** validate the computer USB/power arrangement and supported browser for the final instructions.
3. Open the [ThingPulse ESPGateway Ethernet LTE flasher](https://iot-flasher.thingpulse.com/device/espgateway-ethernet-lte) and follow its connection and flashing instructions.
4. After flashing, trigger the self-test from the page. It does not start automatically at power-on. Read the pass/fail results on the page.
5. The usual test takes a few seconds according to the observed workflow. Cellular registration or timeouts can make the cellular test substantially longer. Each run finishes and waits for another request; it does not repeat automatically.

### What the self-test checks

The following describes reviewed test-suite source `espgateway-ethernet-a7670g/6` (protocol 2). **PENDING:** confirm that the browser distributes this build and which test modes its interface exposes.

| Test | Coverage |
| --- | --- |
| Hardware checks | ESP32 memory/chip information, modem communication, identity and status |
| Ethernet | Initialization, link, IP address, negotiated speed and duplex; no sustained application traffic test |
| Optional cellular data test | SIM readiness, LTE registration, packet attachment and a real HTTP GET through the modem; success requires HTTP 204 with an empty response body |
| Wi-Fi / BLE | No explicit Wi-Fi connection/traffic or BLE test; initializing Wi-Fi and reporting its MAC address does not verify wireless connectivity |

The default hardware test does **not** prove LTE internet access. For the optional cellular test, the firmware requires the SIM provider's APN and a test URL returning HTTP 204. A result containing `Test Set: cellular` and `Cellular Internet Request: OK` identifies a successful cellular request. A successful run closes its HTTP service and deactivates the test data context.

Keep the test results with the device's hardware revision. This source reports the test-suite identifier, build date/time and firmware ELF SHA256, which help identify the tested build. Do not publish SIM identifiers or other private details from the report.

## Troubleshooting {#troubleshooting}

| Symptom | Initial check |
| --- | --- |
| Device does not start | Check the specified supply, cable and connector; disconnect if anything is damaged. |
| Application does not upload sensor data | The shipped firmware performs self-test only. Confirm your own application has been installed and implements sensor reading and backend transfer. |
| Ethernet connection fails | Check the cable and network port, then the firmware network settings. |
| LTE connection fails | With power disconnected, check SIM installation and the external antenna connection; check subscription, coverage and APN. Contact support for suspected internal LTE antenna faults. |
| Repeated restart or loss of connection | Check power supply suitability and environmental limits; contact support if the problem persists. |

LED meanings are application-specific; consult the documentation supplied by your firmware implementer. Start the self-test from the ThingPulse flashing and self-test page linked above; pass/fail results appear on that page. **PENDING:** recovery instructions. When contacting support, provide model, hardware/firmware revision and fault description. Do not post SIM credentials or network passwords publicly.

## Regulatory information {#regulatory}

### United States {#united-states}

**PENDING — no compliance claim in this draft.** Insert the final host/module FCC identification, applicable Part 15 operating statement, changes/modifications notice, Class A or Class B interference notice as determined by testing, US responsible-party information where required, and approved RF exposure/installation text. LTE licensed-service authorization and simultaneous transmission must also be covered by the assessment.

## Document revision {#document-revision}

| Revision | Date | Scope |
| --- | --- | --- |
| 0.12 | 2026-12-22 | Added draft bottom nameplate and updated the power connections and A7670G designation from the November schematic. |
| 0.9 | 2026-10-12 | Pre-release manual covering product identification, hardware and radio information, intended use, user-developed firmware and safety; remaining production details and regulatory review pending |
