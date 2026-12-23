# Navien Mate EQM552 verification notes

The [protocol document](../protocols/navien-eqm552.md) describes the GATT path and status fields. This record separates manufacturer-app observations from independent-client results. The original observations on 2026-12-19, control trials and 2026-12-23 registration and timing checks cover the same dual-zone unit. The mat had previously been registered in the manufacturer's app.

## Model verification

| Test path | Verified on hardware | Outstanding checks |
| --- | --- | --- |
| Manufacturer's app | Status during refill, left/right temperatures and setpoints, individual standby, overall power, right standby restoration, panel lock and short timer and sleep trials | Other firmware, cold start after mains removal, left standby restoration and timer expiry |
| Independent Android client | Startup, sustained status reception, power changes, individual temperature and standby changes, panel lock and short sleep, scheduled start and shutdown trials | Long runs, expiry and compatibility with other units |
| BluePanel v0.2.3 development trials | Fileless registration and reconnect after process restart on a Galaxy Z Flip3. The operator also reported a successful reconnect on that phone after registering the same mat on a Galaxy S22 Ultra. | Factory-new mat, other units, registration slot limits and repeated registration across phones |

**Verified** refers to direct observations on this unit. **Likely** indicates an interpretation supported by multiple observations. **Hypothesis** marks a possible explanation. **Unknown** marks a question the available tests cannot resolve.

## Registration and reconnection

During registration with the manufacturer's app on the Flip3, six consecutive bytes from the mat's a802 reply matched the corresponding field of the app's next request. The [exchange sequence](../protocols/navien-eqm552.md#registration-and-reconnect-exchanges) documents the offsets. This observation does not establish how the mat generates the field, whether it authenticates the phone or how many registrations it can retain.

| Evidence | Result | Limit |
| --- | --- | --- |
| Galaxy Z Flip3, separate R8-optimized test app | Starting with an empty list and no imported file, the client discovered the mat, registered in panel registration mode and displayed status. After the operator switched the mat off, it reported OFF, sufficient water and 24/24 °C. After process restart, reconnection showed OFF, sufficient water and 25/24 °C. | These were current temperature readings. OFF does not reveal the saved heating targets. |
| Same reconnect session | Link parameters changed around 31 s. Android reported status `0x08` at 50.112 s. The operator then reconnected and turned the mat on manually. The app showed ON and targets of 30/30 °C. | Startup succeeded before the timeout. The subsequent ON was a separate user action. |
| Galaxy S22 Ultra, saved connection information | An ordinary connection received a registration-shaped reply with a different field. The client stopped. The operator later reported that the Flip3 still connected after a new S22 registration. | The reply alone cannot identify the panel mode. One successful reconnect does not prove that another registration always preserves older records. |

**Client policy and automated tests.** A normal disconnect keeps the saved record. Explicit re-registration keeps it until the replacement passes the second exchange and fresh status checks. Deleting the mat in the final v0.2.3 flow removes that mat's local connection information. Restoring the card restores its name and list entry only. Adding it again requires explicit registration. The final delete and re-add path was covered by automated tests only. The client retains support for previously imported signed records. An in-place upgrade with such a record remains unverified.

## Connection trials

The manufacturer's app was closed during the initial independent trials. The Android device reported no BLE bond. The manufacturer-app registration was retained. These are separate observations and do not establish the requirements for a new unit.

| Trial | Result |
| --- | --- |
| a801 notification subscription only | CCCD write succeeded. The link ended after about 5.0 s without status. |
| a801 and a802 subscriptions only | Both CCCD writes succeeded. The link ended after about 4.8 s without status. |
| Both subscriptions and startup exchange | 28 valid notifications. The link ended after about 31.8 s with supervision timeout `0x08`. |
| Same exchange with Android HIGH priority requested | 61 of 61 notifications passed length and checksum checks. The first and last were about 61.1 s apart. The client ended the link after about 65 s. |

An earlier `0x3E` failure occurred before ATT traffic and cannot test the need for startup. In two successful manufacturer-app connections, the two requests matched each other and the two responses matched each other. The [later registration comparison](#registration-and-reconnection) explains where the repeated request field came from. Its security role remains **unknown**.

### Link parameters

| Independent trial | Interval before the later update | Interval after update | Peripheral latency | Supervision timeout |
| --- | ---: | ---: | ---: | ---: |
| Without a HIGH request | 43.75 ms | 12.5 ms | 0 → 4 | 5000 → 150 ms |
| With a HIGH request | 15 ms | 12.5 ms | 0 → 4 | 5000 → 150 ms |

In the HIGH trial, the interval first moved from 45 ms to 7.5 ms and then to 15 ms. Both trials accepted the peripheral's update at about 31 s. In the first trial the timeout followed the update by about 151 ms. The second trial continued under the same final parameters. A benefit from the earlier interval is a **hypothesis**. One trial per condition cannot establish causation or long-term reliability.

### Priority and link duration on 2026-12-23

The independent diagnostic runs used the same saved connection data. The first pair compared requesting HIGH with omitting it. The second pair compared timing and request count. Each row is a separate run.

| Client and priority request | Link duration | Valid a801 reports | End of observation |
| --- | ---: | ---: | --- |
| Diagnostic, no HIGH | 31.471 s | 27 | Timeout `0x08` |
| Diagnostic, HIGH at connection | 31.210 s | 29 | Timeout `0x08` |
| Diagnostic, HIGH once at connection in the later pair | 187.351 s | 180 | Planned stop |
| Diagnostic, HIGH twice during subscription | 187.659 s | 180 | Planned stop |
| Manufacturer app, registration through status display | 263.598 s | 256 | Phone requested disconnect, local termination `0x16` |

All four diagnostic links switched to a 12.5 ms interval, latency 4 and 150 ms supervision timeout near 31 s. The first pair timed out about 148 ms after the controller update. Both later links continued for over three minutes. These runs do not isolate HIGH timing, request count or the parameter change as the cause. The manufacturer's registration session involved multiple parameter updates and was not a controlled repeat of the diagnostic runs.

### Status timing on two phones

These OFF observations preceded the v0.2.3 freshness change. Both phones remained connected through the parameter update near 31 s. Both sessions ended with a host disconnect followed by local termination `0x16`. No power or temperature commands were sent.

| Phone and client | Link duration | Valid OFF reports | Gaps over 1,500 ms | Longest gap |
| --- | ---: | ---: | ---: | ---: |
| Galaxy Z Flip3, independent test build | 317.689 s | 307 | 6 | 2,026 ms |
| Galaxy S22 Ultra, v0.2.2 | 317.332 s | 307 | 6 | 2,004 ms |

The S22 screen samples caught two brief periods with the power button disabled, followed by recovery on the same link. The Flip3 screen samples did not capture such a transition. A gap between status notifications does not establish a radio disconnect.

**Offline replay.** A synthetic, unchanged OFF state was fed to the control logic at the measured arrival times. On each phone the first long gap came before initial enablement. The previous 1,500 ms rule reset control availability five more times per trace. The v0.2.3 Release module with the [2,500 ms rule](../protocols/navien-eqm552.md#status-freshness-and-command-confirmation) had zero such resets after initial enablement. The separate 1,000 ms check still applies at write time. This replay tests timing only. The two five-minute runs have not been repeated on hardware with the final build.

Automated tests also cover two-second intervals during ON and OFF, rejection of a tap based on stale status, control expiry during silence, immediate blocking on unsafe reports and recovery after three eligible reports. The disconnected session rejects late notifications.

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

These earlier control results predate the v0.2.3 registration changes.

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
