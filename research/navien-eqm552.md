# Navien Mate EQM552 verification notes

The [protocol document](../protocols/navien-eqm552.md) describes the GATT path and status fields. This record separates manufacturer-app observations from independent-client results. The initial observations on 2026-12-19 and subsequent control trials cover the same previously registered dual-zone unit.

## Model verification

| Test path | Verified on hardware | Outstanding checks |
| --- | --- | --- |
| Manufacturer's app | Status during refill, left/right temperatures and setpoints, individual standby, overall power, right standby restoration, panel lock and short timer and sleep trials | Other firmware, cold start after mains removal, left standby restoration and timer expiry |
| Independent Android client | Startup, sustained status reception, power changes, individual temperature and standby changes, panel lock and short sleep, scheduled start and shutdown trials | Long runs, expiry and compatibility with other units |

**Verified** refers to direct observations on this unit. **Likely** indicates an interpretation supported by multiple observations. **Hypothesis** marks a possible explanation. **Unknown** marks a question the available tests cannot resolve.

## Connection trials

The manufacturer's app was closed during independent trials. The Android device reported no BLE bond. The manufacturer-app registration was retained. These are separate observations and do not establish the requirements for a new unit.

| Trial | Result |
| --- | --- |
| a801 notification subscription only | CCCD write succeeded. The link ended after about 5.0 s without status. |
| a801 and a802 subscriptions only | Both CCCD writes succeeded. The link ended after about 4.8 s without status. |
| Both subscriptions and startup exchange | 28 valid notifications. The link ended after about 31.8 s with supervision timeout `0x08`. |
| Same exchange with Android HIGH priority requested | 61 of 61 notifications passed length and checksum checks. The first and last were about 61.1 s apart. The client ended the link after about 65 s. |

An earlier `0x3E` failure occurred before ATT traffic and cannot test the need for startup. In two successful manufacturer-app connections, the two requests matched each other and the two responses matched each other. The role of the repeated five-byte request field remains **unknown**. Session initialization is **likely**. Device identification, registration and authentication have not been distinguished.

### Link parameters

| Independent trial | Interval before the later update | Interval after update | Peripheral latency | Supervision timeout |
| --- | ---: | ---: | ---: | ---: |
| Without a HIGH request | 43.75 ms | 12.5 ms | 0 → 4 | 5000 → 150 ms |
| With a HIGH request | 15 ms | 12.5 ms | 0 → 4 | 5000 → 150 ms |

In the HIGH trial, the interval first moved from 45 ms to 7.5 ms and then to 15 ms. Both trials accepted the peripheral's update at about 31 s. In the first trial the timeout followed the update by about 151 ms. The second trial continued under the same final parameters. A benefit from the earlier interval is a **hypothesis**. One trial per condition cannot establish causation or long-term reliability.

## Status and display comparisons

| Observation | Evidence | Interpretation |
| --- | --- | --- |
| Water refill | 181 valid frames. B04 progressed through `30`, `32` and `33`. B02 stayed at `05` through the intermediate value and then became `01`. B03 stayed at `02` while powered on. | Low and sufficient water verified. Refilling is likely for `32`. Exact gauge bars and the meaning of `31` are unknown. |
| Current temperatures | All 31 time-matched samples agreed with the app. The right display changed from 25 to 24 °C while the left stayed at 25 °C. | B07 left and B08 right verified in normal operation. |
| Setpoints | The app displayed left/right 30/30 → 29/30 → 30/30 → 30/29 → 30/30 °C. Only B10 followed the left changes and only B11 followed the right changes. | Both directions verified. B06 and current temperatures also varied over time. |
| Individual standby | With both targets at 28 °C, right standby changed B05 from `02` to `03`, left standby to `04`. Each restoration returned B05 to `02`. B09 stayed at `23`. | Standby and the stored targets are separate. Standby does not measure heater activity. |

The operator dismissed the app warning manually. Its disappearance cannot timestamp recovery. B10 = `02` during the warning is an error-code **hypothesis**. It does not establish a general error decoder.

## Manufacturer-app power transitions

Two sessions started with sufficient water, both zones configured for 28 °C and neither in standby. Times are relative to the manufacturer's a802 write request. All 122 status frames in session 1 and 132 in session 2 passed the checksum check.

| Session | Requested change | ATT write response | First a801 showing change | Status B02/B03 |
| --- | --- | ---: | ---: | --- |
| 1 | ON | 29.4 ms | 600.0 ms | `01 02` |
| 1 | OFF | 54.9 ms | 468.2 ms | `06 00` |
| 2 | ON | 20.2 ms | 230.5 ms | `01 02` |
| 2 | OFF | 34.4 ms | 572.3 ms | `06 00` |

All four writes passed the same checksum test as status. In the two OFF cases, the preceding status arrived about 532 ms and 428 ms before the write. B06 changed between those trials and the corresponding command byte followed it. The observations do not establish a safe write template or a guaranteed response deadline.

