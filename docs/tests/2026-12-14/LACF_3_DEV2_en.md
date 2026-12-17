# LACF 3.0.0-dev.2 host tests, 14 December 2026

These results cover the initial dev.2 implementation at `fc3749b`,
derived from PR 3 at `02bbb1c`. The tests use the existing experimental
model 0 and two direct destination codes, APLRG1 and APLRT1.

[Dev.2 specification](../../../spec/12-lacf-3.0-dev.2.md) · [French report](LACF_3_DEV2_fr.md)

## Codec comparison

All 42 Python checks pass when run with `make hb3-crosscheck`. The C and
Python implementations agree on 559 encoding cases (including 13 expected
rejections), 505 relay cases, 545 capability announcements, and 487
pass-through relay cases that check the information available locally.
Both reject all 51 invalid frames. The C decoder rejects all 537 encoded
frames in `vectors_hb3_v1.txt`. All seven dev.2 vector files regenerate
byte for byte. The C edge cases pass under AddressSanitizer and UBSan.

The C decoder recovers the original packet from all 3,000 generated
frames. It rejects all 152,476 truncated frames and all 24,000 frames
with extra bytes appended.
Of 1,243,808 single-bit flips, 58,915 change a packet that the decoder
still accepts. All of these changes affect the path, which lies outside
the end-to-end CRC. The original frames carry no RXT tuples.
All 1,792 relay cases preserve the content bytes.

## Capture replay

`python3 tools/hb3/check_capture.py` compared the bytes produced by
the two codecs and checked that decoding restored the original TNC2
packets. The text sizes include a three-byte prefix per packet. Each
line in the capture files counts once, including repeated packets.
The test adds no binary RXT tuples.

| File | Packets recovered | Direct destination | Text (bytes) | LACF (bytes) |
|---|---:|---:|---:|---:|
| ariege_heldout.txt | 8,062 / 8,062 | 6,856 | 603,602 | 403,340 |
| arizona_firmin_heldout.txt | 6,205 / 6,205 | 6,197 | 730,879 | 440,366 |
| arizona_old_heldout.txt | 228 / 228 | 200 | 24,431 | 13,797 |
| Total | 14,495 / 14,495 | 13,253 | 1,358,912 | 857,503 |

Both codecs produce identical bytes. Across these three files, LACF
reduces total frame size by 36.9%. The local captures support a
comparison of frame sizes. Airtime and performance on other stations
were outside the scope of this measurement.

A separate two-relay radio test took place on
15 December 2026. [`verify_air.py`](../../../verify_air.py) decodes the
three recorded frames and checks that each RXT tuple stays with its
path element.

Literal encoding preserves unusual path elements such as `WIDE2*2`
and elements with two asterisks. The reference relay abstains in these cases.
