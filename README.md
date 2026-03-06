# ESP32-S3 Inmarsat STD-C EGC Receiver

A standalone, embedded Inmarsat SafetyNET receiver built on ESP32-S3 — no Linux, no Raspberry Pi. Receives maritime safety broadcasts (distress alerts, weather forecasts, navigational warnings, piracy reports) directly from Inmarsat geostationary satellites.

**Status: Research / Pre-prototype**

## Why This Exists

Commercial Inmarsat-C terminals cost thousands of euros and draw significant power. This project aims to build a ~€100, ~1.3W receiver that decodes SafetyNET EGC (Enhanced Group Call) broadcasts — the unencrypted public safety messages that Inmarsat broadcasts to all ships.

No one has built a standalone MCU-based Inmarsat receiver before. This would be a first.

## What SafetyNET Carries

| Category | Content |
|----------|---------|
| Distress relays | MAYDAY relays, EPIRB activation alerts, SAR search areas |
| NAVAREA warnings | Drifting containers, new wrecks, submarine cable routes |
| Weather forecasts | High-seas forecasts every 6-12h by ocean region |
| Gale/storm warnings | Wind, sea state, pressure systems |
| Piracy warnings | Attack coordinates, vessel type, weapons, outcome |
| Military exercises | Live-fire zones with coordinates and times |
| Ice patrol | Iceberg positions and drift |

Messages are plain ASCII text, ~100+ per day from a single satellite.

## Signal Parameters

| Parameter | Value |
|-----------|-------|
| Frequency | 1541.45 MHz (AOR-E) / 1537.10 MHz (IOR) |
| Modulation | DBPSK |
| Data rate | 1200 bps |
| Bandwidth | ~2.5 kHz |
| Source | Inmarsat-4 geostationary satellites |

## Architecture

```
Pushpit Antenna (RHCP patch + LNA)
         |
         | coax
         v
+---------------------------+
|   Marine Receiver PCB     |
|                           |
|   MAX2112 L-band tuner    |  <-- I2C control from ESP32
|   (925-2175 MHz)          |
|   baseband I/Q out        |
|         |                 |
|    ESP32-S3 ADC           |  <-- samples baseband @ ~48 kSps
|    DBPSK demod            |
|    STD-C decoder          |  <-- inmarsatc C++ library
|    WiFi / UART out        |  --> NATS, display, NMEA
|                           |
|   12V -> 3.3V buck        |
+---------------------------+
```

## Bill of Materials (estimated)

| Component | Role | Est. Price |
|-----------|------|-----------|
| ESP32-S3 N16R8 | MCU + DSP + WiFi | ~EUR 8 |
| MAX2112 | L-band tuner IC (925-2175 MHz, I2C) | ~EUR 10-15 |
| SPF5189Z | Low-noise amplifier at antenna (0.6 dB NF, 18 dB gain) | ~EUR 3 |
| SAW filter 1541 MHz | Band selection | ~EUR 5 |
| RHCP patch antenna | Active L-band patch for marine mount | ~EUR 15-45 |
| Buck converter, passives, PCB | Power supply, decoupling, 4-layer PCB | ~EUR 15 |
| IP67 marine enclosure | Weatherproof pushpit housing | ~EUR 10-15 |
| **Total** | | **~EUR 65-110** |

## Power Budget

| Component | Power |
|-----------|-------|
| ESP32-S3 (active, WiFi off) | ~0.26W |
| MAX2112 tuner | ~0.56W |
| LNA (SPF5189Z) | ~0.20W |
| Miscellaneous | ~0.10W |
| **Total** | **~1.3W from 12V** |

Negligible on any boat's power budget.

## Why ESP32-S3 Can Handle This

At 1200 bps DBPSK, the DSP workload is trivial:

- One symbol every ~0.83 ms
- ESP32-S3 at 240 MHz can do a 256-point FFT in ~0.11 ms
- DBPSK demod = multiply by conjugate of previous sample + threshold
- The ESP32-S3 has roughly **100x the processing power needed**

## RF Frontend: MAX2112

The MAX2112 is a direct-conversion satellite tuner IC:

- Frequency range: 925 MHz to 2175 MHz (1541 MHz is well within range)
- Direct I/Q baseband output (differential analog)
- Programmable baseband LP filter: 4-40 MHz
- I2C control interface
- Single +3.3V supply, 28-pin QFN (5x5 mm)
- Fractional-N synthesizer with integrated VCO

