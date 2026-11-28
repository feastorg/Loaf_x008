# Loaf x008

The first-generation (G1, BREAD v1) Loaf: an 8-slot backplane for BREAD Slices, with its own Arduino Nano as the bus controller. It is archived. In G3 it is superseded by [Loaf_x004](https://github.com/feastorg/Loaf_x004), the chainable 4-slot backplane, with a Raspberry Pi or another SBC driving the bus.

This repository imports the board from OSF ([osf.io/x4yqj](https://osf.io/x4yqj/), "BREAD LOAF_x08", part of the [BREAD project](https://osf.io/u2h4g/)), unchanged and with its OSF history.

## The board

- 8 Slice slots, each a vertical 1x10 header (KiCad `PinHeader_1x10_P2.54mm_Vertical`) carrying the BREAD bus: GND, +12V, SCL, SDA, GND, E_STOP, INT, SYNC, +12V, GND. bread-infra's `spec/slice/slice-interface-1.md` describes the bus.
- An Arduino Nano on the board as the bus controller.
- A 2-pin 5.00 mm terminal for the 12 V supply, and a 3-pin I²C header.
- 275 × 200 mm, 2 layers, four M3 mounting holes.

The design files are KiCad 6 (`hardware/`), as published. Later KiCad versions open them and offer to upgrade them.

## Release

`g1-r1` is the fabricated revision: the board as uploaded to OSF on 2023-07-24, with its Gerbers in `hardware/gerbers/` and the silkscreen "Loaf Backplane / LOAF / R0 2022".

## History

The git history is OSF's: one commit per upload session to node x4yqj, dated to that session.

| Date | What was uploaded |
|---|---|
| 2022-06-17 | First schematic, PCB and BOM |
| 2022-06-27 | PCB and project revisions |
| 2022-06-29 | PCB, project and schematic revisions |
| 2022-06-30 | PCB revision |
| 2022-08-09 | PCB with a microSD socket and two 1x06 headers (silkscreen "2022"), BOM, schematic, and the firmware |
| 2023-01-10 | Enclosure parts (`mechanical/`) |
| 2023-07-24 | The released board: microSD socket and 1x06 headers removed, silkscreen "R0 2022". Gerbers, the schematic PDF, and revised enclosure tops |

Every revision before 2023-07-24 carries a microSD socket. `firmware/LOAF.ino` dates from the 2022-08-09 upload. It requests one temperature from a THRM Slice at I²C address 8 and logs it to a microSD card. Its CSV header names four temperatures, but `temp2` to `temp4` are never read.

**Do not flash `LOAF.ino` onto this board as published.** It uses D4 as the SD card's chip select (`#define chipSelect 4`), but D4 is the board's SYNC net on every revision. From the 2022-06-29 upload on, including the released board, SYNC goes to pin 8 of all eight slots, so the sketch drives the bus SYNC line. On the 2022-06-17 and 2022-06-27 boards, slot pins 7 and 8 are not connected. The SD socket's chip select is on D8 instead:
- 2022-06-17 to 2022-06-30: D8 goes straight to the socket.
- 2022-08-09: D8 reaches the socket only through whatever is fitted across the two 1x06 headers.
- The released board has no SD socket.

`SD.begin` drives the chip-select pin as an output. The sketch therefore drives D4 and never drives the card's chip select, which is left floating on D8. If `SD.begin` fails, the sketch halts with D4 still driven.

## Papers

- Oberloier, Whisman, Hafting, Pearce. Open source framework for a Broadly Expandable and Reconfigurable data acquisition and automation device (BREAD). *HardwareX* 15 (2023) e00467. [doi:10.1016/j.ohx.2023.e00467](https://doi.org/10.1016/j.ohx.2023.e00467). It describes LOAF_x08 as BREAD's Loaf, with a TIG metal-printer monitoring example.
- Shane Oberloier. *Open-Source TIG-Based Metal 3D-Printing*. PhD dissertation, Michigan Technological University, 2021. [doi:10.37099/mtu.dc.etdr/1301](https://doi.org/10.37099/mtu.dc.etdr/1301). It describes an earlier design under the same name, LOAF_X08: a Nano with a P82B96 I²C redriver, an NLSX5014 level translator, a DS1307 RTC, microSD and two RJ45 jacks for chaining. It also describes using that design with LVAI and THRM Slices to monitor TIG printing. None of the revisions here has the RTC or RJ45.

## Credits

OSF lists these contributors to the LOAF_x08 component: Finn Hafting, Nicholas Whisman, Joshua M. Pearce, Shane Oberloier, Etienne Michels, Lewis Klug, Cameron Brooks, Suvi Candra and David Hoffman.

## License

GPL-3.0, as the files are licensed on OSF. See [LICENSE](LICENSE).
