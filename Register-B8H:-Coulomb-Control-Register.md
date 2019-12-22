Default Value : 00H

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Coulomb switch control<br>0: Disabled<br>1: Enabled                | R/W | 0                 |
| 6       | The coulomb counter is paused. Writing a 1 to this bit will suspend the coulomb counting, and the bit will be cleared automatically.                                                         | R/W | 0                 |
| 5       | Clear the coulomb counter control. Writing a 1 to this bit will clear the coulomb counter. At the same time, this bit will be automatically cleared.                                        | R/W | 0                 |
| 4:0     | Reserved, unchangeable                                             | R/W | 0                 |