**Key challenge:** The minimum LP filter bandwidth of 4 MHz is much wider than the 2.5 kHz signal. Digital narrowband filtering on the ESP32 extracts the signal — there is massive processing headroom for this.

## Software Stack

Based on the [inmarsatc](https://github.com/cropinghigh/inmarsatc) C++ library (header-only, three clean stages):

1. **Demodulator** — 48 kSps complex input -> symbols
2. **Decoder** — symbols -> 640-byte frames (includes Viterbi error correction)
3. **FrameParser** — frames -> readable text messages

Uses `std::complex` and `std::vector` — both available in ESP-IDF. The library was originally based on Scytale-C, rewritten with optimizations.

## Antenna Considerations

For marine pushpit mounting:

- **Polarization**: RHCP (Right-Hand Circular) required — Inmarsat uses RHCP
- **Gain**: Active antenna with LNA at the feed is essential (signal from GEO is very weak)
- **Pointing**: AOR-E satellite at 54 deg W — roughly southwest from Northern Europe, ~20 deg elevation
- **Weatherproofing**: Commercial patches (RTL-SDR Blog, Nooelec) need marine-grade enclosure (UV-stable ABS or fiberglass radome)
- **Alternative**: 7-turn RHCP helix (~10 dBi) gives much better gain than a patch (~3.5 dBi) but is larger

## Satellite Coverage

| Satellite | Position | Frequency | Coverage |
|-----------|----------|-----------|----------|
| AOR-E (I4-F2) | 54 deg W | 1541.45 MHz | North Atlantic, North Sea, Mediterranean, W Africa |
| IOR (I4-F1) | 25 deg E | 1537.10 MHz | Indian Ocean, Middle East, East Africa |
| AOR-W (I4-F3) | 98 deg W | 1537.70 MHz | Western Atlantic, Americas |
| POR (I3-F3) | 178 deg E | 1541.45 MHz | Pacific Ocean |

## Risks and Unknowns

| Risk | Severity | Mitigation |
|------|----------|-----------|
| MAX2112 4 MHz filter vs 2.5 kHz signal (wide) | Medium | Digital narrowband filtering on ESP32 |
| MAX2112 sourcing (legacy Maxim/ADI part) | Medium | Check Mouser/DigiKey/LCSC stock |
| Weak signal from small patch (no dish) | Medium | Good LNA at antenna feed sets noise figure |
| First-of-kind integration | Low-Med | Each subsystem is proven separately |

## Alternative Approaches

- **RTL-SDR V4 via ESP32-S3 USB Host**: Avoid custom RF frontend by using an RTL-SDR dongle connected to ESP32-S3's native USB Host. Adds USB protocol complexity but eliminates analog design. ~2W total.
- **Raspberry Pi + RTL-SDR + SatDump**: The easy path — proven, documented, but ~5-7W and requires Linux. Good for validation before committing to custom hardware.

## References

### Open-Source Decoders
- [inmarsatc](https://github.com/cropinghigh/inmarsatc) — C++ header-only STD-C decoder library
- [stdcdec](https://github.com/cropinghigh/stdcdec) — CLI decoder using inmarsatc
- [SatDump](https://github.com/SatDump/SatDump) — Universal satellite decoder (supports STD-C)
- [Scytale-C](https://bitbucket.org/scytalec/scytalec/) — SDR# plugin for EGC decoding

### Hardware References
- [MAX2112 Datasheet](https://www.analog.com/en/products/max2112.html) — L-band tuner IC
- [ESP32_SDR_GPS](https://github.com/iliasam/ESP32_SDR_GPS) — ESP32 + MAX2769 GPS SDR (architecture template)
- [R820T2 Breakout](https://github.com/emeb/r820t2) — Standalone R820T2 PCB design

### Research and Guides
- [RTL-SDR Tutorial: Decoding Inmarsat STD-C EGC](https://www.rtl-sdr.com/rtl-sdr-tutorial-decoding-inmarsat-std-c-egc-messages/)
- [thebaldgeek STD-C Guide](https://thebaldgeek.github.io/stdc.html)
- [Inmarsat SafetyNET Handbook (PDF)](https://www.inmarsat.com/content/dam/inmarsat/corporate/documents/maritime/solutions-services/SafetyNET_Handbook_Edition_Six_April_2020_Final.pdf)
- [NDSS 2023: DJI DroneID](https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_f217_paper.pdf) — Related: satellite-grade signal decoding on embedded hardware

## License

MIT
