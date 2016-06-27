This is the table of control characters used, from page 29:

| Name | Hex    | Dec  | Description |
|------|--------|------|-------------|
| STX  | `0x02` | `02` | The start of the transaction message request or response |
| ETX  | `0x03` | `03` | The end of the transaction message request or response |
| ACK  | `0x06` | `06` | - |
| NAK  | `0x15` | -    | - |
| ENQ  | `0x05` | -    | - |
| FS   | `0x1C` | `28` | - |
| US   | `0x1F` | `31` | The Unit separator that used to separate certain sub-fields in Extend Data |
| GS   | `0x1D` | -    | The Group separator that used to separate a group filed |
| RS   | `0x1E` | -    | Record Separator |
| EOT  | `0x04` | `04` | - |
| COMMA | `0x2C` | - | - |
| COLON | `0x3A` | - | - |
| &#124;| `0x7C` | - | Group separator for PassThru Data. |