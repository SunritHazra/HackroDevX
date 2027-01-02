---

Title: HackroDevX
Author: Sunrit Hazra  
Description: A development board (devboard) based on the Raspberry Pi RP2040 SoC with USB-C connectivity.
Created on: 06-30-2026  
Started on: 27-06-2026
Updated on: 30-12-2026
Design Progress (%): 100%
PC (Laptop) Used: ASUS Vivobook 15 X540UAR
Credits: Forge YSWS — Hack Club (USA)

---

# Day 1 — 27.06.2026: Drawing the Schematic, Assigning Footprints & Placing Components

For the development board, I have followed the Starter Project Guide from Hack Club Stasis. Before I started, I was thinking about what I can name my project. I guessed I could name it "HackroDevX"

In this naming system, there are three parts:

* The first phrase is either a random word or "Hackro".
* The second phrase is a short phrase taken out of the thing's real name like "Dev", "Pad", or "Split".
* The third part is just a letter like "X" or somtehing else.

Thus giving the name "HackroPadX".

With the name confirmed, I opened KiCad and started reading the guide at the same time.

Here's how I did the schematic:

- First I placed down the RP2040 symbol in the center of the sheet, since it's the fundamental of the whole board.
- Then it was power and decoupling. The RP2040 has a bunch of VDD pins, so I placed one 0.1uF decoupling capacitor per power pin, eight of them for the 3.3V IOVDD line and two for the 1.1V DVDD line, plus a larger 1uF bulk capacitor on each of the two lines to smooth out bigger ripples. All power labels face upward and grounds face downward, as good schematic practice goes.
- Next was USB-C. I added a USB-C receptacle, wired SHIELD and GND to ground, and gave the D+/D- pins global labels since I'm only using one sheet. The CC1/CC2 pins got pulled down to GND through 5.1KΩ resistors so the port actually knows to deliver power.
- For stepping 5V down to 3.3V, the guide has you start with an NCP1117-3.3_SOT223 LDO, so that's what I placed first, with a 10uF bulk capacitor on either side of it, VBUS labeled before it and +3V3 labeled on its output.
- The USB D+/D- lines go into the RP2040's USB_DP/USB_DM pins through a pair of 27Ω termination resistors to stop signal distortion at high speed, and I made sure to set the D+/D- global labels to bidirectional since they carry data both ways.
- Then the crystal oscillator: a 12MHz crystal (Y1) with the standard two 15pF load capacitors on its I/O pins, pins 2 and 4 tied to GND, and a 1KΩ damping resistor on XOUT to protect the crystal and keep the signal clean. XIN/XOUT got global labels going to the RP2040.
- Since the RP2040 doesn't have any onboard flash, I added a W25Q128JVS quad-SPI flash IC and wired up all the QSPI pins (CLK, CS, and the four IO lines) with global labels matching the RP2040's QSPI pins, gave it a 0.1uF decoupling cap on VCC, and added a 10KΩ pull-up on the CS line plus a BOOTSEL push button in series with a 1KΩ current-limiting resistor down to GND, so the board can be dropped into BOOTSEL mode on boot.
- Last was breaking out the I/O. TESTEN got tied straight to GND since that pin's only for factory testing, and then I labeled every remaining GPIO along with SWCLK/SWDIO with their own names. I placed two 1x20 header symbols and one 1x3 header symbol laid out to match the Pi Pico pinout, since it's a pinout people are already used to. I skipped VSYS, 3V3_EN and ADC_VREF since I'm not adding battery support, and used the freed-up pins for extra GPIOs instead, including GPIO29 for the extra ADC-capable pin, no-connecting GPIO25 in its place.

