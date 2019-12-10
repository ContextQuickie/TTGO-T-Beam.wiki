Default Value : XXH

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Reserved, unchangeable                                             | RW  | X                 |
| 6       | EXTEN Switch Control; 0: Off, 1: On                                | RW  | X                 |
| 5       | Reserved, unchangeable                                             | RW  | X                 |
| 4       | DC-DC2 Switch Control; 0: Off, 1: On                               | RW  | X                 |
| 3       | LDO3  Switch Control; 0: Off, 1: On                                | RW  | X                 |
| 2       | LDO2  Switch Control; 0: Off, 1: On                                | RW  | X                 |
| 1       | DC-DC3  Switch Control; 0: Off, 1: On                              | RW  | X                 |
| 0       | DC-DC1  Switch Control; 0: Off, 1: On                              | RW  | X                 |

Note: REG12H bits 6/4 correspond to REG10H bits 2/0.