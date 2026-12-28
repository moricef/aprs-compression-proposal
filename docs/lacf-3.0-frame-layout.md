# What a LACF 3.0.0-dev.2 frame looks like (proposal, frame type 03)

This page shows the **proposed LACF 3.0.0-dev.2** ([spec 12 dev.2](../spec/12-lacf-3.0-dev.2.md), which amends [spec 12](../spec/12-lacf-3.0-dev-byte-plan.md)), frame type `3C FF 03`. It is a candidate for interoperability tests, not an adopted format. The retired 2.0.0 frame (type `02`) is described in [lacf-frame-layout.md](lacf-frame-layout.md) and [spec 11](../spec/11-native-ppm-frame-byte-plan.md). This page shows the layout once as a picture and once as tables, then follows one real packet byte by byte. dev.1 and dev.2 frames share the type byte but reject each other, because the CRC differs.

![The fields of a LACF frame, the header and V bytes, the RXT block, and a worked example of 35 bytes, and 44 bytes after one relay hop](img/lacf-3.0-frame-layout.svg)

Every byte and bit in the picture is defined, with its values and what it does, in the [byte and bit reference](lacf-3.0-byte-reference.md). A larger PNG of the same picture is [`img/lacf-3.0-frame-layout.png`](img/lacf-3.0-frame-layout.png). The bytes in the picture come from the reference code (`tools/hb3`); regenerate the picture with `python3 tools/lacf3_diagram.py > docs/img/lacf-3.0-frame-layout.svg`.

## The fields, in the order they are sent

| Field | Size | What it holds |
|---|---|---|
| Marker | 3 B | `3C FF 03`: this frame type. Firmware that does not know it ignores the frame (a 2.0.0 station never reads it). |
| Header | 1 B | Bits 7-4: number of path elements (0 to 15). Bit 3: an RXT block follows. Bit 2: reserved, 0. Bit 1: the form (1 = LACF, PPM-coded content; 0 = plain text with a CRC). Bit 0: 1 = a position block follows the path, 0 = none. So kind 0 = plain, 1 = plain with a position block, 2 = LACF, 3 = LACF with a position block. |
| Source | 5 B | The sender's callsign and SSID, packed. A name that does not fit goes as a text element. |
| Destination | 1 B | Which software sent the packet. The dev.2 trial list has two codes, 0 = `APLRG1` and 1 = `APLRT1`; 126 is invalid. Any other destination is sent as code 127 followed by an address element. |
| Path | 1 B each, or 5 B | One byte for `WIDEn-N`; 5 bytes for a callsign. An alias that breaks the APRS rule, such as `WIDE1-2`, is carried as text, letter for letter, and is never treated as a repeat request. |
| Position block | 9 B typical | Kinds 1 and 3 only: data type, latitude, longitude, table and symbol, exactly. Longer with a timestamp, course or altitude. |
| Content field | LACF: 4 B + n; plain: 3 B + the text | LACF content (kinds 2 and 3): `V` (1 B), `L` (1 B), CRC-16 (2 B), then the PPM payload (n B). Plain content (kinds 0 and 1): `V` (1 B), CRC-16 (2 B), then the text itself. The encoder uses plain content when LACF would not make the frame shorter. |
| RXT block | 4 B per hop + 1 | Added by relays only: one tuple per relay (RSSI, SNR, frequency offset, time to hop), then a mask byte. |

`V` is `c ss mmmmm`: `c` says that four capability bytes follow `V` (sent from time to time; they are role, one supported model, SF, BW, CR, transmit power and a frequency ID), `ss` are two spare bits, and `mmmmm` is the model version (the pair of PPM tables; 0 today). Whether the content is LACF or plain is in the header, not in `V`. The CRC-16 is over the bytes as sent: the prefix `3C FF 03`, the kind bits, `V`, the capability bytes, the source and destination bytes, the position block, `L` and the payload or text, but not the path or the RXT block, which relays change. A relay that does not hold the model can therefore check it.

## The worked example

The packet, as ordinary text (79 characters, 82 bytes with the 3-byte LoRa APRS prefix):

    N0CALL-9>APLRG1,WIDE1-1,WIDE2-2:!3722.40N/12158.93W>LoRa APRS iGate on the hill

As a LACF frame (35 bytes, 57% smaller for this packet, which has a long, predictable comment; the [dev.2 host tests](tests/2026-12-14/LACF_3_DEV2_en.md) measured 36.9% in total on 14,495 captured packets):

| Bytes | Field | Meaning |
|---|---|---|
| `3C FF 03` | marker | this frame type |
| `23` | header | binary `0010 0011`: 2 path elements, no RXT block, kind 3 |
| `89 59 94 A6 2C` | source | `N0CALL-9` |
| `00` | destination | code 0 = `APLRG1` |
| `09` | path element | `WIDE1-1` |
| `12` | path element | `WIDE2-2` |
| `00 01 B5 F8 16 55 EB 2F 3E` | position block | data type `!`, 37°22.40'N, table `/`, 121°58.93'W, symbol `>` |
| `00` | V | `c` = 0 (no capability bytes), `ss` = 0, model version 0 (`00000`) |
| `1B` | L | 27 characters of text follow in coded form |
| `B8 09` | CRC-16 | `0x09B8`, low byte first, over `3C FF 03`, the kind bits, V, the source and destination, the position block, `L` and the payload |
| `93 AF 55 0A 8E 18 E2 07 49 5B` | PPM payload | `LoRa APRS iGate on the hill` in 10 bytes |

A relay acts on the first path element after the last one marked used, and only if it is `WIDE1-1`, `WIDE2-1` or `WIDE2-2`. After one relay hop (44 bytes): the relay changes the front of the frame and copies everything else byte for byte.

| Bytes | What changed |
|---|---|
| `2B` | header: the RXT flag (bit 3) is now set |
| `A1 59 A3 92 E8` | path: `N0RLY-1*` (the relay's callsign, used) replaces `WIDE1-1`, so 4 bytes longer |
| `12` | path: `WIDE2-2`, unchanged |
| position block, V, L, CRC, payload | copied, not touched |
| `32 14 2D 0A` + `81` | RXT block, added at the end: the relay's tuple (50, 20, 45, 10) and the mask (bit 7 is a marker; bit 0 says path element 0 was measured), 5 bytes |

That is 35 + 4 + 5 = 44 bytes, against 83 bytes as text after the same hop (47% smaller).

These sizes are for this one packet; the dev.2 measurements are in the [host test report](tests/2026-12-14/LACF_3_DEV2_en.md).

## Credit

LACF is developed together with Fabrice Morel, F4MLV (moricef): it combines his native LoRa APRS frame and code with K6ATV's PPM compression. RXT was created by Jon, N7UV.
