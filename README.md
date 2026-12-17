# senseid-definitions

YAML definitions for the SenseID tag families. These files are consumed by
the `senseid` SDK and any other tool that needs to identify SenseID tags
and decode their sensor payload.

| File | Tag family | Identifier | Sensor data lives in |
|------|-----------|-----------|----------------------|
| [`senseid_rain.yaml`](senseid_rain.yaml) | SenseID RAIN UHF | PEN `00 00 00 F1 D3`, byte 6 ∈ `0x01..0xFE` | EPC |
| [`senseid_senseread.yaml`](senseid_senseread.yaml) | SenseID senseRead (Kliskatek) | PEN `00 00 00 F1 D3`, byte 6 = `0xFF` | User memory (USER bank, word `0x100`) |
| [`senseid_farsens.yaml`](senseid_farsens.yaml) | Farsens RM family | PEN `00 00 A9 3C` (after a leading `0x00` header byte) | User memory (USER bank, word `0x100`) |
| [`senseid_ble.yaml`](senseid_ble.yaml) | SenseID BLE | Manufacturer-data PEN | BLE advertisement |
| [`senseid_nfc.yaml`](senseid_nfc.yaml) | SenseID NFC | NTAG type config | NDEF / NFC bulk read |

## RAIN UHF families share the same PEN

Both standard SenseID RAIN and the Kliskatek senseRead line use the same PEN
header (`00 00 00 F1 D3`) and the same `type` namespace, so the byte
immediately after the type is used as a **family marker** to tell them apart:

```
[5 B] PEN header  = 00 00 00 F1 D3
[1 B] type        = sensor model (e.g. 0x05 = EVAL-*-RHAT)
[1 B] family marker:
        0x01..0xFE  -> standard SenseID (this byte is the real fw_version,
                      followed by 3 bytes of SN and 4 bytes of sensor data)
        0xFF        -> Kliskatek senseRead (followed by 5 bytes of SN; the
                      sensor data lives in User memory instead of the EPC)
[…] tail per family
```

Parsers MUST refuse to decode a SenseID-PEN EPC whose byte 6 is `0xFF` as
standard SenseID, and conversely a senseRead parser MUST require byte 6 ==
`0xFF` to accept it.

## YAML schema

Common fields:

- `version` / `date` — schema version and date of last edit.
- `pen_header` — array of bytes that identifies the tag family in the EPC
  (or equivalent identifier on BLE/NFC).
- `types` — dictionary keyed by the 1-byte `type` field; each entry has at
  least `name`, `description`, `data_def` (list of channels) and
  `fw_versions` (firmwares known to fit this layout).

BLE only (`senseid_ble.yaml`): the manufacturer data is `ffff` + `type` +
`fw_version` + sensor data. All the BLE types are at `fw_version` 2 (rev 3.0
firmware, MSPM0 + IN100); the v1 beacons, in which the IN100 read the sensor by
itself, are no longer described. `min_fw_version` (top level, 2) makes the parser
refuse to decode any beacon with a lower `fw_version`: the tag is reported with
its type name and `data=None`.

A type can also have `data_def_versions`, a mapping `fw_version: data_def`:
the parser uses the layout of the beacon's version if it is there, and
`data_def` otherwise. `EVAL-SBLE-ACC` (0x02) uses it: version 2 is the raw
register at ±2 g of the boards whose IN100 was burned before 17-Dec-2026, and
version 3 carries X, Y and Z in mg, whatever the full scale (±16 g by default).
The version byte comes from the IN100 configuration, which is burned (OTP), so
a format change in the MSPM0 firmware needs a new version and a new burn.

The YAML is also compiled into the SenseBLE Android app (`senseble-app`), which
has its own parser: in `senseid_ble.yaml`, use only the types and transforms the
app knows (`BLE_APP_TYPES` and `BLE_APP_TRANSFORMS` in the Python SDK).

Family-specific fields used by `senseid_senseread.yaml` and
`senseid_farsens.yaml`:

- `memory_bank`, `word_offset`, `word_count` — where the reader must
  perform the embedded Read (USER bank, word `0x100`, N words).
- `preamble` *(Farsens only)* — the first byte of the User-memory datagram
  (`0xAA`); anything else means the SPI buffer was not armed and the
  reading must be discarded.
- `data_index` *(Farsens only)* — byte offset where the sensor data starts
  inside the User-memory datagram.
- `epc_family_marker` *(senseRead only)* — byte 6 of the EPC that distinguishes
  senseRead from standard SenseID (`0xFF`). senseRead and standard SenseID share
  the same `type` numbering (e.g. `0x05` = RHAT for both); byte 6 is the only
  discriminator.
- `skip_when` *(senseRead only)* — datagram-level conditions that should
  produce `data=None` (e.g. `fw_version: [0x00, 0xFF]` for stale samples).

## Sensor data channel (`data_def` entry)

| Field | Type | Notes |
|-------|------|-------|
| `magnitude` / `magnitude_short` | `str` | Long and short human name |
| `unit_long` / `unit_short` | `str` | Unit name and symbol |
| `type` | `uint16` \| `int16` \| `float` | Raw size and signedness in the payload (little-endian) |
| `transform` | `none` \| `linear` \| `thermistor-beta` \| `thermistor-table` | How to turn the raw value into a calibrated reading |
| `coefficients` | `list[float]` | Parameters of the transform |

### Transforms

- `none`: the raw value as it is.
- `linear`: `c0 + c1 * raw`. Coefficients `[c0, c1]`.
- `thermistor-beta`: the beta equation, `1/T = 1/T0 + ln(R/R0)/beta`. Coefficients `[beta, R0, T0 in °C]`.
- `thermistor-table`: the R-T table of the probe. Coefficients `[T first in °C, step in °C, R0, R1, ... Rn]`:
  `Ri` is the resistance in ohms at `T first + i * step`, strictly decreasing (NTC), at least two of them. Between
  two points `1/T` is linear in `ln R` (the beta equation through those two points), so the result is the table's
  own value at every point. Beyond either end, the end segment carries on the same way.

In both thermistor transforms the raw value is the 12-bit ADC code of a half bridge with 10 kΩ on top
(`R = 10000 * raw / (4095 - raw)`; 4095 means no probe and 0 or less a shorted probe), or the resistance in ohms
when the channel `type` is `float` (Farsens).

The CTN of the three families (`EVAL-SID-CTN`, `EVAL-SREAD-CTN` and `EVAL-SBLE-CTN`, type `0x06`) uses
`thermistor-table` with the R-T table of its probe, the Eaton NRG1104F3950B1F (datasheet ELX1225, column NRG104
3950, from −40 to 105 °C), since SDK 2.0 (17-Dec-2026). Up to SDK 1.x it was `thermistor-beta` with
`[3950, 10000, 25]`. That is still the formula of the datasheets, for whoever turns the code into degrees on their
own, but it is up to 2.1 °C away from the probe's table at −30 °C (0.5 °C at 0 °C, 0.8 °C at 105 °C; 0 at 25 and
50 °C). A Steinhart–Hart fit to the table was tried and left out: with three terms it is still 0.3 °C away from
the table between −30 and 105 °C, because the table does not follow any smooth curve that closely between 70 and
85 °C.

## License

MIT (see [LICENSE](LICENSE)).