## Standby across an OFF/ON cycle

This separate trial compared the app display with received status. It did not capture the command payloads. OFF refers to the appliance's power setting with mains power still available.

| Stage | Left display | Right display | B05 | B10/B11 |
| --- | --- | --- | --- | --- |
| Neither zone in standby | 29 °C | 28 °C | `02` | `1D 1C` |
| Right standby | 29 °C | Standby | `03` | `1D 1C` |
| Overall OFF | — | — | `00` | `00 00` |
| Overall ON again | 29 °C | Standby | `03` | `1D 1C` |

All 187 status frames in the trial passed checksum validation. Starting with the first ON notification after restart, all 25 ON frames retained right standby and both numeric targets. The app showed the same standby state. The trial ended with overall power OFF.

## Follow-up control trials

- **Later Android release build.** Two connections ended with controller timeout 0x08 at 31.205 and 31.195 seconds despite HIGH priority requests. In both, the interval remained at 12.5 ms, latency changed from 0 to 4 and supervision timeout from 5000 to 150 ms. The disconnect followed 161 and 158 ms later. A third link stayed connected for at least 87 seconds with the same final parameters and the phone reported near the mat. Another GATT client was registered during all three sessions. Distance and radio conditions were not controlled. Causation remains unknown.
- **Verified on one unit.** The independent diagnostic client switched power off and on in separate supervised runs. The operator confirmed the physical transitions. All eight zone changes succeeded in one connection. Each side went from 28 to 29 °C and back, then entered and left standby in a separate pair of steps. The opposite side stayed at 28 °C. GATT callbacks arrived in 19–75 ms, the first matching status in 80–940 ms and the second in 1,072–1,939 ms. These are observed delays on this unit.
- **Panel lock.** The manufacturer app locked and unlocked the panel once while OFF and again while ON. The independent release client also confirmed lock and unlock during normal operation.
- **Release client.** The operator changed each setpoint between 29 and 30 °C, put each zone in standby separately and restored it to 28 °C. Both zones in standby together remain unverified over BLE.

## Timer verification

The operator cancelled each timer or stopped sleep before expiry. Offline comparison reproduced all 20 bytes of each of the four manufacturer-app writes for shutdown registration, shutdown cancellation, sleep start and sleep stop. The [write fields](../protocols/navien-eqm552.md#timer-and-sleep-writes) describe the encoder. The offline column refers to **synthetic tests**, which cannot establish what the hardware accepts.

| Function | Manufacturer app on one mat | Independent client on the same mat | Offline coverage |
| --- | --- | --- | --- |
| Scheduled start | 3 and 12 hours at 30 °C. The encoder matched all four recorded registration and cancellation writes. | The release client registered and cancelled a 3-hour start at 30 °C. The operator confirmed immediate ON, switched the mat off and verified no reservation remained. | Every integer delay from 3 to 12 hours. Delays of 4–11 hours have only synthetic coverage. |
| Scheduled shutdown | Registered and cancelled 4 hours. Ordinary operation resumed. | Development and release clients registered and cancelled 4 hours. | Every integer delay from 3 to 12 hours. Only 4 hours was exercised on hardware. |
| Sleep | Started with left 5 hours and right 6 hours at 30/30 °C. Stopping restored ordinary operation at 30/30 °C. | Development and release clients confirmed start and stop with the same durations. | All 36 left/right combinations from 5 to 10 hours per side. |

### Power after cancelling a scheduled start

In the manufacturer app's 3-hour trial, the mat was OFF and the scheduled start was still present just before cancellation. The app sent a write carrying the ON flag **58 ms** after the operator lifted their finger from the cancellation dialog. The next observed running state showed **28/28 °C**, although the reservation specified **30 °C**. No separate app power tap appeared between those events. The operator also reported immediate ON after cancelling the 12-hour reservation.

The traces do not establish the manufacturer's intent or identify a software or firmware defect. A cancellation that reliably leaves the mat OFF remains unverified. The trials did not establish countdown behavior, actual timer expiry or the overnight temperature curve.

## Open questions and publication scope

- Verify left standby restoration after an overall OFF/ON cycle and whether behavior differs by firmware. Sensor freshness during standby, B06, B09 and the remaining mode fields are unresolved.
- Verify interactions between lock, scheduling, sleep and warnings before extending control to other states. An ambiguous state, invalid frame or lost connection must stop the trial. Never infer success from an ATT response or automatically repeat an uncertain command.
- For future observations, record the date, model, evidence source, starting state, sample count and remaining uncertainty. Keep separate trials distinct when comparing firmware or clients.
- Evidence comes from local, device-filtered ATT observations, app status logs, display comparisons and independent-client measurements. The public record omits addresses, unit identifiers, registration material, startup payloads, validation values and raw logs. The only complete frame in the [protocol document](../protocols/navien-eqm552.md#synthetic-decoder-example) is synthetic.
