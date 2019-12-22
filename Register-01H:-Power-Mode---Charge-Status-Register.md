Default Value : n/a

| Bit     | Description                                                        | R/W | Default Value     |
|---------|--------------------------------------------------------------------|-----|-------------------|
| 7       | Indicates if AXP192 is over temperature<br>0: No over temperature<br>1: Over temperature | R   | X         |
| 6       | Charge indication<br>0: Not charging or charging completed<br>1: Charging                | R   | X         |
| 5       | Battery presence status indication<br>0: No battery connected to AXP192<br>1: Battery connected to AXP192 | R | X|
| 4       | Reserved, unchangeable                                             | R   | X                 |
| 3       | Indicates whether the battery enters activation mode<br>0: Not in battery activation mode<br>1: In battery activation mode | R   | X                 |
| 2       | Indicates whether the charging current is less than the desired current<br>0: The actual charging current is equal to the expected current<br>1: The actual charging current is less than the expected current | R   | X                 |
| 1       | AXP192 power on / off mode indication<br>0: Mode A<br>1: Mode B    | R   | X                 |
| 0       | Reserved, unchangeable                                             | R   | X                 |
