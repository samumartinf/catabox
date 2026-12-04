# Perfboard wiring & module placement

The perfboard is the motherboard. The ESP32 plugs into its female headers; the
other modules stay **remote** on short cables so they can sit where the box needs
them. Female headers are sockets, not a bus: each one must be wired on the
underside to an ESP32 pin or a power rail.

**Visual version:** [`wiring/perfboard-solder-map.svg`](wiring/perfboard-solder-map.svg)

## Header map

Use labelled female headers on the perfboard. Verify the module’s silkscreen;
the tables below use signal names, not a fixed left-to-right order.

### NFC — 4-pin

| Header pin | Connect to |
|---|---|
| VCC | 3.3 V rail |
| GND | GND rail |
| SDA | ESP32 GPIO 21 |
| SCL | ESP32 GPIO 22 |

Cable: 4 wires, 15–25 cm. Twist SDA/SCL with a GND return. Mount the PN532 flat
under the top, coil facing the lid, 2–8 mm below the plastic. No metal screws or
magnets near the coil.

### microSD — 6-pin

| Header pin | Connect to |
|---|---|
| VCC | 5 V rail (module has a regulator) |
| GND | GND rail |
| CS | ESP32 GPIO 5 |
| SCK | ESP32 GPIO 18 |
| MISO | ESP32 GPIO 19 |
| MOSI | ESP32 GPIO 23 |

Cable: 6 wires, keep under 10–15 cm. If it is unreliable, the firmware already
retries at 1 MHz and 400 kHz. Mount the module on a side wall with the card slot
aligned to a cutout.

### MAX98357A — 7-pin

This is the order on the purple MAX98357A board in the build photos. Some clones
reorder the pins — always read the silkscreen.

| Header pin | Connect to |
|---|---|
| VIN | 5 V rail (3.3 V is fine for a quiet test) |
| GND | GND rail |
| SD | 5 V (enable / left channel) or leave open if the board has a pull-up |
| GAIN | leave open (9 dB) |
| DIN | ESP32 GPIO 25 |
| BCLK | ESP32 GPIO 27 |
| LRC | ESP32 GPIO 26 |

Speaker: red to `+`, black to `−` on the amp’s screw terminal. Do not connect
either speaker wire to GND. Keep the I2S cable short (<10–15 cm) and add a
470 µF capacitor across VIN/GND.

### Buttons — 2-pin each

| Header | Pin 1 | Pin 2 |
|---|---|---|
| Pause | ESP32 GPIO 32 | GND |
| Restart | ESP32 GPIO 33 | GND |

Use 4.8 mm spade connectors on the arcade buttons, or solder wires to male
header pins so they plug into the female header.

### Power rails

Solder three bus rows on the perfboard and label them:

- **5 V** — ESP32 `5V`/`VIN`, SD VCC, amp VIN
- **3.3 V** — PN532 VCC
- **GND** — ESP32, PN532, SD, amp, buttons. Never connect the speaker to GND.

Add **470 µF** across 5 V/GND near the amp. Use 22 AWG for rails, 26–30 AWG for
signals.

## Where each module lives

| Module | Location | Why |
|---|---|---|
| ESP32 + perfboard | bottom of the box, on standoffs | service access, USB cutout |
| PN532 | under the top, flat and centred | tag range through the lid |
| microSD | inside a side wall, slot through a cutout | change the card without opening |
| MAX98357A | near the speaker (on the board or a bracket) | short speaker and I2S wires |
| Buttons | front/top panel | reachable, 30 mm holes |
| Speaker | front or bottom, behind a grille | sound out, protected |
| USB-C | back/side cutout or panel extension | charging/flashing access |

## What to solder first

1. The three power rails, and check them with a multimeter.
2. The 4-pin NFC header, 6-pin SD header, 7-pin amp header, and two 2-pin button
   headers. Wire each pin on the underside to the ESP32 pin or rail.
3. The 470 µF capacitor and a strain-relieved USB cable/panel extension.
4. Continuity-check every header against the ESP32 pin before plugging a module.
5. Test with the intended cable lengths on the bench before mounting anything.

## Cables and serviceability

- Use **male-to-female dupont** for now: male into the perfboard socket, female
  onto the module’s male header.
- For the final build, replace the dupont runs with **JST-XH** or **screw
  terminals** so a toddler cannot pull them out.
- Label every cable (NFC, SD, AMP, PAUSE, RESTART) and colour-code 5 V / 3.3 V /
  GND.
- Hot-glue or zip-tie the cables at the board and at each module; never rely on
  dupont friction for the final assembly.
- Keep the NFC cable away from the amp/speaker and the SD/SPI wires.
