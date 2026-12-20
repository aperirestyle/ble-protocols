# Navien Mate EQM552 BLE protocol

These unofficial notes describe one dual-zone hot water mat previously registered in the manufacturer's app. An independent client received status with the mat switched off. The original power traces below came from the manufacturer's app. Later independent trials on the same unit confirmed power transitions and zone changes. See the [verification notes](../research/navien-eqm552.md) for session counts, timing and open questions.

## GATT profile

The observed advertising name was `KDO_HotWaterMat`. Treat it as a discovery hint. It does not establish the model or identify a particular unit.

| Role | UUID | Observed operation |
| --- | --- | --- |
| Service | `00001c0d-d102-11e1-9b23-2ce2a80000dd` | Discover after connection |
| Status (a801) | `00001c0d-d102-11e1-9b23-2ce2a80100dd` | Notifications, typically about once per second |
| Exchange (a802) | `00001c0d-d102-11e1-9b23-2ce2a80200dd` | ATT Write Request and notification during startup. Also used for manufacturer-app power writes. |
| Client Characteristic Configuration Descriptor (CCCD) | `00002902-0000-1000-8000-00805f9b34fb` | Enable notifications separately on each characteristic |

The table covers the verified path. Discover handles by UUID on the current connection.

## Session startup

The independent client requested Android `CONNECTION_PRIORITY_HIGH` on connection, discovered the service, then enabled a801 and a802 notifications in that order. It waited for each descriptor write to complete. A single 20-byte startup request on a802 was followed by a 20-byte notification on a802 and an ATT write response. The notification can arrive first. The client required both before accepting a801 status.

**Verified** means observed on this unit. **Likely** marks an interpretation supported by comparisons. A **hypothesis** needs a distinguishing test. **Unknown** means the evidence does not establish a role.

It is **likely** that the startup exchange matters for continued status delivery. Subscription alone ended after about five seconds on the tested links. The role of the startup request's B03–B07 is **unknown**. The bytes and validation material are private. Matching requests across two sessions on the same unit do not establish a universal request or a first-registration procedure.

In the original trials, *read-only* describes appliance operations. Establishing the session still required descriptor writes and the startup exchange. Later [control trials](../research/navien-eqm552.md#follow-up-control-trials) were separate.

## Status frame and checksum

Offsets B00–B19 are **decimal**, starting at the first byte of the characteristic value. Byte values in code spans are hexadecimal. Accept only a 20-byte a801 value with header `B2 00` and a matching checksum. Sum unsigned bytes B01 through B18 inclusive and keep the low eight bits. In Python, `sum(frame[1:19]) & 0xff` must equal `frame[19]`. B01 was zero in status frames. The same calculation also matched the observed power writes, where B01 was nonzero.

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

### Synthetic decoder example

This **synthetic** a801 value was constructed for an offline parser test. It was never captured from a mat. Uninterpreted bytes include a placeholder at B06.

```text
B2 00 01 02 33 03 00 16 18 23 1D 1C FE FE FE FE FE 11 04 CE
```

The checksum is `CE`. The mat reports normal ON and sufficient water. Current temperatures decode to 22 °C on the left and 24 °C on the right. The left target is 29 °C. B11 holds 28 °C, but B05 is `03`, so the right zone should display **standby**.

## Scheduled states observed on one unit

Treat offsets as zero-based and interpret the whole status frame before showing a mode. These observations describe incoming notifications.

| State | Observed fields | Limits |
| --- | --- | --- |
| Scheduled start while OFF | B02 = `06`, B10 = `01`, B11 in hours, B15 in °C | 3 and 12 hours at 30 °C in manufacturer-app trials. Cancelling can immediately turn the unit on. |
| Scheduled shutdown while running | B02 = `02`, B12 and B13 echoed the hour selection | A 4-hour selection was cancelled early. |
| Sleep while running | B02 = `03`, B13 and B14 correspond to left and right hours, B15 = `01` | Short trials only. Countdown and completion remain unverified. |

An hour field alone does not establish the remaining time after reconnection. A schedule disappearing does not establish that power is off.

## Manufacturer-app power observations

Four 20-byte a802 power writes used B03 = `02` for ON and `00` for OFF. In every write, B06–B08 matched the immediately preceding a801 status. Copying those bytes is a **likely** explanation. Whether the mat requires them is **unknown**. B00–B02, B04–B05 and B09–B18 were unchanged across the four writes. Their validity under other settings is unknown. Interpret command offsets separately from status offsets.

An ATT write response confirmed the transaction. The later a801 notification showed the power transition. No independent control frame is provided. See [power transitions](../research/navien-eqm552.md#manufacturer-app-power-transitions) and [standby restoration](../research/navien-eqm552.md#standby-across-an-offon-cycle) for the limits of the evidence.
