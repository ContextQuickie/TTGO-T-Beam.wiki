Default Value : 0x00

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Timer expired IRQ status                                           | R/W | 0                 |
| 6:3     | Reserved, unchangeable                                             | R/W | 0                 |
| 2       | GPIO2 input edge trigger IRQ status                                | R/W | 0                 |
| 1       | GPIO1 input edge trigger IRQ status                                | R/W | 0                 |
| 0       | GPIO0 input edge trigger IRQ status                                | R/W | 0                 |

Note: Writing 1 to all corresponding bits in the IRQ status register will clear the corresponding status.