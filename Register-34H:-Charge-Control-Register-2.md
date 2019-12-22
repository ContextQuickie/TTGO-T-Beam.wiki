Default Value : 0x41

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7:6     | Precharge timeout setting<br>0b00: 30 min<br>0b01: 40min<br>0b10: 50min<br>0b11: 60min    | R/w   | 0b01  |
| 5:3     | External path charge current setting<br>Range 300-1000mA, 100mA/step, default value 300mA  | R/W   | 0b000  |
| 2       | External path enable setting during charging<br>0: Disabled<br>1: Enabled   | R/W   | 0                 |
| 1:0     | Timeout setting in constant current mode<br>0b00: 7 hours<br>0b01: 8 hours<br>0b10: 9 hours<br>0b11: 10 hours                                     | R/W   | 0b01                 |