* [This](https://github.com/user-attachments/assets/96dde608-219d-472a-9682-96a95f16b071) is the power and decopuling.
* [This](https://github.com/user-attachments/assets/9e6f4866-57e1-4350-a7fc-b4eadb88d3cd) is the USB-C and step down.
* [This](https://github.com/user-attachments/assets/4e26f85b-4016-400b-a56b-7d17701c3016) is the crystal ossilator.
* [This](https://github.com/user-attachments/assets/fbd2d72e-f6a8-4ca6-835c-226b7e35d64e) is the onboard QSPI flash.
* [This](https://github.com/user-attachments/assets/0c8a8f67-9cef-4537-8e4d-47fdbf4ebf10) is the I/O pins broken out.

Here's the full schematic:

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/9f5b815b-f46e-4861-bd8f-c9ad13450b54" />

With the schematic done, I ran ERC and got these 4 violations:

<img width="672" height="411" alt="image" src="https://github.com/user-attachments/assets/b94dea23-1723-4678-9995-7fa41b519661" />

Three of them were the standard annoying "Input Power pin not driven by any Output Power pins" warning the guide already tells you to expect and ignore, since we know the LDO and the RP2040's own regulator are genuinely supplying those rails. The fourth flagged the RP2040's VREG_VOUT pin and the LDO's output pin as two power outputs sitting on the same net, which I made a mental note of to keep an eye on, since that's not one of the errors the guide tells to ignore. It happened I kind of messed up some of the wiring as the symbol I was using was a little different from what was shown in the guide.

This is my mistake:

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/c08c151a-44a4-4494-9332-b908b86933df" />

And I fixed it carefully by understanding what the connections meant.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/6a7e96a0-3e53-44df-ba0f-44bcd3efd251" />

Next came footprints. For the most part, I stuck close to what the guide uses, since JLCPCB's basic/extended part split makes a lot of these decisions for you anyway:

- **RP2040:** QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm, straight off the datasheet.
- **Decoupling capacitors and resistors:** 0402 for all the small signal caps and resistors, since anything smaller gets hard to hand-place and 0402 is plenty stable for low current.
- **10uF bulk capacitors:** 0603, since they need a bit more room than the tiny 0402 footprint comfortably allows.
- **USB-C receptacle:** USB_C_Receptacle_HRO_TYPE-C-31-M-12, since JLCPCB doesn't have a true basic-library USB-C part.
- **Header pins:** PinHeader_1x20_P2.54mm_Vertical for the two side headers and PinHeader_1x03_P2.54mm_Vertical for the extra 3-pin header.
- **Boot button:** SW_Push_SPST_NO_Alps_SKRK, a compact SMD footprint sitting in JLCPCB's basic library, so it doesn't add anything to the assembly cost.
- **Crystal:** Crystal_SMD_3225-4Pin_3.2x2.5mm, also a JLCPCB basic part. I double-checked the footprint's pin 1/3 orientation against the datasheet since it's really easy to get a crystal's pinout backwards.
- **LDO:** switched from the NCP1117-3.3_SOT223 to the smaller MCP1700x-330xxTT in a SOT-23 package. It only handles 250mA instead of the NCP1117's much larger current, but that's more than enough headroom for the devboard.
- **Flash:** switched to the W25Q16JVZPIQ TR in the Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm package, the same smaller flash chip the actual Pi Pico itself uses, instead of the bigger W25Q128JVS from the datasheet.

Because I swapped in a different crystal than the guide's reference part, its load capacitance was slightly different, so I bumped the two load capacitors from 15pF up to 33pF to match.

With footprints assigned, I switched over to the PCB editor and hit F8 to update the PCB from the schematic. I drew the board outline next: the guide uses a compact **21×51mm** Pico-shaped outline, but I gave myself more breathing room (length) unintentionally and sized mine at **21mm × 51.5mm** instead.

From there, I placed the two big 1x20 headers using Positioning Tools against the board's corners, then placed the RP2040 dead center then moved it a little down, the USB-C connector up near the top edge, the LDO close to VBUS, the flash memory right next to the RP2040's QSPI pins, and the crystal tight against XIN/XOUT with its load caps and damping resistor sitting right beside it. Then I went through and grouped all the decoupling caps next to whichever pins they were actually decoupling, RP2040 caps together, LDO bulk caps together, and so on.

By the end of the day I had every component placed except some capacitors and resistors and the board outline drawn, but nothing routed yet.

Here's the lapse of today's session: [HDX-LPS-1-D1](https://lapse.hackclub.com/timelapse/FK_UCOY82zEO)

**Total time spent: 3h 15m**

---

# Day 2 — 28.06.2026: Routing

Today was all about routing. I started, like the guide suggests, with the flash memory's QSPI signals, since those are simple, short, low-speed traces and a good warm-up, temporarily moving the nearby decoupling caps out of the way so I had room to work.

Then came the part I was most careful with: the USB-C differential pair. I routed them randomly without realising the mistake I was making. I fixed my mistake on Day 4 by routing two D+ pins and two D- pins on the connector together first, then routed them from the USB-C connector, through the 27Ω termination resistors, and into the RP2040's USB_DP/USB_DM pins, leaving a gap inside the pair for the decoupling caps to sit in later.

I then went through and routed the rest of the RP2040's decoupling caps, the crystal's load caps and damping resistor, the USB-C CC pulldowns, and the button pull-up resistor, switching between the front copper layer for vertical-ish runs and the back copper layer (with vias where I needed to hop layers) for the rest, roughly following the guide's suggestion of routing front signals vertically and back signals horizontally where it made sense.

Back on my own board, I spent the rest of the night wiring up the header pin nets one by one, working through the GPIO breakout, and got a good chunk of the power distribution (VBUS/GND/+3V3) routed to the main cluster of components too. I left the boot button and its associated traces for later, since like the guide says, there's no one specific spot it needs to be, so it's an easy thing to slot in wherever there's room left in the devboard.

By the end of the day I had roughly half the board routed, with the fast USB signals, the flash memory, the crystal, and most of the decoupling done, and the header pins and remaining power distribution still to go.

Here's a glimpse of what I had achieved by the end of the day:

<img width="1365" height="708" alt="image" src="https://github.com/user-attachments/assets/65aa217f-e758-4a21-a872-f5569a3b56e7" />

Here're the lapses of today's session: [HDX-LPS-2-D2-1](https://lapse.hackclub.com/timelapse/aFMjs7GqHVZj) and [HDX-LPS-2-D2-2](https://lapse.hackclub.com/timelapse/7HHVShKjE44z)

**Total time spent: 2h 20m**

---

# Day 3 — 29.06.2026: Completing the Routing & Exporting PCB


Today I finished off the rest of the routing, working through the remaining header pin nets and finishing power distribution out to the pins further from the main cluster, until there were zero unrouted nets left on the board. It was really exhausting and also ironically fun at the same time. The feeling: with every net, I was a step closer to `0` unconnected pins; is just undefinable.

With routing done, I added the ground fill: drew a filled zone across both copper layers, set the net to `GND`, and used thermal reliefs for the pad connections with a minimum spoke count of `2`, same as the guide walks through. Running DRC after that threw a handful of `Thermal relief connection to zone incomplete` errors on a few isolated pads, on the crystal, a couple of the header pins, and one of the load caps, exactly the kind of ground-pour headache the guide warns you about. I went into `Board Setup → Design Rules → Constraints` to see what my clearance and thermal relief settings actually were, and also asked Google's `AI Mode` how to fix a DRC clearance error, which laid out two general approaches:

- **Change the layout** — spread the offending traces apart with the push/shove router, manual dragging, or a full re-route.
- **Loosen the design rule constraints** — if your manufacturer can handle tighter tolerances.

I ended up re-filling the zones and adding a few extra vias onto the isolated ground islands to get everything properly connected to the pour.

Here's how the board looks after adding copper pours:

<img width="1071" height="565" alt="image" src="https://github.com/user-attachments/assets/e49d24fc-a74b-4af0-88eb-7eeb224b3ac1" />

Next was silkscreen. I searched up how to batch-convert all the `F.Fab` layer text to silkscreen, since I had reference designators and values sitting on the fab layer that needed to move, and found that KiCad's footprint text field batch update lets you filter items by layer (set to `F.Fab`), tell it to apply to functional text items, and then change the target layer to `F.Silkscreen` in one go. After that I went through and manually cleaned things up further, deleting the less useful `C#`/`R#` labels for the tiny passives and keeping the important ones, and double-checked the bottom-side GPIO labels were mirrored and oriented properly so they'd actually read correctly from that side of the board.

Then it was time for a bit of art. I grabbed the Hack Club "Orpheus" flag logo from [here](https://hackclub.com/brand), ran it through KiCad's built-in Image Converter to threshold it down to black and white, and copied it to clipboard and exported it on the `F.Silkscreen` layer. I placed that near the crystal along with a `"HackroDevX"` text label and my name, so the board has a bit of personality on it.

I ran DRC one more time to make sure everything was clean, then went to `File → Fabrication Outputs` and exported everything (gerbers, drill files, footprint position files) with KiCad `9.0.7` into a `HackroDevX_Gerber` folder, keeping a `HackroDevX-backups` folder alongside it from earlier in the day. Following the guide, I opened the CPL (`top-pos`) file in Google Sheets and renamed the headers:

- `Ref` → `Designator`
- `PosX` → `Mid X`
- `PosY` → `Mid Y`
- `Rot` → `Rotation`
- `Side` → `Layer`

Since that's what JLCPCB expects, and did the same for the BOM file, renaming `Designation` to `Comment`. I zipped the whole gerber set into a production zip and uploaded it to JLCPCB's quote page, added PCBA to the order for a batch of `5` assembled boards, and uploaded the renamed BOM and CPL files.

Going through JLCPCB's part matching, most parts auto-matched fine, the `RP2040` QFN-56, the `MCP1700x-330xxTT`, the USB-C receptacle, the crystal, and the resistors and caps. The flash memory needed a manual nudge, JLCPCB had it in stock as `W25Q16JVUXQTR` rather than the exact `W25Q16JVZPIQ TR` from my design, which the guide actually mentions can happen since they're functionally the same part with minor differences. I made sure to leave the pin headers off the assembled parts list, since those are cheap enough and easy enough to hand-solder myself instead of paying JLCPCB's per-part assembly fee for them.

Here's the JLCPCB BOM:

<img width="1365" height="716" alt="image" src="https://github.com/user-attachments/assets/34233ccb-d0f1-4d61-ad46-fea5ace3d05d" />

With the BOM fully matched, I've landed at the JLCPCB cart, everything uploaded and matched, but not checked out yet.

Here's the lapse of today's session: [HDX-LPS-3-D3](https://lapse.hackclub.com/timelapse/XPbqHUrSpcms)

**Total time spent: 6h 10m**

---

# Day 4 — 19.07.2026: Journaling & Fixing D-/D- Net Lengths

I mostly spent my time journaling days #1, #2, #3, and #4.

Day #1

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b9ea5bd4-51e1-4089-b8d9-33b83add5f64" />

Day #2

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ac897c66-ad11-4717-8b91-cbc877174f25" />

Day #3

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c8560e19-21fa-4fb1-9d32-f70ed8702798" />

**There are two imporatant things to be noted:**

1. I also fixed a major bottleneck of the project: the crazy length difference between the D+ and D- length. It was a whopping 6.5 mm+ in different and the maximum I could afford was 0.2 mm. At the time, I did not realize that it would have major drawback with the fast incoming data. Anyways, I fixed it by moving the switch a little to the right and unconnecting some nets. Then, using differential pair, I properly routed them and made sure that the difference between their length is minimal. With that ensured, I connected the things that I had moved and unrouted.

2. After the lapse [HDX-LPS-4-D4-1](https://lapse.hackclub.com/timelapse/-wHSsLC3JRmy), I started another lapse where I logged Day 3 full. But unfortunately, the second lapse failed and didn't compile. The time I took for the failed session was roughly a little over one hour. Like, 1 hour 4 minutes or something.

Here're the lapses of today's session: [HDX-LPS-4-D4-1](https://lapse.hackclub.com/timelapse/-wHSsLC3JRmy) and [HDX-LPS-4-D4-2]()

**Total time spent: 5h 15m**

---

# Day 5 — 20.07.2026: Working on the Repository

Today was all about compiling the fruits of the last few days of work and making the project public-ready. I focused entirely on documentation, visual assets, and setting up the GitHub repository.

Here is exactly what went down today:

Visual Assets: Pulled clean screenshots of the completed schematic and PCB from KiCad — the full schematic sheet, the routed board with the ground fill, the silkscreen art, and the DRC/ERC results showing zero remaining errors. These visuals document the design exactly as it was sent off for fabrication.
Documentation (README.md): Wrote the comprehensive project README.md to serve as the landing page for the repository, covering the schematic breakdown, footprint choices, layout/routing decisions, the fabrication and JLCPCB ordering process, and the BOM. I used AI solely as a second set of eyes to help structure the write-up and clean up grammar and phrasing, making sure it still accurately reflects the actual design process from the Engineering Log.
Repository Setup & Licensing: Organized the local KiCad project files into the remote GitHub repository, split into folders for the Bill of Materials and the PCBA/Gerber outputs, kept the Engineering Log, Fabrication Log, and JOURNAL alongside them, and added an open-source MIT license to protect and share the work.

I also added a section in the README where I wrote about how I used AI in this project, in the section "AI as a Research & Documentation Aid".

Here's how far I have worked on the repository:

<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/6c304f0e-0d2a-4774-aa6c-c43ff788068c" />

With this, the only things left incomplte are as follows:

- Adding images and renders.
- Completeing the Order by choosing components.

Here's the lapse of today's session: [HDX-LPS-5-D5](https://lapse.hackclub.com/timelapse/kIgZJ82Pi4lN)

**Total time spent: 5h 20m**

---

# Day 6 — 21.07.2026: Adding Images & Re-confirming JLCPCB Cart

Today was the final day of the engineering process of this project.

Yesterday, I wrote the README, journals, and everything, but I didn't add the images or even capture the renders needed for my project, out of my tiredness (and lazyness). Thus, today I added the images and renders, as well as completed the cart order by selecting all the components.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/12cce5b1-2e7d-4bdb-bf8a-478fdbdefa81" />

This is a screenshot of the order pending payment, with a cost breakdown.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39e94a04-61f3-44fb-a425-d15d3adf34f7" />

With the repository fully structured and the design phase sitting at 90%, HackroDevX is officially ready to move from an ordered PCBA to a physical, assembled board — the last 10% waiting on the boards to arrive and get soldered/tested.

Here's a screenshot of the repository itself:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d92322a7-df56-4e54-bfd9-afdfd7a26506" />

Here's the lapse of today's session: [HDX-LPS-6-D6](https://lapse.hackclub.com/timelapse/QloNJHR3ImSF)

**Total time spent: 2h 40m**

---

# Day 7 — 11.12.2026: Adding LED, WiFi/Bluetooth, and Circuit Protection to Schematic [incomplete]

On 31 July, 2026, I got this project returned for changes with this message: 

"Hey! Nice project, your journals are really detailed, and it seems like a lot of effort was put into this. I cannot approve this because this is in violation of one of the guidelines of Forge. This project needs to be unique and cannot just be a 1:1 copy of a tutorial project. You can try to implement additional features to it, such as wifi/bluetooth or add circuit protection.

Your PCB seems to have silkscreen getting clipped. This means that your silkscreen will not come out the way you might intend it to be. You should fix it by moving it or adjusting the size. Also, your PCB is really messy right now, mainly because of your ground and 3V3 traces. Try to adjust your GND plane settings so that you can avoid having ground traces. Other than that, this looks good. Reply in this thread if you have any questions or think I made a mistake."

I don't know how I overlooked the fact that this was a 1-1 copy of the guide. So, as he suggested, I decided to add both circuit protection and bluetooth/WiFi, along with an LED on the GPIO25 pin of the RP2040.

The first step was to add an LED. Here's how I added the LED:

1. Added a 470 Ω resistor and connected it to the GPIO25 pin of the RP2040.
2. Added an LED with the anode connected to the 470 Ω resistor, and the cathode connected to GND.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/c7b5fc27-234a-4547-be93-86e62abdefdd" />

Setting GPIO25 HIGH (3.3V) turns the LED on; setting it LOW (0V) turns it off.

The next step was to add the WiFi/Bluetooth module. Here's how I replaced the regulator first and then added the WiFi/Bluetooth:

1. I did a little bit of research and found ESP32-C3-MINI-1 to be the most convenient to use with RP2040. But adding this meant that I had to change the shape of my devboard. But I was fine with it and added it.
2. I started adding the connections, using [this](https://documentation.espressif.com/esp32-c3-mini-1_datasheet_en.pdf) datasheet as a reference.
3. But I soon came to know that a combined RP2040 and ESP32-C3-MINI-1 system needs at least a 500 mA to 600 mA 3.3V regulator. But the regulator that I was using was MCP1700x-330xxTT, which gives 250 mA output. So, I replaced it with AP2112K-3.3.
4. Connected the VIN to VBUS and VOUT to +3V3.
5. I read [this](https://www.diodes.com/assets/Datasheets/AP2112.pdf) datasheet to know what to do with the enable pin. To make sure the output is 3.3 V every time it is on, I connected it to VBUS.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/0a42e55d-17b5-497d-8fec-6356850ead6e" />

Next, it was time for the ESP32-C3-MINI-1.

I began by connecting the 3V3 and GND with capacitors and arranging the schematic. Initially, I connected the GPIO pins of the RP2040 with the ESP GPIOs, directly shorting them. But then, I read through [this](https://documentation.espressif.com/esp32-c3_datasheet_en.pdf#cd-pins-peri-assignment) datasheet to understand how to connect the RP2040 with the ESP32-C3-MINI-1. I found out that they use the UART protocol to communicate. This meant that I have to connect them alternatively instead of directly.

Here's how I wired the ESP-CE-MINI-1:

1. **Power & Decoupling:** Connected the `3V3` pin (pin 3) to `+3V3` along with `10 µF` (`C19`) and `100 nF` (`C20`) decoupling capacitors to stabilize the rail during Wi-Fi/BLE TX current spikes (up to ~350 mA), and tied all ground pins (`1, 2, 11, 14, 36–53`, including the thermal `EPAD`) to `GND`.
2. **Crossed UART:** Connected RP2040 `GPIO00` (UART0 TX) to ESP32-C3 `GPIO20` (`U0RXD`, pin 30), and RP2040 `GPIO01` (UART0 RX) to ESP32-C3 `GPIO21` (`U0TXD`, pin 31).
3. **Enable & Reset Delay:** Added a `10 kΩ` pull-up resistor (`R9`) to `+3V3` and a `1 µF` capacitor (`C18`) to `GND` on the `EN` pin (pin 8), along with a tactile reset button (`SW2`) to `GND` to ensure proper power-up timing (`tSTBL`).
4. **Boot Strapping Pins:** Added `10 kΩ` pull-up resistors to `+3V3` on the strapping pins—`GPIO8` (`R11`), `GPIO9` (`R10`), and `GPIO2` (`R12`, shared with `GPIO16`)—so the module reliably boots into normal SPI flash mode. I also added a boot button (`SW3`) on `GPIO9` to `GND` to allow entering Joint Download Boot mode for flashing.
5. **Extra GPIO Breakout:** Broke out remaining usable GPIOs (`GPIO03`, `GPIO04`, `GPIO05`, `GPIO10`) to headers (`J2` and `J5`) and marked unused/reserved pins (`NC`, `GPIO06`, `GPIO07`, `GPIO18`, `GPIO19`) with no-connect flags.

Final schematic by the end of the day.

<img width="1000" height="707" alt="image" src="https://github.com/user-attachments/assets/f0c6ecaf-324e-4956-852d-941d80ac4ebd" />

But I still hadn't added the circuit protection.

Here's the lapse of today's session: [HDX-LPS-7-D7](https://lapse.hackclub.com/timelapse/YzZpWIUSAsCS)

**Total time spent: 4h 10m**

---

# Day 8 — 12.12.2026: Adding Circuit Protection

I began by cleaning up the schematic from the last day first. I arranged the capacitors across +3V3 and GND from throughout the different symbols into a designated area with all the capacitors. I also realised that a new connector pins isn't necessary and would take up space. So, I removed it and utilised the remaining pins of the existing connector pins, which were connected to GND.

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/9982745d-14a4-46df-9abd-ce66ccfafef7" />

Then it was time to add the circuit protection for the devboard. I chose to add USBLC6-2SC6. The USBLC6-2SC6 is an STMicroelectronics low-capacitance ESD and transient voltage suppression (TVS) diode array in an SOT-23-6 (SOT23-6L) package. I read [this](https://www.st.com/resource/en/datasheet/cd00050750.pdf) datasheet and made the connection like this:

USB D+ went to pins 1 and 6. USB D- went to pins 3 and 4. VBUS went to pin 5, and GND went to pin 2.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/81a39fc6-e7eb-48a0-add9-8aa007d9ccd7" />

Then I also decided to add an LED for the dev board to indicate when it is powered on. So, the anode went to +3V3 through a 1 kΩ resistor, and the cathode went to GND. With this, I could make sure that the dev board is powered on.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/d4fc8076-0f3a-403a-92dc-5679282740dd" />

With the LEDs and circuit protection added, the schematic is basically complete. ERC was a success. 

Here's the lapse of today's session: [HDX-LPS-8-D8](https://lapse.hackclub.com/timelapse/78sIGIk0csEw)

**Total time spent: 1h 05m**

---

# Day 9 — 14.12.2026: Completing the Schematic & Arranging the Components on PCB

Since there were new components added, I wanted to make sure there is enough headroom for the current. I decided to replace the AP2112K regulator with the AP63203WU buck converter instead. The AP63203 is a 2A synchronous buck (step-down) DC-DC converter IC from Diodes Incorporated that steps down a 3.8V–32V input to a fixed 3.3V output. I followed [this](https://www.diodes.com/datasheet/download/AP63200-AP63201-AP63203-AP63205.pdf) datasheet for the connections.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/7afb065b-d175-4cac-87c0-95260775de06" />

This is what the schematic looks like now:

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/a58f9a7a-d6f9-4ebd-b200-f8fdfc93b6f0" />

But for readability, I also arranged the symbol blocks in a new way.

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/a3abd7c8-1ca0-4c34-ae36-8e7f038c85b4" />

Then I made two minor changes: I added the ESP_GPIO08 with a 10 kΩ resistor to +3V3, renamed the net label connected to the ESP32's GPIO2 from GPIO16 to ESP_GPIO02, and added a 10 kΩ resistor from +3V3 to RUN.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/bd92052a-9f23-4447-9511-adb4bfe61d0e" />

With this, the schematic was complete. I ran ERC and deleted the remaining problems with the flags. I also checked the schematic using ChatGPT for assurance.

<img width="3507" height="2480" alt="image" src="https://github.com/user-attachments/assets/ca695f11-6b58-433a-a628-e63f37cd23a0" />

I was then able to finally get started with footprint selection for the components.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/c714375e-87e4-44b1-8a86-7cbdb2d0b96d" />

For both the LEDs, I chose LED_SMD:LED_0603_1608Metric.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/4d779788-4ea6-4d5c-8fca-f9022a6811b6" />

For the inductor, I chose Inductor_SMD:L_Taiyo-Yuden_NR-40xx_HandSoldering.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/b4c34b9d-ce02-4c6e-a6ac-b4646c148eb3" />

For R8 to R15 I chose Resistor_SMD:R_0402_1005Metric.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/9dcff88a-6e35-4c1d-a1c3-d51666f688b1" />

For the SW2 and SW3, I chose Button_Switch_SMD:SW_Push_SPST_NO_Alps_SKRK.

Then I downloaded ESP32-C3-MINI-1_HandSoldering.kicad_mod from [here](https://cadlab.io/project/27498/main/files/kicad-libraries-main/footprints/Espressif.pretty/ESP32-C3-MINI-1_HandSoldering.kicad_mod) and imported it into KiCad. Then I chose it for the ESP32-MINI-1.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/82a3b027-6d5d-4b7d-8767-4c94b066b6b8" />

With this, I imported the changes into the PCB:

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/19faa828-c117-4f4e-8b67-3fa2dcd9ca3e" />

I made a few decisions for the PCB layout:

1. Changed board dimensions from 51.5 mm by 21 mm to 51 mm by 25 mmm.
2. Changed the PCB from 2 layers to 4 layers because of so many components.
3. I arranged the components like this:

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/7a861ae4-6203-4992-ba19-4c7cac106e6e" />

Here's the lapse of today's session: [HDX-LPS-9-D9](https://lapse.hackclub.com/timelapse/7u9qt7TL1hzu)

**Total time spent: 2h 50m**

---

# Day 10 — 15.12.2026: Comfirming Component Positions & Routing PCB

To make sure that I route and place things sensibly, I relied on [this](https://documentation.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/pcb-layout-design.html?title=ESP32-C3%20%E7%A1%AC%E4%BB%B6%E8%AE%BE%E8%AE%A1%E6%8C%87%E5%8D%97#general-principles-of-pcb-layout-for-the-chip) guide. 

It is recommended to use a four-layer PCB design:

* Layer 1 (TOP): Signal traces and components.
* Layer 2 (GND): No signal traces here to ensure a complete GND plane.
* Layer 3 (POWER): GND plane should be applied to better isolate the RF and crystal. Route power traces and a few signal traces on this layer, provided that there is a complete GND plane under the RF and crystal.
* Layer 4 (BOTTOM): Route a few signal traces here. It is not recommended to place any components on this layer.

I changed the arrangement to optimise the traces.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/6ae41476-dfbc-43c6-933e-7c646416f67d" />

Once the arrangement was mostly confirmed, I also placed the capacitors and resistors.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/d0d84766-5a62-4de0-a812-7425cdde9a4f" />

Routed everything except the grounds.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/2be1769c-c1b7-44a6-93a7-351ecddfa18b" />

Applied copper pours and cleared all errors.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/4ae9d983-9a49-4677-bb07-1f7872fb67dc" />

Here's the lapse of today's session: [HDX-LPS-10-D10](https://lapse.hackclub.com/timelapse/uYlhKCgtXfq0)

**Total time spent: 5h 00m**

---

# Day 11 — 16.12.2026: Completing Routing & Adding Components to Cart

PCB was completely routed and free from all violations. But the differential pairs varied greatly in length. So, I unrouted some capacitors and the W25Q16JVZPIQ TR and then repositioned compoents, making sure that the differential pairs do not vary in length. With this,

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/3146bab9-2fa2-4298-9d9e-eec1e1dd8a1a" />

I also fixed the position of the Silkscreen text on both sides of the PCB. I also rearranged some components so that the text isn't hidden. But there was no space for the Hack Club flag, so I had to delete it.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/f45a0f68-d747-4fbb-8ad1-456e7705c1a7" />

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/cf4965db-8de1-4712-861f-b2c5364ea46f" />

I finally had the ability to choose the components from LCSC now.

So, I exported all the files, compressed the gerbers into a ZIP, and added them to the JLCPCB cart.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/ad4383f7-5094-4291-8ff1-273b61887368" />

But when it came to component selection, I decided to hand-solder all the parts, or it would be really expensive to order it as a PCBA from JLCPCB. I uploaded the BOM and POS files and soon realised that I was going to struggle with component selection. I manually started selecting the components in the cart. But then I decided to use Device Standardization in EasyEDA Pro because it is much easier to order components from there.

<img width="1365" height="734" alt="image" src="https://github.com/user-attachments/assets/293841c9-f482-41da-8f74-4b49e4f8ca6e" />

So, one by one, I began choosing components in EasyEDA Pro. I chose 8 of the 23 different sorts:

| No. | Quantity | Comment               | Designator                                   | Footprint                                         | Value | Manufacturer Part     | Manufacturer  | Supplier Part | Supplier |
|-----|----------|-----------------------|----------------------------------------------|---------------------------------------------------|-------|-----------------------|---------------|---------------|----------|
| 1   | 3        | 1uF                   | C1,C4,C18                                    | Capacitor_SMD:C_0402_1005Metric                   | 1uF   | CL05A105KA5NQNC       | SAMSUNG(三星)   | C52923        | LCSC     |
| 2   | 13       | 100nF                 | C2,C3,C5,C6,C7,C8,C9,C10,C11,C12,C13,C20,C22 | Capacitor_SMD:C_0402_1005Metric                   | 100nF | CL05B104KO5NNNC       | SAMSUNG(三星)   | C1525         | LCSC     |
| 3   | 3        | 10uF                  | C14,C17,C23                                  | Capacitor_SMD:C_0603_1608Metric                   | 10uF  | CC0603MRX5R7BB106     | YAGEO(国巨)     | C109457       | LCSC     |
| 4   | 2        | 33pF                  | C15,C16                                      | Capacitor_SMD:C_0402_1005Metric                   | 33pF  | 0402CG330J500NT       | FH(风华)        | C1562         | LCSC     |
| 5   | 2        | 22uF                  | C19,C21                                      | Capacitor_SMD:C_0603_1608Metric                   | 22uF  | CL10A226MQ8NRNC       | SAMSUNG(三星)   | C59461        | LCSC     |
| 6   | 1        | 19-217/BHC-ZL1M2RY/3T | D1                                           | LED_SMD:LED_0603_1608Metric                       |       | 19-217/BHC-ZL1M2RY/3T | EVERLIGHT(亿光) | C72041        | LCSC     |
| 7   | 1        | KT-0603R              | D2                                           | LED_SMD:LED_0603_1608Metric                       |       | KT-0603R              | KENTO           | C2286         | LCSC     |
| 8   | 1        | TYPE-C-31-M-12        | J1                                           | Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12 |       | TYPE-C-31-M-12        | 韩国韩荣         | C165948       | LCSC     |

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/b7ad4020-5096-4aaf-8e3a-1cf8ba5355bb" />

Here's the lapse of today's session: [HDX-LPS-11-D11](https://lapse.hackclub.com/timelapse/gDpOYwnjxuou)

**Total time spent: 3h 05m**

---

# Day 12 — 22.12.2026: Assigning Rest LCSC Part Numbers

In the last session, I had assigned the LCSC part to 8 components. I did the rest today.

| No. | Quantity | Comment               | Designator                                   | Footprint                                                   | Value      | Manufacturer Part     | Manufacturer        | Supplier Part | Supplier |
|-----|----------|-----------------------|----------------------------------------------|-------------------------------------------------------------|------------|-----------------------|---------------------|---------------|----------|
| 1   | 3        | 1uF                   | C1,C4,C18                                    | Capacitor_SMD:C_0402_1005Metric                             | 1uF        | CL05A105KA5NQNC       | SAMSUNG(三星)         | C52923        | LCSC     |
| 2   | 13       | 100nF                 | C2,C3,C5,C6,C7,C8,C9,C10,C11,C12,C13,C20,C22 | Capacitor_SMD:C_0402_1005Metric                             | 100nF      | CL05B104KO5NNNC       | SAMSUNG(三星)         | C1525         | LCSC     |
| 3   | 3        | 10uF                  | C14,C17,C23                                  | Capacitor_SMD:C_0603_1608Metric                             | 10uF       | CC0603MRX5R7BB106     | YAGEO(国巨)           | C109457       | LCSC     |
| 4   | 2        | 33pF                  | C15,C16                                      | Capacitor_SMD:C_0402_1005Metric                             | 33pF       | 0402CG330J500NT       | FH(风华)              | C1562         | LCSC     |
| 5   | 2        | 22uF                  | C19,C21                                      | Capacitor_SMD:C_0603_1608Metric                             | 22uF       | CL10A226MQ8NRNC       | SAMSUNG(三星)         | C59461        | LCSC     |
| 6   | 1        | 19-217/BHC-ZL1M2RY/3T | D1                                           | LED_SMD:LED_0603_1608Metric                                 |            | 19-217/BHC-ZL1M2RY/3T | EVERLIGHT(亿光)       | C72041        | LCSC     |
| 7   | 1        | KT-0603R              | D2                                           | LED_SMD:LED_0603_1608Metric                                 |            | KT-0603R              | KENTO                 | C2286         | LCSC     |
| 8   | 1        | TYPE-C-31-M-12        | J1                                           | Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12           |            | TYPE-C-31-M-12        | 韩国韩荣               | C165948       | LCSC     |
| 9   | 2        | Conn_01x20            | J2,J3                                        | Connector_PinHeader_2.54mm:PinHeader_1x20_P2.54mm_Vertical  | Conn_01x20 |                       |                       |               |          |
| 10  | 1        | Conn_01x03            | J4                                           | Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical  | Conn_01x03 |                       |                     |               |          |
| 11  | 1        | 3.9uH                 | L1                                           | Inductor_SMD:L_Taiyo-Yuden_NR-40xx_HandSoldering            | 3.9uH      | ANR4030T3R9M          | APV(爱普微)            | C6808101      | LCSC     |
| 12  | 2        | 5.1kΩ                 | R1,R2                                        | Resistor_SMD:R_0402_1005Metric                              | 5.1kΩ      | 0402WGF5101TCE        | UNI-ROYAL(厚声)       | C25905        | LCSC     |
| 13  | 3        | 1kΩ                   | R3,R6,R13                                    | Resistor_SMD:R_0402_1005Metric                              | 1kΩ        | 0402WGF1001TCE        | UNI-ROYAL(厚声)       | C11702        | LCSC     |
| 14  | 2        | 27Ω                   | R4,R5                                        | Resistor_SMD:R_0402_1005Metric                              | 27Ω        | 0402WGF270JTCE        | UNI-ROYAL(厚声)       | C25100        | LCSC     |
| 15  | 7        | 10kΩ                  | R7,R9,R10,R11,R12,R14,R15                    | Resistor_SMD:R_0402_1005Metric                              | 10kΩ       | 0402WGF1002TCE        | UNI-ROYAL(厚声)       | C25744        | LCSC     |
| 16  | 1        | 470Ω                  | R8                                           | Resistor_SMD:R_0402_1005Metric                              | 470Ω       | 0402WGF4700TCE        | UNI-ROYAL(厚声)       | C25117        | LCSC     |
| 17  | 3        | SKRKAHE020            | SW1,SW2,SW3                                  | Button_Switch_SMD:SW_Push_SPST_NO_Alps_SKRK                 |            | SKRKAHE020            | ALPSALPINE(阿尔卑斯阿尔派) | C202388       | LCSC     |
| 18  | 1        | RP2040                | U1                                           | Package_DFN_QFN:QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm         |            | RP2040                | Raspberry Pi(树莓派)   | C2040         | LCSC     |
| 19  | 1        | AP63203WU-7           | U2                                           | Package_TO_SOT_SMD:TSOT-23-6                                |            | AP63203WU-7           | DIODES(美台)          | C780769       | LCSC     |
| 20  | 1        | W25Q16JVZPIQ          | U3                                           | Package_SON:Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm     |            | W25Q16JVZPIQ          | Winbond(华邦)         | C2456208      | LCSC     |
| 21  | 1        | ESP32-C3-MINI-1-N4    | U4                                           | ESP32-C3-MINI-1_HandSoldering:ESP32-C3-MINI-1_HandSoldering |            | ESP32-C3-MINI-1-N4    | ESPRESSIF(乐鑫)       | C2838502      | LCSC     |
| 22  | 1        | USBLC6-2SC6           | U5                                           | Package_TO_SOT_SMD:SOT-23-6                                 |            | USBLC6-2SC6           | TECH PUBLIC(台舟)     | C2827654      | LCSC     |
| 23  | 1        | 12MHz                 | Y1                                           | Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm                     | 12MHz      | X322512MSB4SI         | YXC(扬兴晶振)           | C9002         | LCSC     |

This is how the Device Standardization looks:

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/2f42a713-554e-49c2-9025-eed6aee5874d" />

This is how the PCB looks with the components:

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/4c0db751-31c2-4e5f-9929-c9c6fde45dc5" />

I added the BOM to the LCSC cart. I had to change the D1 LCSC Supplier part to C2986058. I also added [C49257](https://www.lcsc.com/product-detail/C49257.html) for J1, and [C5156618](https://www.lcsc.com/product-detail/C5156618.html) for J2 and J3.

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/bc0b5664-e93f-47ed-ae12-53bd83fc99f3" />

I chose Singapore Post for shipping because it was the cheapest option. This is how the final cart looks: 

<img width="1366" height="733" alt="image" src="https://github.com/user-attachments/assets/61a9cc16-f3ab-4435-be42-c8e69c95d4c0" />

This is the final BOM with all the parts:

| No. | Quantity | Comment               | Designator                                   | Footprint                                                   | Value  | Manufacturer Part     | Manufacturer        | Supplier Part | Supplier | LCSC Price | Category                                                         |
|-----|----------|-----------------------|----------------------------------------------|-------------------------------------------------------------|--------|-----------------------|---------------------|---------------|----------|------------|------------------------------------------------------------------|
| 1   | 3        | 1uF                   | C1,C4,C18                                    | Capacitor_SMD:C_0402_1005Metric                             | 1uF    | CL05A105KA5NQNC       | SAMSUNG(三星)         | C52923        | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 2   | 13       | 100nF                 | C2,C3,C5,C6,C7,C8,C9,C10,C11,C12,C13,C20,C22 | Capacitor_SMD:C_0402_1005Metric                             | 100nF  | CL05B104KO5NNNC       | SAMSUNG(三星)         | C1525         | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 3   | 3        | 10uF                  | C14,C17,C23                                  | Capacitor_SMD:C_0603_1608Metric                             | 10uF   | CC0603MRX5R7BB106     | YAGEO(国巨)           | C109457       | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 4   | 2        | 33pF                  | C15,C16                                      | Capacitor_SMD:C_0402_1005Metric                             | 33pF   | 0402CG330J500NT       | FH(风华)              | C1562         | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 5   | 2        | 22uF                  | C19,C21                                      | Capacitor_SMD:C_0603_1608Metric                             | 22uF   | CL10A226MQ8NRNC       | SAMSUNG(三星)         | C59461        | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 6   | 1        | 19-217/BHC-ZL1M2RY/3T | D1                                           | LED_SMD:LED_0603_1608Metric                                 |        | 19-217/BHC-ZL1M2RY/3T | EVERLIGHT(亿光)       | C72041        | LCSC     |            | Optoelectronics:LED Indication - Discrete                        |
| 7   | 1        | KT-0603R              | D2                                           | LED_SMD:LED_0603_1608Metric                                 |        | KT-0603R              | KENTO               | C2286         | LCSC     |            | Optoelectronics:LED Indication - Discrete                        |
| 8   | 1        | TYPE-C-31-M-12        | J1                                           | Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12           |        | TYPE-C-31-M-12        | 韩国韩荣                | C165948       | LCSC     |            | Connectors:USB Connectors                                        |
| 9   | 2        | 2.54-1*20             | J2,J3                                        | Connector_PinHeader_2.54mm:PinHeader_1x20_P2.54mm_Vertical  |        | 2.54-1*20             | ZHOURI(洲日)          | C5156618      | LCSC     |            | Connectors:Pin Headers                                           |
| 10  | 1        | 2.54-1*3P针            | J4                                           | Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical  |        | 2.54-1*3P针            | BOOMELE(博穆精密)       | C49257        | LCSC     |            | Connectors:Pin Headers                                           |
| 11  | 1        | 3.9uH                 | L1                                           | Inductor_SMD:L_Taiyo-Yuden_NR-40xx_HandSoldering            | 3.9uH  | ANR4030T3R9M          | APV(爱普微)            | C6808101      | LCSC     |            | Inductors, Coils, Chokes:Power Inductors                         |
| 12  | 2        | 5.1kΩ                 | R1,R2                                        | Resistor_SMD:R_0402_1005Metric                              | 5.1kΩ  | 0402WGF5101TCE        | UNI-ROYAL(厚声)       | C25905        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 13  | 3        | 1kΩ                   | R3,R6,R13                                    | Resistor_SMD:R_0402_1005Metric                              | 1kΩ    | 0402WGF1001TCE        | UNI-ROYAL(厚声)       | C11702        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 14  | 2        | 27Ω                   | R4,R5                                        | Resistor_SMD:R_0402_1005Metric                              | 27Ω    | 0402WGF270JTCE        | UNI-ROYAL(厚声)       | C25100        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 15  | 7        | 10kΩ                  | R7,R9,R10,R11,R12,R14,R15                    | Resistor_SMD:R_0402_1005Metric                              | 10kΩ   | 0402WGF1002TCE        | UNI-ROYAL(厚声)       | C25744        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 16  | 1        | 470Ω                  | R8                                           | Resistor_SMD:R_0402_1005Metric                              | 470Ω   | 0402WGF4700TCE        | UNI-ROYAL(厚声)       | C25117        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 17  | 3        | SKRKAHE020            | SW1,SW2,SW3                                  | Button_Switch_SMD:SW_Push_SPST_NO_Alps_SKRK                 |        | SKRKAHE020            | ALPSALPINE(阿尔卑斯阿尔派) | C202388       | LCSC     |            | Switches:Tactile Switches                                        |
| 18  | 1        | RP2040                | U1                                           | Package_DFN_QFN:QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm         |        | RP2040                | Raspberry Pi(树莓派)   | C2040         | LCSC     |            | Embedded Processors & Controllers:Microcontrollers (MCU/MPU/SOC) |
| 19  | 1        | AP63203WU-7           | U2                                           | Package_TO_SOT_SMD:TSOT-23-6                                |        | AP63203WU-7           | DIODES(美台)          | C780769       | LCSC     |            | Power Management (PMIC):DC-DC Converters                         |
| 20  | 1        | W25Q16JVZPIQ          | U3                                           | Package_SON:Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm     |        | W25Q16JVZPIQ          | Winbond(华邦)         | C2456208      | LCSC     |            | Memory:NOR FLASH                                                 |
| 21  | 1        | 2.4GHz                | U4                                           | ESP32-C3-MINI-1_HandSoldering:ESP32-C3-MINI-1_HandSoldering | 2.4GHz | ESP32-C3-MINI-1-H4X   | ESPRESSIF(乐鑫)       | C41349510     | LCSC     |            | IoT/Communication Modules:WiFi Modules                           |
| 22  | 1        | USBLC6-2SC6           | U5                                           | Package_TO_SOT_SMD:SOT-23-6                                 |        | USBLC6-2SC6           | TECH PUBLIC(台舟)     | C2827654      | LCSC     |            | Circuit Protection:ESD and Surge Protection (TVS/ESD)            |
| 23  | 1        | 12MHz                 | Y1                                           | Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm                     | 12MHz  | X322512MSB4SI         | YXC(扬兴晶振)           | C9002         | LCSC     |            | Crystals, Oscillators, Resonators:Crystals                       |

Started saving the full BOM, LCSC BOM, and PCB renders and started rewriting the README.md.

Here's the lapse of today's session: [HDX-LPS-12-D12](https://lapse.hackclub.com/timelapse/e7AA5IgcOl8N)

**Total time spent: 3h 30m**

---

# Day 13 — 30.12.2026: Updating the README & Submitting the Project

The README was old, and it was referenced for the older devboard, which was a direct copy of the [Custom Devboard](https://blueprint.hackclub.com/starter-projects/devboard) guide. So, after I made significant changes, I had to update the README. I started updating the README on the last day, but today I completed it.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/91322942-0a29-4961-9651-559fadcc832c" />

Alongside this, I also added the renders and JLCPCB/LCSC cart images. I pushed all local files to GitHub.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dee461b7-1f89-43d6-9fe6-68c8bd5705b3" />

I tried my best to remove any AI-generated text from the README.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fe56886d-7247-4092-b80f-1df68e65d216" />

Lastly, I submitted the project to Forge.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9b5bdd36-526b-47f5-9748-b061ee9c9f5f" />

Here's the lapse of today's session: [HDX-LPS-13-D13](https://lapse.hackclub.com/timelapse/3IBlZjetGkDp)

**Total time spent: 1h 45m**

---
