# Pin Plan

This keyboard needs 19 GPIO pins:

```text
6 rows + 13 columns = 19 GPIO
```

The current overlay assumes a 6-row by 13-column physical layout:

```text
R0: K00 K01 K02 K03 K04 K05 K06 K07 K08 K09 K10 K11 K12
R1: K13 K14 K15 K16 K17 K18 K19 K20 K21 K22 K23 K24 K25
R2: K26 K27 K28 K29 K30 K31 K32 K33 K34 K35 K36 K37 K38
R3: K39 K40 K41 K42 K43 K44 K45 K46 K47 K48 K49 K50 K51
R4: K52 K53 K54 K55 K56 K57 K58 K59 K60 K61 K62 K63 K64
R5: K65 K66 K67 K68 K69 K70 K71 K72 K73 K74 K75 K76 K77
```

## Default Example Mapping

The example `matrix13x6.overlay` uses:

```text
Rows:
  R0 -> &pro_micro 0
  R1 -> &pro_micro 1
  R2 -> &pro_micro 2
  R3 -> &pro_micro 3
  R4 -> &pro_micro 4
  R5 -> &pro_micro 5

Columns:
  C0  -> &pro_micro 6
  C1  -> &pro_micro 7
  C2  -> &pro_micro 8
  C3  -> &pro_micro 9
  C4  -> &pro_micro 10
  C5  -> &pro_micro 16
  C6  -> &pro_micro 14
  C7  -> &pro_micro 15
  C8  -> &pro_micro 18
  C9  -> &pro_micro 19
  C10 -> &pro_micro 20
  C11 -> &pro_micro 21
  C12 -> &gpio1 7
```

`&gpio1 7` is a board-specific direct nRF52840 GPIO example. Replace it with the real extra pad on your controller.

## Notes

- If your controller only exposes the standard Pro Micro edge pins, it may not have enough pins for direct 13x6.
- Keep any two spare GPIOs for I2C if you want OLED or GPIO expansion later.
- If many keys trigger incorrectly, check diode direction before changing the keymap.

