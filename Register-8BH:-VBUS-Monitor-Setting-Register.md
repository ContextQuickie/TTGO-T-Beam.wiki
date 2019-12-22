Default Value : 0x00

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7:6     | Reserved, unchangeable                                             | R   | 0                 |
| 5:4     | VBUS effective voltage setting<br>0b00: 4.0V<br>0b01: 4.15V<br>0b10: 4.45V<br>0b11: 4.55V   | R/W | 0b00  |
| 3       | VBUS Valid detection function setting<br> 0: Disabled<br>1: Enabled| R/W | 0                 |
| 2       | VBUS Session detection function setting<br> 0: Disabled<br>1: Enabled| R/W | 0                |
| 1       | Discharge VBUS discharge function setting<br> 0: Disable VBUS discharge resistor<br>1: Use VBUS discharge resistor      | R/w   | 0                 |
| 0       | Charge VBUS charging function settings<br>0: Disconnect VBUS charging resistor<br>1: Use VBUS charging resistor to charge VBUS                 | R/W   | 0                 |
