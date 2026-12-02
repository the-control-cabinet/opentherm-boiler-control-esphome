# OpenTherm Boiler Control with ESPHome: Modulating, PID-Trimmed Flow Temperature Alongside Two Evohome Controllers
**Moving a system boiler from on/off switching to modulating flow-temperature control over OpenTherm, the way a BMS controls a plant room: a dedicated controller drives the boiler with a weather-compensated, PID-trimmed setpoint, while zone control (two Honeywell Evohome systems) becomes an input. The design works around Evohome's one-controller-per-boiler OpenTherm limit, keeps a hard-wired fall-back to the existing BDR91 control, and is set out as a commissioning plan with tests, metrics and use cases.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-boiler%20control%20%2B%20PID-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Today:** four Evohome BDR91 relays switch the boiler on and off at a fixed flow temperature set on its dial (65 °C since 28 Nov, from the plant monitoring).
> - **The plan:** a DIYLESS OpenTherm master shield on a dedicated ESP8266 node becomes the boiler's **only controller**. Its flow setpoint comes from **weather compensation + a PID trim** driven by zone demand, with **DHW priority**, **anti-cycling** and **safe fall-backs**.
> - **Evohome stays** for room and zone control. Its demand is read three ways: **hard-wired** (opto inputs on every BDR91), **RAMSES-II** radio (per-zone heat demand) and the **cloud** (back-up).
> - **An interlocked changeover** switches the boiler between OpenTherm control and the original BDR91 switched lives, so the house is never left without heating.
>
> **Status:** design. The node hardware is in hand and the shield orientation is proven (soldering pending); boiler connection, firmware and tuning are still to come. Docs 08-10 are templates for the results.

