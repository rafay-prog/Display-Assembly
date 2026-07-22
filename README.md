# Hex Word → 4-Character Hex Digit Display (8086 Assembly)

## Overview
This program does the **reverse** of the earlier input programs: instead of reading digits from the user and packing them into a word, it takes an already-stored hex word (`VAR1 = 0EC3FH`) and **prints it out as 4 readable hex characters** (`E`, `C`, `3`, `F`), most significant nibble first.

It extracts each nibble using bit rotation tricks (`ROL`/`ROR`) rather than shifting/masking with `AND`.

## Structure

### `.DATA`
| Variable | Purpose |
|---|---|
| `VAR1` | The hex word to display — initialized to `0EC3FH` |
| `MSG1` | Prompt string: `"HEXADECIMAL NUMBER IS:$"` |

### `MAIN PROC`
1. Sets `DS` to the data segment.
2. Pushes `VAR1` onto the stack — this is the parameter passed to `OUTPUT`.
3. Prints `MSG1` using `INT 21H, AH=9H`.
4. Calls `OUTPUT`, which prints the 4 hex characters of `VAR1` one by one.
5. Exits to DOS (`INT 21H`, `AH=4CH`).

### `OUTPUT PROC`
Reads the pushed word off the stack and prints its 4 nibbles as hex characters.

**Setup:**
- `PUSH BP` / `MOV BP,SP` creates a stack frame.
- `MOV AX,[BP+4]` retrieves the parameter (`VAR1`). The offset is `+4` because `[BP+0]` holds the saved `BP`, and `[BP+2]` holds the return address pushed by `CALL` — the actual parameter sits above both, at `[BP+4]`.
- `MOV CX,4` — loop once per hex digit.

**Per-digit loop (`ITERATE`), repeated 4 times:**

1. **`ROL AX,4H`** — rotates the whole 16-bit `AX` left by one nibble (4 bits). This cycles the next digit-to-print into the *low* nibble of `AL` while preserving all other digits (rotated, not lost) for later iterations.

2. **Isolate the target nibble into `BH`:**
   ```
   XOR BX,BX      ; clear BX
   MOV BL,AL      ; BL = low byte of AX (contains the nibble we want, in its low nibble)
   ROR BX,4H      ; rotate BX right one nibble — moves that nibble into BH's low nibble... 
   XOR BL,BL      ; ...then clear BL to discard the leftover
   ROR BX,4H      ; rotate again — the nibble now sits in BH
   ```
   After these four instructions, `BH` holds the single hex nibble to print (`0`–`F`), and `BL` is `0`.

3. **Convert the nibble to its ASCII character:**
   ```
   CMP BH,0AH
   JS NUM          ; if nibble < 10 → it's a decimal digit
   ADD BH,37H      ; nibble 10–15 → 'A'–'F'  (0AH+37H = 41H = 'A', etc.)
   JMP EXIT
   NUM:
   ADD BH,30H      ; nibble 0–9   → '0'–'9'
   EXIT:
   MOV DL,BH       ; character to print goes into DL
   ```
   (Note: `JS` here works as a "less than 10" check only because nibble values 0–15 are all small positive numbers — well below the sign-bit threshold — so `CMP BH,0AH` followed by `JS` reliably detects `BH < 0AH`.)

4. **Print the character and restore `AX` for the next iteration:**
   ```
   MOV BX,AX      ; stash current AX (state of remaining nibbles) in BX
   MOV AH,2H
   INT 21H        ; DOS: print character in DL
   MOV AX,BX      ; restore AX — INT 21H,AH=2H clobbers AH, so this rebuilds it
   ```

5. **`LOOP ITERATE`** repeats for the next nibble. After 4 iterations, `AX` has been rotated a full 16 bits and is back to its original value.

**Cleanup:** `POP BP` / `RET` returns to `MAIN`.

## Example Run
```
VAR1 = 0EC3FH
Output printed: HEXADECIMAL NUMBER IS:EC3F
```
Digit-by-digit trace:

| Iteration | Nibble extracted | ASCII printed |
|---|---|---|
| 1 | `E` | `E` |
| 2 | `C` | `C` |
| 3 | `3` | `3` |
| 4 | `F` | `F` |

## Notes
- **`MSG1` is declared with `DW`, not `DB`.** As in the previous version, a multi-character string literal needs byte-sized storage (`DB`) to print correctly with `INT 21H, AH=9H`. This should be:
  ```asm
  MSG1 DB 'HEXADECIMAL NUMBER IS:$'
  ```
- **The pushed parameter is never popped by the caller.** `MAIN` does `PUSH AX` before `CALL OUTPUT`, but nothing after the call removes that word from the stack (`OUTPUT` only pops `BP`, not the parameter). Since the program exits shortly afterward this is harmless here, but it's a caller-cleanup convention that would leak stack space if `OUTPUT` were called more than once or the program continued running.
- The nibble-extraction method (rotate into `BX`, clear the unwanted byte, rotate again) is a clever way to isolate a nibble without `AND`/masking, but it does mean each digit costs 4 extra instructions compared to a simpler `AND AL,0FH` approach.
