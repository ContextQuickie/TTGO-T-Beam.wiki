## Registers
### Group 1, power control class
| Address | Description                                   | R/W | Default Value     |
|---------|-----------------------------------------------|-----|-------------------|
| 00      | Power Status Register                         |  R  |                   |
| 01      | Power Mode / Charge Status Register           |  R  |                   |
| 04      | OTG VBUS Status Register                      |  R  |                   |
| 06-0B   | Data buffer register 0 - 5                    | R/W | F0/0F/00/FF/00/00 |
| 10      | EXTEN & DC-DC2 Switch control register        | R/W | X5h               |
| 12      | DC-DC1/3 & LDO2/3 Switch control register     | R/W | XFh               |

## REG 06-0BH: Data buffer register 0 - 5
Note: As long as an external power source, battery or backup battery exists, this data will always be saved and will not be affected by power on / off.

The default value is  F0/0F/00/FF/00/00H.

