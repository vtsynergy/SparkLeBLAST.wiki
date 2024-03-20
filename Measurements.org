| env               | fs    | exe    | t (arm) | t (x86) |
|-------------------+-------+--------+---------+---------|
| container         | dist  | makedb | 51s     |         |
| native            | local | makedb | 64s     | 10s     |
|-------------------+-------+--------+---------+---------|
| container         | dist  | blastp | 1m25s   |         |
| container         | local | blastp | 1m25s   |         |
|-------------------+-------+--------+---------+---------|
| native            | local | blastp | 2m48s   | 6s      |
| native(1)         | dist  | blastp | ~250s   |         |
| llvm15            | dist  | blastp | 1m14s   |         |
| 24.04             | dist  | blastp | 1m45s   |         |
|-------------------+-------+--------+---------+---------|
| graviton (1core)  |       | blastp | 1m31s   |         |
| graviton (48core) |       | blastp | 10s     |         |
|-------------------+-------+--------+---------+---------|
| ookami            |       | blastp |         |         |
