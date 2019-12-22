Default Value : n/a

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7:6     | ADC Sample Rate Setting<br>Calculation: 25×2^n<br>The sampling rates are: 25Hz, 50Hz, 100Hz, 200Hz  | R/W | 0  |
| 5:4     | TS pin output current setting<br>00: 20uA<br>01: 40uA<br>10: 60uA<br>11: 80uA | R/W | 11b    |
| 3       | Reserved, unchangeable                                             | R   | X                 |
| 2       | TS pin function selection<br>0: Battery temperature monitoring function<br>1: External independent ADC input path                                                                           | R/W | 0                 |
| 1:0     | TS pin current output mode setting<br>00: closed<br>01: Output current during charging<br>10: ADC input when sampling, can save power<br>11: Always open                 | R/W   | 10b             |
