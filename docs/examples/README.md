# Mars dummy-data export

[dummy-scan-export.json](https://github.com/paulfxyz/mars/blob/main/docs/examples/dummy-scan-export.json) is a hand-authored, entirely synthetic example of the JSON shape exported by Mars 1.1.1. It is not output from a real scan, a detection benchmark, or evidence that a particular Mac was checked.

The example follows the stored fields in [`ScanRecord` and `ScanPass`](https://github.com/paulfxyz/mars/blob/414a0b55e55213b6f065b4110cc7ed3cf42aed93/Sources/MarsCore/Models.swift) and the existing [`Export report` implementation](https://github.com/paulfxyz/mars/blob/414a0b55e55213b6f065b4110cc7ed3cf42aed93/Sources/Mars/AppModel.swift#L246-L255). No new fields have been added to make the example look more complete than the actual export.

## What travels together today

| Information | Current JSON export |
|---|---|
| Overall result | `outcome`, `exitCode`, `warnings`, `findings` |
| Engine and source names | `passes[].engine`, `passes[].source` |
| Per-pass result and count meaning | `passes[].status`, `files`, `findings`, `warnings`, `countMeaning` |
| Scan scope, targets and times | `scope`, `targets`, `started`, `finished` |
| Coverage limits and skipped-entry summary | `coverageNotes`; not a complete list of individual skipped paths |
| Local log references | `logPath`, `passes[].logPath`; log contents are not embedded or attached |
| Engine version | Not a dedicated exported field |
| Definition version or update timestamp | Not a dedicated exported field; scan times are not definition times |
| Complete skipped-path inventory | Not exported as a structured list |

Consequently, this sample does **not** establish that engine version, definition timestamp, result and all skipped paths travel together. It documents the current export and its gaps without changing the app.

## Reading the dummy result

Both passes report completion, but YARA-X's candidate preparation skipped an entry, so the overall outcome is `incomplete` with one warning. An empty `findings` array is therefore not presented as a fully covered clean scan, and the two engines' file counts must not be added together.

`started` and `finished` use the exporter's existing default Swift `JSONEncoder` date encoding: seconds since **2001-01-01 00:00:00 UTC**, not Unix seconds. The deliberately artificial values `0` and `5` represent a five-second example; all UUIDs and `/Users/example/...` paths are dummy values, and no referenced log files exist.

Before sharing a real export, review its target paths, finding paths, log references and free-text notes for private information. This public sample contains no real account, subscription URL, file inventory or malware sample.
