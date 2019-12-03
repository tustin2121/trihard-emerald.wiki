Since TriHard Emerald is built from source instead of modifying a binary ROM, cheat codes for Vanilla Emerald will not work when used with TriHard Emerald. As such, here are some common cheat codes which are created to work with THE.

GameShark (v1) and ActionReplay MAX (v3) codes are provided where possible. (Codes created using [this online tool](https://gamehacking.org/system/gba))

------------------
# v1.0.11

### Skip All Battles
A built-in debugging feature of THE, enabled via a single bit. The first line is a version check.
```
GS/v1
D2020002 0000AA50
02020012 00000001

AR/v3
92220002 0000AA50
02020012 00000001
```

### Walk-through-walls
Modifies the collision checking code so that map collisions are ignored. Elevation differences and edges of the map are still checked, however.
```
GS/v1
60129984 00002000

AR/v3
00000000 1804A661
00002000 00000000
```
