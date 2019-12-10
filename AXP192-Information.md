## Registers
### Group 1, power control class
| Address | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 00      | Power Status Register                                              |  R  |                   |
| 01      | Power Mode / Charge Status Register                                |  R  |                   |
| 04      | OTG VBUS Status Register                                           |  R  |                   |
| 06-0B   | Data buffer register 0 - 5                                         | R/W | F0/0F/00/FF/00/00 |
| 10      | EXTEN & DC-DC2 Switch control register                             | R/W | X5h               |
| 12      | DC-DC1/3 & LDO2/3 Switch control register                          | R/W | XFh               |
| 23      | DC-DC2 Voltage setting register                                    | R/W | 16H               |
| 25      | DC-DC2 Voltage slope parameter setting register                    | R/W | 00H               |
| 26      | DC-DC1 Voltage setting register                                    | R/W | 68H               |
| 27      | DC-DC3 Voltage setting register                                    | R/W | 48H               |
| 28      | LDO2/3 Voltage setting register                                    | R/W | CFH               |
| 30      | VBUS-IPSOUT Path setting register                                  | R/W | 60H               |
| 31      | V OFF Shutdown Voltage setting register                            | R/W | X3H               |
| 32      | Shutdown, battery detection,CHGLED Control register                | R/W | 46H               |
| 33      | Charge Control register 1                                          | R/W | C8H               |
| 34      | Charge Control register 2                                          | R/W | 41H               |
| 35      | Charging the backup battery Control register                       | R/W | 22H               |
| 36      | PEK Parameter setting register                                     | R/W | 5DH               |
| 37      | DCDC Converter operating frequency setting register                | R/W | 08H               |
| 38      | Battery charge low temperature alarm setting register              | R/W | A5H               |
| 39      | Battery charging high temperature alarm setting register           | R/W | 1FH               |
| 3A      | APS Low Battery Level1 Set Register                                | R/W | 68H               |
| 3B      | APS Low Battery Level2 Set Register                                | R/W | 5FH               |
| 3C      | Battery discharge low temperature alarm setting register           | R/W | FCH               |
| 3D      | Battery discharge high temperature alarm setting register          | R/W | 16H               |
| 80      | DCDC Working mode setting register                                 | R/W | E0H               |
| 82      | ADC Enable setting register 1                                      | R/W | 83H               |
| 83      | ADC Enable setting register 2                                      | R/W | 80H               |
| 84      | ADC  Sample rate setting, TS pin Control register                  | R/W | 32H               |
| 85      | GPIO [3:0] Input range setting register                            | R/W | X0H               |
| 86      | GPIO1 ADC IRQ Rising edge threshold setting                        | R/W | FFH               |
| 87      | GPIO1 ADC IRQ Falling edge threshold setting                       | R/W | 00H               |
| 8A      | Timer control register                                             | R/W | 00H               |
| 8B      | VBUS Monitor setting register                                      | R/W | 00H               |
| 8F      | Over-temperature shutdown control register                         | R/W | 01H               |

### Group 2, GPIO control class
| Address | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 90      | GPIO0 Control Register                                             | R/W | 07H               |
| 91      | GPIO0 LDO Mode output voltage setting register                     | R/W | A0H               |
| 92      | GPIO1 Control Register                                             | R/W | 07H               |
| 93      | GPIO2 Control Register                                             | R/W | 07H               |
| 94      | GPIO[2:0] Signal Status Register                                   | R/W | 00H               |
| 95      | GPIO[4:3] Features Control Register                                | R/W | 00H               |
| 96      | GPIO[4:3] Signal Status Register                                   | R/W | 00H               |
| 97      | GPIO[2:0] Drop Down Control Register                               | R/W | 00H               |
| 98      | PWM1 Frequency Setting Register                                    | R/W | 00H               |
| 99      | PWM1 Duty Cycle Setting Register 1                                 | R/W | 16H               |
| 9A      | PWM1 Duty Cycle Setting Register 2                                 | R/W | 0BH               |
| 9B      | PWM2  Frequency Setting Register                                   | R/W | 00H               |
| 9C      | PWM2 Duty Cycle Setting Register 1                                 | R/W | 16H               |
| 9D      | PWM2 Duty Cycle Setting Register 2                                 | R/W | 0BH               |
| 9E      | N_RSTO (GPIO5)  Control Register                                   | R/W | 20H               |

## REG 06-0BH: Data buffer register 0 - 5
Note: As long as an external power source, battery or backup battery exists, this data will always be saved and will not be affected by power on / off.

The default value is  F0/0F/00/FF/00/00H.

