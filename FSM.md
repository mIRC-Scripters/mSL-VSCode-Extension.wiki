# FMS

## Legend

| Simbol | Meaning    P      |
| ------ | ----------------- |
| \n     | LF         P      |
| \x20   | SPACE      P      |
| U      | Unknown character |
| P      | Posible comment   |
| L      | Leading spaces    |
| T      | Trailing spaces   |

## State transition tables

### Containers

|        |  \n   |   /   |   *   |   ;   | \x20  |   a   |   l   |   i   |   s   |   m   |   e   |   n   |   u   |   r   |   w   |   c   |   t   |   p   |   o   |   #   |   U   |
| ------ | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0      |   0   |   1   |   P   |   6   |   L   |   7   |   P   |   P   |   P   |  12   |   P   |   P   |   P   |  16   |   P   |  19   |   P   |   P   |  23   |  26   |   P   |
| 1      |   P   |   P   |   2   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 2      |   3   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |
| 3      |   3   |   2   |   4   |   2   |   3   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |
| 4      |   3   |   5   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |   2   |
| **5**  |   0   |   P   |   P   |   P   |   T   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 6      |   5   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |   6   |
| 7      |   P   |   P   |   P   |   P   |   P   |   P   |   8   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 8      |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   9   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 9      |   P   |   P   |   P   |   P   |   P   |  10   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 10     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  11   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| **11** |   P   |   P   |   P   |   P   |   A   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 12     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  13   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 13     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  14   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 14     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  15   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| **15** |   P   |   P   |   P   |   P   |   M   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 16     |   P   |   P   |   P   |   P   |   P   |  17   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 17     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  18   |   P   |   P   |   P   |   P   |   P   |   P   |
| **18** |   P   |   P   |   P   |   P   |   R   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 19     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  20   |   P   |   P   |   P   |   P   |
| 20     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  21   |   P   |   P   |   P   |   P   |   P   |
| 21     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  22   |   P   |   P   |   P   |
| **22** |   P   |   P   |   P   |   P   |   C   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| 23     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  24   |   P   |   P   |   P   |
| 24     |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |  25   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| **25** |   P   |   P   |   P   |   P   |   E   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |   P   |
| **26** |       |  26   |  26   |  26   |   G   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |  26   |

**Notes:**  

- **A**: indicates that the it should now transition to the alias transition table
- **M**: indicates that the it should now transition to the menu transition table
- **R**: indicates that the it should now transition to the raw transition table
- **E**: indicates that the it should now transition to the events transition table
- **G**: indicates that the it should now transition to the group transition table
