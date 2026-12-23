# Navien Mate EQM552 BLE protocol

These unofficial notes describe one dual-zone hot water mat previously registered in the manufacturer's app. An independent client registered with the mat, restarted and reconnected without importing a file. It received status with the mat switched off. The original power traces below came from the manufacturer's app. Later independent trials on the same unit confirmed power transitions and zone changes. See the [verification notes](../research/navien-eqm552.md) for session counts, timing and open questions.

## GATT profile

The observed advertising name was `KDO_HotWaterMat`. Treat it as a discovery hint. It does not establish the model or identify a particular unit.

| Role | UUID | Observed operation |
| --- | --- | --- |
| Service | `00001c0d-d102-11e1-9b23-2ce2a80000dd` | Discover after connection |
| Status (a801) | `00001c0d-d102-11e1-9b23-2ce2a80100dd` | Notifications, typically about once per second |
| Exchange (a802) | `00001c0d-d102-11e1-9b23-2ce2a80200dd` | ATT Write Request and notification during startup. Subsequent control writes use a802. Check their effect on a801. |
| Client Characteristic Configuration Descriptor (CCCD) | `00002902-0000-1000-8000-00805f9b34fb` | Enable notifications separately on each characteristic |

The table covers the verified path. Discover handles by UUID on the current connection.

## Session startup

The independent client requested Android `CONNECTION_PRIORITY_HIGH` on connection, discovered the service, then enabled a801 and a802 notifications in that order. It waited for each descriptor write to complete. On an ordinary reconnect, a single 20-byte startup request on a802 was followed by a 20-byte notification on a802 and an ATT write response. The notification can arrive first. The client required both before accepting a801 status.

**Verified** means observed on this unit. **Likely** marks an interpretation supported by comparisons. A **hypothesis** needs a distinguishing test. **Unknown** means the evidence does not establish a role.

It is **likely** that the startup exchange matters for continued status delivery. Subscription alone ended after about five seconds on the tested links. The later registration trial traced the source of the reconnect field. The meaning of its individual bytes remains **unknown**.

