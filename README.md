# grgaGrow — soil monitoring, from probe to screen

Engineering notes for grgaGrow, a soil-monitoring system in my lawn in
Brussels. This repository shows how the system is built and how I checked
it. The application source stays in a private repository.

[Live readings and project page](https://gordangrgic.com/projects/grgagrow/)

> **Status, checked 12 December 2026:** both probes have been in the lawn
> since 24 November 2026 and report every 10 minutes. The readings are
> **not yet validated**: moisture is uncalibrated and pH is treated as
> unreliable.

<img src="images/controller-enclosure.webp" width="860" alt="Controller enclosure: 12 V supply, ESP32-S3 RS485 board, pressure vent and SHT31 sensor">

<sub>Controller enclosure I built and wired: 12 V supply and distribution, pressure-equalization vent, SHT31 next to the ESP32-S3.</sub>

## 1. Problem

I wanted to know when the lawn actually needs water, instead of guessing
from the weather. That needs soil measurements I can trust, and a way to
see when a value is old, missing or doubtful.

## 2. Hardware

| Part | Role |
| --- | --- |
| ESP32-S3-RS485-CAN controller | Polls the probes, uploads over Wi-Fi |
| Probe 1 (TH), RS485 | Soil moisture and temperature, Modbus address 03 |
| Probe 2 (THP), RS485 | Soil moisture, temperature and pH, Modbus address 02 |
| SHT31 (I²C) | Air temperature and humidity inside the controller enclosure |
| 12 V DC supply | Controller and both probes |

Both probes share one RS485 / Modbus RTU bus (A/B pair plus separate
supply conductors). Termination, cable route and enclosure sealing are
listed as checks, not assumptions.

<img src="images/probe-depth.png" width="560" alt="Probe installation depth">

## 3. System architecture

1. The controller reads each probe in turn on the shared bus.
2. Samples keep their original measurement time and a quality label.
3. Upload over HTTPS with a revocable, ingest-only device key.
4. The cloud stores the sample first, then acknowledges it.
5. The controller removes only acknowledged samples; a lost
   acknowledgement means retry, not loss.
6. The web app shows the owner view; a public view shows only what I
   choose to share.

Measurement time and receipt time stay separate, so a late backlog never
looks like a fresh reading.

## 4. My contribution

- Defined what the system must measure and how uncertainty is shown.
- Built and wired the hardware and installed the probes.
- Ran and judged the bench tests and the field checks.
- Directed the software and firmware work. AI coding assistants
  generated a substantial part of the code; I set requirements and
  verified the behaviour.

## 5. Testing and verification

Bench, indoors, probes in air (21–23 November 2026):

- Firmware runs on the 12 V supply without USB.
- Both probes answer at their own Modbus addresses; the address persisted
  after a power cycle.
- Uploads acknowledged by the cloud, nothing left pending.
- Firmware updates over Wi-Fi worked end to end across three releases.
- Readings in air looked like air (moisture about 0.6 %, 23.6 °C), which
  confirms the path, not soil accuracy.

Field, from 24 November 2026:

- First soil readings recorded on the installation day.
- A jar test with slightly moist soil read about 20 % moisture.
- After rain on 29 November, the TH probe settled near 38 %, a first
  estimate of field capacity still to be confirmed.

## 6. Problems and solutions

| Problem | What I did |
| --- | --- |
| Both probes came with the same Modbus address | Moved TH to 03, kept THP at 02, verified each separately before sharing the bus |
| Probes answer 0 / 0 for the first seconds after power-on | Firmware withholds values until about 30 s after power-on |
| pH needs a 5-minute warm-up | Warm-up applied only after a real power loss, not after a software restart |
| A probe can stop answering at its address | Read-only bus scan finds it again |
| One firmware update reported a failed manifest check | The hourly retry and later releases worked; cause recorded as not found |
| Wi-Fi gaps of 1–2 hours outdoors | Moved the extender; signal now about −69 dBm, still monitored |
| pH stuck at its floor or swinging per hour | Marked unreliable instead of hiding it; no watering decision uses it |

## 7. Limitations

- Moisture is not calibrated; dry, target and wet thresholds are not set.
- pH is not trustworthy with the current probe.
- No automatic rollback of a broken firmware update yet.
- Long-term outdoor reliability of power, Wi-Fi and enclosure is open.
- No valve or pump is connected; watering stays manual.

## 8. Demo and photographs

- [Public live view and project page](https://gordangrgic.com/projects/grgagrow/)

<img src="images/probe-in-lawn.webp" width="420" alt="RS485 soil probe being installed in the lawn"> <img src="images/public-live.jpg" width="420" alt="Public live view of grgaGrow readings">

<sub>A probe going into the lawn · the public live view</sub>
