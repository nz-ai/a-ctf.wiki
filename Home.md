`#!/usr/bin/env python3`
`"""Recover the flag by diffing the challenge image against the pristine original."""`
`import sys`
`from PIL import Image`

`orig  = Image.open(sys.argv[1]).convert("RGB").tobytes()`
`stego = Image.open(sys.argv[2]).convert("RGB").tobytes()`

`bits = "".join(str((a ^ b) & 1) for a, b in zip(orig, stego))`
`out = bytearray()`
`for i in range(0, len(bits) - 7, 8):`
    `byte = int(bits[i:i+8], 2)`
    `if byte == 0:`
        `break`
    `out.append(byte)`
`print(bytes(out).decode(errors="replace"))`
