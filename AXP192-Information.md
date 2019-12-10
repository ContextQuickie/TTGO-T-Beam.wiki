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
| 23      | DC-DC2 电压设置寄存器                          | R/W | 16H               |
| 25      | DC-DC2 电压斜率参数设置寄存器                   | R/W | 00H               |
| 26      | DC-DC1 电压设置寄存器                          | R/W | 68H               |
| 27      | DC-DC3 电压设置寄存器                          | R/W | 48H               |
| 28      | LDO2/3 电压设置寄存器                          | R/W | CFH               |
| 30      | VBUS-IPSOUT 通路设置寄存器                     | R/W | 60H               |
| 31      | V OFF 关机电压设置寄存器                       | R/W | X3H               |
| 32      | 关机、电池检测、CHGLED 控制寄存器               | R/W | 46H               |
| 33      | 充电控制寄存器 1                               | R/W | C8H               |
| 34      | 充电控制寄存器 2                               | R/W | 41H               |
| 35      | 备用电池充电控制寄存器                          | R/W | 22H                 |
| 36      | PEK 参数设置寄存器                             | R/W | 5DH               |
| 37      | DCDC 转换器工作频率设置寄存器                   | R/W | 08H               |
| 38      | 电池充电低温报警设置寄存器                      | R/W | A5H               |
| 39      | 电池充电高温报警设置寄存器                      | R/W | 1FH               |
| 3A      | APS 低电 Level1 设置寄存器                     | R/W | 68H               |
| 3B      | APS 低电 Level2 设置寄存器                     | R/W | 5FH               |
| 3C      | 电池放电低温报警设置寄存器                      | R/W | FCH               |
| 3D      | 电池放电高温报警设置寄存器                      | R/W | 16H               |
| 80      | DCDC 工作模式设置寄存器                        | R/W | E0H               |
| 82      | ADC 使能设置寄存器 1                           | R/W | 83H               |
| 83      | ADC 使能设置寄存器 2                           | R/W | 80H               |
| 84      | ADC  采样率设置，TS pin 控制寄存器              |  R/W | 32H               |
| 85      | GPIO [3:0]输入范围设置寄存器                   |  R/W | X0H               |
| 86      | GPIO1 ADC IRQ 上升沿门限设置                   |  R/W | FFH               |
| 87      | GPIO1 ADC IRQ 下降沿门限设置                   | R/W | 00H               |
| 8A      | 定时器控制寄存器                               |  R/W | 00H               |
| 8B      | VBUS 监测设置寄存器                            |  R/W | 00H               |
| 8F      | 过温关机控制寄存器                              |  R/W | 01H               |

### Group 2, GPIO control class
| Address | Description                                   | R/W | Default Value     |
|---------|-----------------------------------------------|-----|-------------------|
| 90      | GPIO0 Control Register                        | R/W | 07H               |
| 91      | GPIO0 LDO Mode output voltage setting register| R/W | A0H               |
| 92      | GPIO1 Control Register                        | R/W | 07H               |
| 93      | GPIO2 Control Register                        | R/W | 07H               |
| 94      | GPIO[2:0] Signal Status Register              | R/W | 00H               |
| 95      | GPIO[4:3] Features Control Register           | R/W | 00H               |
| 96      | GPIO[4:3] Signal Status Register              | R/W | 00H               |
| 97      | GPIO[2:0] Drop Down Control Register          | R/W | 00H               |
| 98      | PWM1 Frequency Setting Register               | R/W | 00H               |
| 99      | PWM1 Duty Cycle Setting Register 1            | R/W | 16H               |
| 9A      | PWM1 Duty Cycle Setting Register 2            | R/W | 0BH               |
| 9B      | PWM2  Frequency Setting Register              | R/W | 00H               |
| 9C      | PWM2 Duty Cycle Setting Register 1            | R/W | 16H               |
| 9D      | PWM2 Duty Cycle Setting Register 2            | R/W | 0BH               |
| 9E      | N_RSTO (GPIO5)  Control Register              | R/W | 20H               |

## REG 06-0BH: Data buffer register 0 - 5
Note: As long as an external power source, battery or backup battery exists, this data will always be saved and will not be affected by power on / off.

The default value is  F0/0F/00/FF/00/00H.

