# TryHackMe SQ2: Box Office (writeup)

**Room:** [TryHackMe | SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)  
**Event:** Advent of Cyber 2026, Side Quest 2   
**Difficulty:** Medium

This writeup shows how I solved the challenge, including the dead ends. It contains no flag, password or hash.

## The challenge

- One file, `yeti.mp4`, and no target machine.
- The flag format is `ABC-DEFGH`, not the usual `THM{...}`.
- The challenge says to press play first, and its poem says the message hides a part, so "look deep within".

Your downloaded file may have a different name. Rename your copy to `yeti.mp4`, and work in an empty folder.

## 1. First look

```bash
file yeti.mp4
ls -l yeti.mp4
exiftool -ee -G3 -a -u yeti.mp4
```

It is a normal MP4: 1920x1080, about 46 seconds, under 10 MB. The metadata gave me nothing useful.

## 2. Dead ends

**Dead end 1: metadata.** ExifTool showed only ordinary video properties.

**Dead end 2: building the ELF from the end of the file only.** I found a long hex string and code near the end of the video, and joined them with this script:

```python
from pathlib import Path
import re

data = Path("yeti.mp4").read_bytes()[-7479:]
match = re.search(rb"([0-9a-fA-F]{128})\n\n", data)
header = bytes.fromhex(match.group(1).decode())
Path("recovered.elf").write_bytes(header + data[match.end():])
```

```bash
readelf -h recovered.elf
xxd -g 1 recovered.elf | tail -n 60
```

`readelf` failed: the program header was said to start at byte 9,846,238, but my file had only 7,208 bytes.

**Dead end 3: searching for strings.**

```bash
strings -a -n 4 recovered.elf | grep -iE 'flag|key|password|secret|[A-Z]{3}-[A-Z]{5}'
```

No result.

**Dead end 4: Python typed into zsh.** It gave `parse error near ')'`. Python code has to go in a `.py` file.

**Dead end 5: copying matching bytes.** That impossible offset did exist inside the video:

```bash
xxd -g 1 -s 9846238 -l 56 yeti.mp4
xxd -g 1 -s 64 -l 56 recovered.elf
```

The 56 bytes were identical. Writing them into `recovered.elf` again changed nothing, but it was the key clue: the offset belongs to the **whole video**.

## 3. The clue at the end of the video

```bash
grep -abo 'A video I leave' yeti.mp4
tail -c 7487 yeti.mp4 | head -c 420
```

A short note sits in the last `free` box, which video players ignore. It says that films become fangs: strike the head from the reel, overwrite sixty-four runes, and an elf wakes. A string of 128 hex characters follows.

- 128 hex characters are 64 bytes, the size of an ELF64 header.
- The hex starts with `7f454c46`, the ELF magic number.
- "Strike the head" means replace the **first 64 bytes of the video**.

## 4. Rebuild the ELF

Save as `rebuild.py`:

```python
from pathlib import Path
import re

video = Path("yeti.mp4").read_bytes()
match = re.search(rb"([0-9a-f]{128})\n\n", video[-7500:])
header = bytes.fromhex(match.group(1).decode())
Path("full.elf").write_bytes(header + video[64:])   # overwrite first 64 bytes
```

```bash
python3 rebuild.py
file full.elf
readelf -h full.elf
readelf -lW full.elf
```

This time there are no errors. One LOAD segment starts at address `0x400000`, its size equals the size of the video, and the entry point is `0xd63e16`. The same file is both a video and a program.

## 5. Read the code without running it

```bash
objdump -D -b binary -mi386:x86-64 -Mintel \
  --adjust-vma=0x400000 \
  --start-address=0xd63e16 --stop-address=0xd64ec4 \
  full.elf > code.asm
less code.asm
```

| What I found in `code.asm` | Meaning |
| --- | --- |
| `syscall` with `0x5402` | the terminal reads single key presses, so it is a game |
| loop limits `0x4c` and `0x1c` | a map 76 wide and 28 tall |
| compare with `0x40` and with a to z | `@` is the player, lowercase letters are crates |
| compare with `0x23` | `#` is a wall |
| compares with w, a, s, d, u, z, r, q | move, undo, reset and quit |
| `xor` loops with changing keys | the map and messages are hidden |

## 6. Decode the map and messages

The addresses, keys and lengths come from the assembly. Save as `decode.py`:

```python
from pathlib import Path
d = Path("full.elf").read_bytes()

def at(addr, n):                    # virtual address -> bytes in the file
    return d[addr - 0x400000 : addr - 0x400000 + n]

def rolling(addr, n):               # XOR key: 0x5a, then +0x6d per byte
    return bytes(b ^ ((0x5a + 0x6d * i) & 0xff) for i, b in enumerate(at(addr, n)))

print("MAP")
for y in range(28):
    raw = at(0xd65176 + y * 76, 76)
    print("".join(chr(b ^ ((0x0b*x + 0x1d*y + 0x37) & 0xff)) for x, b in enumerate(raw)))

print("MESSAGES")
print(rolling(0xd65056, 0x3b))
print(rolling(0xd64fd6, 0x32))
print(rolling(0xd65016, 0x35))
print(rolling(0xd64f96, 0x29))
```

```bash
python3 decode.py
```

It shows a crate-pushing (Sokoban) map with a row of lettered tiles. The messages say to push crates A, B, C and D onto letter tiles, with their final positions in left-to-right order.

## 7. Solve the puzzle

I used my own Python script to solve it. I am not sharing the whole solver, only the idea.

**Hints**

- Treat the player and the four crates as one "state".
- Use a breadth-first search: try all four moves from every new state.
- Apply the same wall and pushing rules as the game, and skip states you have already seen.
- Check each state against the two rules in the messages.
- Compare the shape of the tile row with the flag format.

## Lessons learned

- One file can be valid in two formats. This is a **polyglot**.
- An impossible offset usually means the file was cut wrongly.
- When `strings` finds nothing, read the code that uses the data.
- A puzzle with clear rules can be solved by a search program.
- Unknown programs can be analysed without running them.

**Author:** Faria Umeed Shah
