Default Value : 46H

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Charge function enable control bit, including internal and external channels<br>0: Disabeled, 1: Enabled   | R/W | 1                 |
| 6:5     | Charging target voltage setting<br>00: 4.1V, 01: 4.15V, 10: 4.2V, 11: 4.36V      | R/W | 10  |
| 4       | Charging end current setting<br>0: Charging ends when the charging current is less than 10% of the set value<br>1: Charging ends when the charging current is less than 15% of the set value                                       | R/W | 0                 |
| 3:0     | Internal path charge current setting<br>0000: 100mA, 0001: 190mA, 0010: 280mA, 0011: 360mA<br>0100: 450mA, 0101: 550mA, 0110: 630mA, 0111: 700mA<br>1000: 780mA, 1001: 880mA, 1010: 960mA, 1011: 1000mA<br>1100: 1080mA, 1101: 1160mA, 1110: 1240mA, 1111: 1320mA                       | R/W | 1000                 |
