# The Machine That Never Ran

- **Category:** Reversing
- **Handout:** `the-machine` (static, stripped Linux x86-64 ELF)
- **Flag:** `BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}`

## Challenge

> A crate of papers came with a mechanical computer: a 5×6 bed of interchangeable geared parts, driven by a single plunger and a wind-up spring. The machine itself is gone — but someone rebuilt it in software.
>
> The attached program is the machine. Run it: it shows a tray that was set up and never wound, and asks for the tray after the spring is wound and allowed to run down. Feed it the correct resting tray and it prints the flag.

The intended path is to reverse the step function (how each geared part reacts when the plunger strikes and how motion spreads to neighbours), simulate 7 turns by hand, and type in the final tray. This writeup takes a shortcut: the binary works out the correct tray itself before comparing it with the input, so we just read it out of memory.

## Initial inspection

| Check | Result |
|---|---|
| Format | ELF64 x86-64, statically linked (musl), stripped, built with clang 22.1.8 / LLD |
| Entry | `0x1002d90` → `__libc_start_main(main = 0x1002dd0, ...)` |
| Interesting strings | `THE MACHINE THAT NEVER RAN`, `Wind the spring %d turns...`, `The plunger strikes cell (%d,%d)...`, `Enter the resting tray: %d lines of %d characters...`, `incorrect`, encoded `BYPASS_CTF{` / `ASS_CTF{` constants |
| Host | Windows, no WSL distro and no Docker running, so the ELF cannot be run directly |

Program output (from emulation):

```text
THE MACHINE THAT NEVER RAN

The tray was set up and never wound. Starting positions:

000231
223222
12032.
223123
3033.0

The plunger strikes cell (2,0) on its marked face, once per turn.
Wind the spring 7 turns and let it run down.
Enter the resting tray: 5 lines of 6 characters (keep '.' for empty cells).
```

## Reading `main` (0x1002dd0)

Disassembled with `objdump -d -M intel`. The structure of `main`:

1. **Load the tray.** Seven `movaps` copy 0x70 bytes from `.rodata` (`0x1000330..0x1000390`) into a global at `0x10085b0`, which is the 5×6 tray with one `uint32` per cell (30 × 4 = 120 bytes, ending at `0x1008628`). A table of row pointers at `0x10003b0` marks which cells are empty (`'.'`).
2. **Print the starting tray** and the three info lines (`cell (2,0)`, `7 turns`, `5 lines of 6`).
3. **Run the machine.** The same block appears 7 times in a row: clear a work buffer at `0x1008630..0x10086a8`, then `call 0x1003780` with `(2, 0, 3, 0, 0, 0)`. That is one plunger strike on cell (row 2, col 0) per turn, and `0x1003780` is the step / propagation routine.
4. **Build the expected answer.** After the 7th turn, SIMD code (`pand` / `packuswb` / `paddb` with constant tables at `0x10001d0..0x1000250`) turns every cell of the final tray into a digit character (`value + '0'`), keeping `'.'` for empty cells, and writes five NUL-terminated 6-character strings to the stack at `rbp-0x50`, `rbp-0x49`, `rbp-0x42`, `rbp-0x3b`, `rbp-0x34`.
5. **Read and check the input.** Five `fgets(buf, 0x40, stdin)` calls, `strcspn(buf, "\n")` to strip the newline, then `strncmp(input_row, expected_row, 6)` for each row. The results are OR'd together.
6. **Decode the flag.** The input bytes go through FNV-1a (`0xcbf29ce484222325` offset basis), which seeds a keystream that decrypts the flag. If every comparison matched it prints the flag, otherwise `incorrect`.

The key point is step 4: the correct resting tray sits in plaintext on the stack at `0x1003327`, before any input is read. We never have to understand `0x1003780`.

## Emulating the ELF with Unicorn

With no Linux environment available, the whole static binary was run in Unicorn (`emu.py`, in this folder):

- Map the `PT_LOAD` segments at their virtual addresses (`0x1000000`), plus a stack and a scratch region for `brk`/`mmap`.
- Build a minimal process stack: `argc = 1`, `argv[0]`, empty `envp`, and an auxv with `AT_PAGESZ` and `AT_RANDOM`.
- Hook the `syscall` instruction and handle what musl needs: `read` (0) / `readv` (19) from a supplied stdin buffer, `write` (1) / `writev` (20) to an output buffer, `arch_prctl` (158) to set `FS_BASE`, `brk` (12), `mmap` (9), `ioctl` (16 → `-ENOTTY`), and `exit` / `exit_group` (60 / 231) to stop.
- Put a code hook on `0x1003327`, the first instruction after the expected strings are built, to dump `rbp-0x50 .. rbp-0x2e` and the final tray at `0x10085b0`.

First run with empty stdin:

```text
EXPECTED b'100331\x00301132\x0022303.\x00222210\x003010.0'
BOARD [1,0,0,3,3,1, 3,0,1,1,3,2, 2,2,3,0,3,0, 2,2,2,2,1,0, 3,0,1,0,0,0]
```

(The board dump shows `0` for the empty cells; the string builder swaps those for `'.'` using the empty-cell map.)

## Resting tray

```text
100331
301132
22303.
222210
3010.0
```

## Getting the flag

Feeding those five lines back as stdin through the same emulator:

```text
python -I emu.py the-machine '100331\n301132\n22303.\n222210\n3010.0\n'
```

```text
Enter the resting tray: 5 lines of 6 characters (keep '.' for empty cells).

BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}
```

Because the flag decryption is keyed by an FNV hash of the input, it only works with the exact correct tray. Getting a valid flag out of the binary confirms the tray.

## Takeaways

- A "simulate this machine" check often runs the simulation itself to get the reference answer. If it does that before reading input, the reference can be read from memory and the rules never need reversing.
- Unicorn plus about 15 syscalls is enough to run a static musl ELF on a host with no Linux environment.
- Flag: `BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}`
