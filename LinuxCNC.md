## LinuxCNC (analog out)

Laser connected by:
| Name | Direction | LinuxCNC signal-name                             | Description |
| -------- | ----- |------------------------------------------------- | ----------- |
| LaserPowerEnabel | Out | motion.digital-out-00 | Switch on/off laser Power supply |
| LaserPowerOK | In | motion.digital-in-00 | is high when laser is ready to run |
| LaserPower | A-Out | motion.analog-out-00 | laser power 0..100 |

| Setting Name                 | Setting Value                                                |
| ---------------------------- | ------------------------------------------------------------ |
| `Name of this GCode setting` |  |
| `Init code`                  | M65 P0{NL}M68 E0 Q0{NL}G90 G21{NL}(Wait Laser ready){NL}M64 P0{NL}M66 P0 L3 Q999 |
| `Post code`                  | M65 P0{NL}M68 E0 Q0{NL}M2 |
| `Start of line code`         | (Scanline {SCNL}, move dir {PDIR}){NL}G0 X{XPOS} Y{YPOS} |
| `Power level change code`    | G1 X{XPOS} Y{YPOS} M67 E0 Q0{POWT} F{PCMT}|
| `Laser ON command`           | {FEED} |
| `Laser OFF command`          | 20000 |
| `Laser on threshold`         | 254 |
| `engraving feed rate`        | 5000 |
| `Minimum laser power value`  | 0 |
| `Maximum laser power value`  | 100 |
| `Distance for acceleration`  | 10 |