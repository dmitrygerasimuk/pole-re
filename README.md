# Поле Чудес — Byte-accurate reconstruction

Reverse engineering and source code reconstruction of the original MS-DOS game «Поле Чудес»

The goal is to reproduce the original `POLE.EXE` byte for byte using the original compiler toolchain.

## Toolchain

- Borland Turbo Pascal 5.5
- Borland Turbo Assembler (TASM) (3.1 worked fine for me)
- BINOBJ
- Original `EGAVGA.BGI` driver from TP5.5 package

Source encoding: CP866.

## Build

```bat
BINOBJ EGAVGA.BGI EGAVGA.OBJ EgaVgaDriverProc
TASM RLE.ASM
TPC POLE.PAS
```


Original assets can be found here:
 http://old-dos.ru/index.php?page=files&mode=games&do=show&id=776

## Verification

```bat
FC /B POLE.EXE ORIG.EXE
```

## Credits

Original game by Dmitry Bashurov.

Reconstructed for historical preservation and reverse engineering purposes.