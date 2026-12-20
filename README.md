# Smart TENS: closed-loop bio-adaptive stimulation

**Live dashboard → https://smart-tens.github.io** · [demo with scripted data](https://smart-tens.github.io/?demo) · [hardware test report (PDF)](docs/test-report.pdf)

A TENS (transcutaneous electrical nerve stimulation) controller that **watches the body and turns itself down when the user is uncomfortable**, instead of delivering the same pulse no matter what. Built as a Social Relevant Project (SRP, Group 08) on an ESP32, and demonstrated on an electrical **dummy load** (an LED stands in for the electrodes).

![Smart TENS dashboard](docs/dashboard.png)
<sub>The dashboard, shown here playing its scripted demo session ("Demo data" banner). With the board online it shows live readings instead.</sub>

---

## The problem

Standard TENS units are open-loop timers: they deliver a fixed pulse with no feedback from the body. If the intensity is too high or a pad comes loose, the user gets stinging or over-stimulation and has to reach for a small dial. That is hard for elderly users and people with limited movement, which makes drug-free pain relief harder to use safely at home.

## The idea

Discomfort shows up in the body before the user reaches for the dial:

- the **heart beats faster** (measured optically with PPG)
- the **skin sweats slightly** (skin conductance, GSR)

The controller learns each user's personal baseline, watches for a sustained rise above it, and **steps the stimulation down automatically**. It ignores changes caused by movement and cuts the output instantly if a pad disconnects.

## How it works

```
 MAX30102 (heart rate) ─┐
 GSR sensor (sweat)    ─┼─► ESP32 controller ─► PWM ─► transistor output stage ─► dummy load (LED)
 MPU6050 (movement)    ─┘        │    ▲                         │
                                 │    └──── current sense ◄─────┘   hardware KILL cuts the drive
                                 ├─► OLED display
                                 ├─► local web dashboard (ESP32's own Wi-Fi, 192.168.4.1)
                                 └─► phone hotspot ─► MQTT relay ─► this site (view-only)
```

1. **Calibration.** On START the controller records 20 s of the user's heart rate and skin conductance as a personal baseline. It only counts samples while the signals are valid and the user is still.
2. **Hybrid baseline.** A fixed *original* baseline plus an *adaptive* baseline that follows slow drift, but freezes during discomfort, movement or faults so a real problem is never "learned away".
3. **Discomfort detection.** GSR more than 15% or heart rate more than 12 bpm above the adaptive baseline (or twice that above the original) for 2 s → **ELEVATED**: output drops 10% every 2 s until the signals settle. Hysteresis stops it flickering between states.
4. **Motion gating.** The MPU6050 movement score above its limit → **MOTION**: readings are ignored and the output is held, so walking or shifting is not mistaken for pain.
5. **Pad fault.** The ESP32 measures the current through the load. If it collapses while output is on → **PAD FAULT**: output latched off until START. A hardware KILL button cuts the transistor drive independently of the software.
6. **Sensor error.** No finger on the PPG sensor, or GSR out of range → output paused until the signal is good.

### Safety rules

- The controller can **only lower** the output by itself. Only the user (START) raises it, and never above the intensity knob.
- Hardware cut-off works even if the code fails.
- All stimulation work is done on an **electrical dummy load**. The prototype is **not connected to a person** and is not a medical device.
- This website is **view-only**. The output can only be controlled on the device itself (its buttons or its local page).

### Controller states

| State | Meaning | Output |
|---|---|---|
| Idle / Stopped | Waiting for START | Off |
| Calibrating | Learning the personal baseline (20 s) | Off |
| Normal | Within the comfort band | At the set level |
| Elevated | Sustained rise in heart rate or skin conductance | Stepped down 10% every 2 s |
| Motion | Movement detected | Held steady |
| Sensor error | Signal missing or invalid | Paused |
| Pad fault | No current through the load | Latched off |

## Hardware

| Part | Role |
|---|---|
| ESP32 DevKit V1 | Controller, web server, Wi-Fi |
| MAX30102 | Heart rate (optical PPG), unaffected by stimulation currents |
| GSR module | Skin conductance (being fitted; a potentiometer simulates it for now) |
| MPU6050 | Movement detection |
| 1.3" OLED (SH1106) | State, heart rate, GSR, baselines, output |
| 2N2222A + LED + sense resistor | Output stage on the dummy load, with current sensing |
| Potentiometers | Intensity setting, plus simulated stress inputs for demonstrations |
| Push button | Hardware KILL (pad disconnection test) |

## Test results (20 December 2026)

Recorded on the real board, every reading logged 4 times a second. Full graphs in the [test report](docs/test-report.pdf).

| Test | Result |
|---|---|
| Calibration | Baseline learned, NORMAL after 19.8 s |
| Elevated step-down | ELEVATED 2.5 s after the simulated GSR rise; output stepped down 10% at a time, about every 2 s |
| Recovery | Back to NORMAL; output stayed reduced (never raised automatically) |
| Motion gating | Motion score 1.50 (limit 0.15); output held unchanged |
| Pad fault (KILL) | Load current collapsed; PAD FAULT, output latched off |
| Real heart rate (live) | 67–71 bpm from a fingertip; lifting the finger gave SENSOR ERROR |
| Controller self-test | 25 of 25 checks passed |

## Using the dashboard

**Install it as an app.** The dashboard is a progressive web app:

- **Android (Chrome):** open https://smart-tens.github.io, tap **⋮ → Install app** (or *Add to Home screen*). It gets its own icon and opens full screen.
- **iPhone (Safari):** tap **Share → Add to Home Screen**.
- **Laptop (Chrome / Edge):** click the install icon at the right end of the address bar.


- **Live:** https://smart-tens.github.io shows the board's readings whenever it is powered on with its phone hotspot available. Otherwise it says *Board offline*.
- **Demo:** https://smart-tens.github.io/?demo plays a scripted session, clearly marked *Demo data*, for when the board is off. It is not measured data.
- **On the device's own Wi-Fi:** join `SmartTENS-G08` and open `192.168.4.1` for the same dashboard with START / STOP / MODE controls. Works without internet.
- **Export CSV** downloads every sample of the session for analysis.

Readings reach this site through the public HiveMQ MQTT relay. They are bench sensor values only; anyone who knows the channel name can read them.

## Status

Working breadboard prototype; all four supervisor-specified scenarios (normal, elevated deviation, motion, pad disconnection) demonstrated on the dummy load.

Next: fit the GSR sensor, add START / STOP / MODE buttons, solder onto zero PCB, build the enclosure.

---

<sub>Social Relevant Project · Group 08 · dummy-load bench prototype, not a medical device.</sub>
