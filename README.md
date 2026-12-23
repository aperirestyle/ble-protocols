# BLE Protocols

Platform-independent BLE protocol notes for lanterns, refrigerators and hot water mats. The documents give developers the GATT profiles, byte layouts, and evidence needed to build independent clients in Swift, Python, or other languages.

This unofficial project is maintained independently of the equipment manufacturers.

| Device | Document | Evidence |
| --- | --- | --- |
| Khonsu E3500 lantern | [BLE protocol](protocols/khonsu-e3500.md) | Hardware observations and validated packet examples from one lantern |
| Alpicool P15 and CarTour WD45 refrigerators | [BLE protocol](protocols/alpicool.md) · [Verification and sources](research/alpicool.md) | P15 manufacturer-app packet capture and hardware tests. WD45 hardware tests confirmed status queries, independent left/right setpoints, overall power, cooling mode, and battery protection. |
| Navien Mate EQM552 hot water mat | [BLE protocol](protocols/navien-eqm552.md) · [Verification and sources](research/navien-eqm552.md) | One mat. [Fileless registration and reconnection](research/navien-eqm552.md#registration-and-reconnection) and [two five-minute observations](research/navien-eqm552.md#status-timing-on-two-phones). Independent status, power, zone and lock control. [Sleep and timer trials](research/navien-eqm552.md#timer-verification) ended before expiry. **Cancelling a scheduled start can turn the mat on immediately.** |

For the E3500, start by subscribing to notifications and sending the status query. The [packet example](protocols/khonsu-e3500.md#minimal-python-example) constructs that query without opening a Bluetooth connection.

## License

The original documentation and examples in this repository are available under the [MIT License](LICENSE). The linked upstream projects are distributed under their respective licenses.
