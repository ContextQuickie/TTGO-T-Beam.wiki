Default Value : 46H

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Shutdown control in mode A. Writing a 1 to this bit turns off the output of AXP192 | R/W | 0 |
| 6       | Battery monitoring function setting bit<br>0: Disabled, 1: Enabled | R/W | 1                 |
| 5:4     | CHGLED Pin function setting<br>00: High Resitance (Pull Up?)<br>01: 25% 1Hz twinkling<br>01: 25% 4Hz twinkling<br>11: Output low | R/W | 00                 |
| 3       | CHGLED pin control settings<br>0: Controlled by charging function<br>1: Controlled by register 32H Bit[5: 4]  | R/W | 0                 |
| 2       | Reserved, unchangeable                                             | R   | X                 |
| 1:0     | AXP192 shutdown delay after N_OE changes from low to high<br>00: 0.5s<br>01: 1s<br>10: 2s<br>11: 3s      | R/W | 10                 |