In the original trials, *read-only* describes appliance operations. Establishing the session still required descriptor writes and the startup exchange. Later [control trials](../research/navien-eqm552.md#follow-up-control-trials) were separate.

### Registration and reconnect exchanges

Adding a device to a list does not register it with the mat. For a new registration, the operator powered on the mat, held **Lock** and **Timer** together for two seconds, then confirmed that the Bluetooth indicator was flashing. Only an explicit registration action started the exchange. Ordinary reconnection uses the saved record and does not require this step.

The following offsets are decimal and zero-based. Each a802 message uses the [20-byte frame and checksum](#status-frame-and-checksum). The table identifies message types and field positions only. No registration values or complete startup messages are published.

| Phase | Observed a802 format | Independent client checks |
| --- | --- | --- |
| Register | Request with no saved field. Reply type B01–B02 = `F1 01` carries six bytes at B03–B08. | Require successful write completion and a valid registration reply in either order. Wait for a valid a801 reporting ON and sufficient water. |
| Connect on the same link | The next request carries those six bytes at B02–B07 in the same order. The expected connection reply has B01–B02 = `F1 02`. | Check the reply and write completion again. Require a new a801 reporting ON, sufficient water and both current temperatures before saving the record for this mat. |
| Reconnect after restart | Use the stored field in the connection request. Skip the registration exchange. | Require the expected reply, write completion and fresh status. A normal OFF report is valid here. |

The earlier five-byte observation at request B03–B07 covered only part of this six-byte transfer. Keep the entire field private and scoped to the selected mat. Status can arrive during registration. An early status cannot confirm the next exchange. A registration-shaped reply during an ordinary connection cannot establish the physical mode of the mat. The client stops, preserves its previous record and asks the operator to check the indicator. It never silently replaces the record or starts registration on failure. See [hardware evidence and limits](../research/navien-eqm552.md#registration-and-reconnection).

## Status frame and checksum

Offsets B00–B19 are **decimal**, starting at the first byte of the characteristic value. Byte values in code spans are hexadecimal. Accept only a 20-byte a801 value with header `B2 00` and a matching checksum. Sum unsigned bytes B01 through B18 inclusive and keep the low eight bits. In Python, `sum(frame[1:19]) & 0xff` must equal `frame[19]`. B01 was zero in status frames. The same calculation matched the observed power writes. Include B01 even when its value differs from the status header. Recalculate B19 after setting all command fields, including the duration.

| Offset | Meaning or observed value | Evidence |
| --- | --- | --- |
| B00–B01 | Status header `B2 00` | Verified |
| B02–B03 | Normal ON `01 02`, OFF `06 00`, ON during a low-water warning `05 02` | Verified combinations. B03 alone does not distinguish warnings. |
| B03, bit 2 (mask `04`) | Panel lock during ordinary operation. OFF changed from `00` to `04` and ON from `02` to `06`. | Verified on one unit. Keep the power and warning checks separate. |
| B04 | Low water `30`, sufficient water `33` | Verified. Intermediate `32` likely indicates refilling. |
| B05 | Neither zone in standby `02`, right in standby `03`, left in standby `04` | Verified during normal ON. `00` during OFF or warning leaves both zone states unknown. |
| B06 | Varies independently of the two displayed temperatures | Unknown. An additional temperature sensor is a hypothesis. |
| B07, B08 | Left and right current temperatures, respectively | Verified against the app during normal ON |
| B09 | `23` during normal ON, `FE` during OFF, `00` during the warning | Function unknown |
| B10, B11 | Left and right setpoints, respectively | Verified during normal ON. Standby retains a numeric value. |
| B12–B15 | Each `FE` during ordinary ON and `00` during ordinary OFF without timers | Mode-dependent. See below |
| B16–B18 | `FE 11 04` in the compared status samples | Function unknown |
| B19 | Low byte of the sum above | Verified |

In the displayed range, each temperature byte represents whole degrees Celsius. Decode power and water first. For normal ON with sufficient water, use B05 to decide whether to display a setpoint or standby for each zone. Ordinary OFF without a schedule clears B10 and B11 to zero. A scheduled start reuses these fields. A warning can repurpose these fields. In both cases, suppress the setpoints. The app did not establish that sensor readings remain live while off or in standby. Invalidate the displayed status on a bad frame, loss of notifications or disconnection.

### Status freshness and command confirmation

BluePanel v0.2.3 applies these local safeguards. The timings below are implementation choices. See the [two-phone comparison](../research/navien-eqm552.md#status-timing-on-two-phones).

| Check | Client behavior |
| --- | --- |
| Control availability | Require three consecutive eligible reports with the same control state. A gap up to 2,500 ms preserves the count. A longer gap clears it even during silence. Low water, a warning, an invalid or unsupported state, or disconnection blocks control immediately. |
| At the time of a tap | Recheck the requested action and current state. If the latest report is older than 1,000 ms, discard the tap without sending or queuing a command. A fresh report can make the action available again. |
| After a control write | Require write success and two consistent a801 reports matching the expected outcome within four seconds. A failed or unconfirmed command leaves the session read-only. No automatic retry. |
| Loss of status | The driver ends the session after four seconds without status. This is separate from the controller's link supervision timeout. |

### Synthetic decoder example

This **synthetic** a801 value was constructed for an offline parser test. It was never captured from a mat. Uninterpreted bytes include a placeholder at B06.

```text
B2 00 01 02 33 03 00 16 18 23 1D 1C FE FE FE FE FE 11 04 CE
```

The checksum is `CE`. The mat reports normal ON and sufficient water. Current temperatures decode to 22 °C on the left and 24 °C on the right. The left target is 29 °C. B11 holds 28 °C, but B05 is `03`, so the right zone should display **standby**.

## Control fields on a802

These notes cover selected fields of 20-byte writes after startup. They omit the startup payload and complete control frames. See the [power traces](#manufacturer-app-power-observations) and [eight zone trials](../research/navien-eqm552.md#follow-up-control-trials).

- **Power and zones.** B02 was `06` for overall power changes and `01` for ordinary zone changes. The eight zone writes used the B05 zone codes above and preserved the opposite setpoint. B10 and B11 held the left and right targets even when one side entered standby.
- **Live fields.** All eight zone writes echoed B06–B08 from the preceding status. B04 was `30` in those writes while a801 reported `33` for sufficient water. Read the water level from a801.
- **Panel lock.** B03 used mask `04` alongside the power bit. With power off, lock and unlock used the power format. With power on, they used the zone format and retained the current zone selection and both setpoints. The OFF unlock write also matches the ordinary power-off request.

## Scheduled states observed on one unit

Treat offsets as zero-based and interpret the whole status frame before showing a mode. These observations describe incoming notifications.

| State | Observed fields | Limits |
| --- | --- | --- |
| Scheduled start while OFF | B02 = `06`, B10 = `01`, B11 in hours, B15 in °C | 3 and 12 hours at 30 °C in manufacturer-app trials. Cancelling can immediately turn the unit on. |
| Scheduled shutdown while running | B02 = `02`, B12 and B13 echoed the hour selection | A 4-hour selection was cancelled early. |
| Sleep while running | B02 = `03`, B13 and B14 correspond to left and right hours, B15 = `01` | Short trials only. Countdown and completion remain unverified. |

An hour field alone does not establish the remaining time after reconnection. A schedule disappearing does not establish that power is off.

### Timer and sleep writes

The independent client encoded a delay of **3–12 whole hours** as one unsigned byte (`03` through `0C`). The byte position depends on the action. The range describes the encoder. See [timer verification](../research/navien-eqm552.md#timer-verification) for the values tested on hardware.

| Action | a802 registration or start | a802 cancellation or stop |
| --- | --- | --- |
| Scheduled start from OFF | B02 = `06`, B10 = `01`, B11 = delay, B15 = `1E` (30 °C) | Preserve B11 from the active reservation. B15 clears to `00` and B03 becomes `02` (ON). |
| Scheduled shutdown from ON | B02 = `02`, B12 = delay, B13 = `FE`. The subsequent **a801** status echoes the delay in both B12 and B13. | Return to the ordinary zone format with B02 = `01` and the live zone settings. |
| Sleep from ON | B02 = `03`, B13 = left hours, B14 = right hours, B15 and B16 = `01` | B02 stays `03`. B09 and B12–B16 clear to `00`. Check for ordinary ON status. |

**Cancelling a scheduled start can turn the mat on immediately.** Verify both power and reservation state in fresh notifications. An ATT response alone cannot confirm either. The independent client required a successful write and two matching status notifications. It did not retry automatically or send a follow-up power-off command.

## Manufacturer-app power observations

Four 20-byte a802 power writes used B03 = `02` for ON and `00` for OFF. In every write, B06–B08 matched the immediately preceding a801 status. Copying those bytes is a **likely** explanation. Whether the mat requires them is **unknown**. B00–B02, B04–B05 and B09–B18 were unchanged across the four writes. Their validity under other settings is unknown. Interpret command offsets separately from status offsets.

An ATT write response confirmed the transaction. The later a801 notification showed the power transition. No independent control frame is provided. See [power transitions](../research/navien-eqm552.md#manufacturer-app-power-transitions) and [standby restoration](../research/navien-eqm552.md#standby-across-an-offon-cycle) for the limits of the evidence.
