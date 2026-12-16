# Поле Чудес — Byte-accurate reconstruction

Reverse engineering and source code reconstruction of the original MS-DOS game «Поле Чудес» by Dmitry Bashurov (Arzamas-16).

The goal is to reproduce the original `POLE.EXE` byte for byte using the original compiler toolchain.

## Toolchain

- Borland Turbo Pascal 5.5
- Borland Turbo Assembler (TASM)
- BINOBJ
- Original `EGAVGA.BGI` driver

Source encoding: CP866.

## Build

```bat
BINOBJ EGAVGA.BGI EGAVGA.OBJ EgaVgaDriverProc
TASM RLE.ASM
TPC POLE.PAS
```

## Verification

```bat
FC /B POLE.EXE ORIG.EXE
```

## Credits

Original game by Dmitry Bashurov.

Reconstructed for historical preservation and reverse engineering purposes.