**Portfolio position:** Automation level · plant control strategy. Step **E** of the delivery sequence: after the [supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer), [optimum start/stop](https://github.com/the-control-cabinet/optimum-start-stop-supervisory) and the [PID rig exercise](https://github.com/the-control-cabinet/pid-anti-hunt-control-rig). Built on: [Heating plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) (opto demand inputs, flow/return, boiler state) · [Evohome & RAMSES-II](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) (zone demand)

---

## Design inputs from measurement (Nov 2026)

The plant has now been measured (step A). What the data showed, and what it changes in this design:

| Measured | Source | Design consequence |
|---|---|---|
| The boiler has **no anti-cycle setting**, a **6.1 kW minimum**, and cuts out at 72-73 °C then waits a fixed 86-120 s before relighting | [Plant doc 16](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md) | Minimum on and off times are the controller's job, in software; modulate down well before the cut-out |
| The upstairs radiator BDR91 is bound as the **boiler relay**; the underfloor BDR91 is a zone valve giving **48 s pulses** with no minimum on time | [Evohome B12](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B12-hub-settings-and-change-log.md), [plant doc 16 §12](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md#12-short-cycling-23-26-nov-where-the-short-burns-come-from) | Decide firing from **zone demand** (RAMSES-II), not from relay pulses; apply a minimum on time to underfloor calls |
| Evohome's zone-to-relay curve is steep and follows the **highest** zone (zones at ~60 % → relay ~23 %) | [Evohome B8 §8](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B8-ufh-demand-decoding.md) | Trim the flow setpoint from the zone demands directly |
| **~225 L of system water against the boiler's 8 L vessel**: enough for ~65 °C flow (needs ~10 L), short at 80 °C (needs ~14 L) | [Plant doc 22](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/22-system-volume-and-expansion.md) | **Cap the weather-compensated flow at 65 °C** until a larger vessel is fitted |
| Pump minimum speed P1 (100 %): one burn per radiator call; flow 65 °C kept; condensing share 55 → ~67 % | [Plant doc 16 §13](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/16-boiler-states-short-cycling-and-v3.md#13-verdicts-27-29-nov-pump-at-100--kept-flow-at-65-c-kept) | Keep P1; this is the "before" state for M&V |
| Gas ~11.9 kWh per degree-day + 20 kWh/day; starts per degree-day 3.6-3.8 | [Plant doc 20](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/20-gas-use-vs-weather-and-condensing.md) | The M&V baseline the OpenTherm stage is judged against |
| **No automatic bypass** (the boiler manual requires one with TRVs everywhere); a towel rail is left open meanwhile | [Evohome A6](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/A6-pump-overrun-and-bypass.md) | Bypass fitted before OpenTherm commissioning (low-load modulation needs the flow path) |

## Architecture

```mermaid
flowchart LR
    subgraph EVO["Two Evohome systems (zone control, unchanged)"]
        Z1["Upper floors: HR92s + BDR91s"]
        Z2["Ground floor: HCC80R UFH + BDR91s"]
    end
    EVO -->|"BDR91 contacts<br/>(hard-wired)"| OPTO["Opto inputs<br/>(plant monitoring board)"]
    EVO -.->|"RAMSES-II radio<br/>zone heat demand"| HA["Home Assistant"]
    EVO -.->|"cloud (back-up)"| HA
    OPTO --> HA
    OUT["Outdoor temperature"] --> HA
    HA -->|"demand, outdoor temp,<br/>tuning parameters"| NODE["esp8266-opentherm<br/>D1 mini + DIYLESS shield<br/>WC + PID + interlocks"]
    NODE <-->|"OpenTherm"| CO{"Changeover<br/>(interlocked)"}
    CO <--> BOIL["Ideal Logic+ System S30"]
    EVO -.->|"BDR91 switched lives<br/>(fall-back mode only)"| CO
```

## Documents

| Doc | Contents | Status |
|---|---|---|
| [01 Why OpenTherm, and the constraints](docs/01-why-and-constraints.md) | On/off vs modulation; the one-controller limit; why HA is the master | Design |
| [02 Hardware: node build](docs/02-hardware-node.md) | DIYLESS shield + D1 mini, orientation proof, soldering, enclosure | Orientation proven · soldering pending |
| [03 Boiler side: Ideal Logic+ S30](docs/03-boiler-connection.md) | OpenTherm terminals, the link, safety, connection steps | Design (verify on site) |
| [04 Firmware and Home Assistant](docs/04-firmware-and-ha.md) | Node YAML, entities, what the boiler reports | Design |
| [05 Evohome integration](docs/05-evohome-integration.md) | Demand from opto, RAMSES-II and cloud; Evohome settings | Design |
| [06 BDR91s and the changeover](docs/06-bdr91-and-changeover.md) | What happens to the switched lives; interlock; fail-safe | Design |
| [07 Control strategy](docs/07-control-strategy.md) | Weather compensation, PID trim, DHW priority, anti-cycling | Design |
| [08 PID tuning](docs/08-pid-tuning.md) | Method, step tests, parameter log | Template |
| [09 Commissioning and tests](docs/09-commissioning-tests.md) | Test plan with pass criteria | Template |
| [10 Outcomes and use cases](docs/10-outcomes-and-use-cases.md) | Metrics before/after; scenarios; constraints | Template |

## Delivery sequence

| Step | What | Repo |
|---|---|---|
| **A** | Plant monitoring install + on/off **baseline** (2-4 weeks) | [Heating plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) |
| **B** | **Supervisory layer:** HA + Node-RED platform, command authority, fail-safe patterns | [Supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer) |
| **C** | **Optimum start/stop** on today's on/off control (first function on B) | [Optimum start/stop](https://github.com/the-control-cabinet/optimum-start-stop-supervisory) |
| **D** *(in parallel with A-C)* | **PID rig exercise** (+ interlocks), and the OpenTherm node **bench test** | [PID rig](https://github.com/the-control-cabinet/pid-anti-hunt-control-rig) |
| **E** | **OpenTherm on the boiler:** read-only → weather comp → PID trim → preheat boost linked to C | [OpenTherm control](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome) |
| **F** | Before/after report: baseline → C → E | [Energy dashboard](https://github.com/the-control-cabinet/home-energy-dashboard) |

## Roadmap
- [x] Design and decision record
- [x] Node hardware: D1 mini + DIYLESS shield orientation proven from the PCB tracks
- [ ] Solder the shield to the D1 mini (after a solo flash test of the D1 mini)
- [ ] Bench test: node online, OpenTherm library running, no boiler connected (step D, in parallel)
- [ ] Monitoring baseline (on/off control) captured for comparison (A)
- [ ] Supervisory layer (B) and optimum start/stop (C) live; PID method proven on the rig (D)
- [ ] Boiler connection + changeover relays; first OpenTherm read-only session
- [ ] Control live: weather compensation only, then PID trim
- [ ] Tuning, commissioning tests, before/after report

## Skills demonstrated (as built)

| Skill | Evidence |
|---|---|
| Control strategy design | Weather compensation + PID trim + DHW priority + anti-cycling |
| Integration under constraints | Two zone controllers, one boiler; multiple demand paths |
| Fail-safe design | Interlocked changeover, safe defaults, stale-input handling |
| Protocol | OpenTherm master implementation |
| Commissioning | Test plan with pass criteria; tuning log; before/after metrics |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet). MIT Licence.*
