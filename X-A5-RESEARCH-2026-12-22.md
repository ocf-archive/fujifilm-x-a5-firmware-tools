> Hi! Thank you for this research. I want to modify my X-A5, and your repository is an excellent starting point. If I have anything to add, I will definitely let you know.

# Fujifilm X-A5 firmware research notes (2026-12-22)

Static analysis of the public `FWUP0016.DAT` image in this repository. No camera was disassembled, modified, or flashed. Only public files, local unpacking/decompilation, Ghidra 12.2, and the `open-camera-firmware` / `fffw` research tooling were used.

## Container and sections

`FWUP0016.DAT` uses the Fujifilm plaintext `LENGTH=` multi-section container with 32-bit byte-sum checksums. It contains five sections:

- `section_00`: 7,721,472 bytes, labels `IPL PTBL SUB1 ND1`. Contains the `@DFI` header and two compressed load blocks.
- `section_01`: 131,072 bytes, ARM IPL / `.DFI` loader (`@VRIXZ01`, `PURENAND`, `RELEASE_BUILD`, build date 2018-08-21).
- `section_02`: 4,096 bytes, `@PEI` address/size table.
- `section_03`: 23,544 bytes, `@DFI` named `SUB1`, ARM code with uITRON service strings (`semaphore`, `eventflag`, `mailbox`, `memorypool`, `inittsk`).
- `section_04`: 14,149,120 bytes, UI/resources, UTF-16 menu strings and `FDL Font` chunks; no ARM code found.

Note on checksums: the apparent mismatch for `section_04` is a parser alignment issue. Counting from offset `0xF8` gives the expected sum for that section, so the data itself is intact.

## IPL and `@DFI` loader

Decompilation of `section_01` (`FUN_00006538`) shows a `@DFI` loader that reads a 0x200-byte header and processes fill and load records. For `section_00` the derived entries are:

- **Module 1:** unpacked size `0x831000`, packed size `0x57E72E`, load address `0xC0000000` (main image).
- **Module 2:** unpacked size `0x4AA00` (305,664 bytes), packed size `0x201E5`, load address `0xC0831000` (UI/resource module, located in the apparent gap after module 1).
- **Fill record:** `0x2CFC08` bytes at `0xC0D6E800` (zero-initialized area).

`FUN_00006C48` configures the hardware loader/DMA and cache synchronization; it does not perform software decryption or an additional compression layer. Blocks are compressed with LZSS10 (the Okumura-style LZSS profile used for `@DFI` chunks on X-A5/X-A7 in `fffw`).

## Decoded modules

- **Main image at `0xC0000000`:** 8,589,312 bytes after LZSS10 decoding and dropping one leading byte for instruction alignment. Contains ARM and Thumb-2 code, readable strings such as `AFT:SetFocus`, `BEF:SetFocus`, `AFT:AcqMovW`, `AFT:monit_ae`, `AFT:Change`, `TriggerMovie_Normal`, `MT_WriteMovieInfo`, `USB PTP Camera`, and `BrEdrRemote`.
- **Second module at `0xC0831000`:** decodes to UI/resource data with film-simulation names (`ClassicChrome`, `Neg. Hi`, `Sepia`, `FUJIFILM`, `WAITEND`, `WLAN`) and contains no significant ARM code.

## PTP observations

- A standard PTP operation/property table is found near `0x5F2774`: operations `0x1001..0x101B`, `0x9801..0x9805`, `0x900C/0D/1D`, properties `0x5005/5007/500A/5010`, `0xD407/D406/D303`.
- Vendor operations `0x9020/0x9026/0x9027/0x902B` are not in that table.
- No 32-bit constant `0x9026` was found in the main image; there are also no direct literal-pool or `MOVW/MOVT` references to the focus strings or the PTP table from the recovered Thumb-2 functions.
- Six data words in the `0x20xxxx` region point into the PTP-table area (`0x200EC4`, `0x207730`, `0x2094E0`, `0x20B514`, `0x20BDA0`, `0x20E90C`), but they look like descriptor/table data rather than code.
- The vendor PTP dispatcher was not localized. Possible reasons: indirect dispatch/tables, functions without standard `PUSH.W` prologues, or code not recognized by the current Ghidra import.

## Ghidra notes

- Ghidra 12.2 imported the main image as `ARM:LE:32:Cortex` at base `0xC0000000`.
- Automatic analysis found 411 functions. Creating functions from every `STMDB`/`PUSH` candidate produced many false positives; those should not be treated as real functions.
- The image contains real Thumb-2 code: among 1,919 `PUSH.W` candidates, 224 produced long continuous candidates (the largest, `0x7F1944`, gave 437 instructions). The decompiler still reports `bad instruction data` on many functions because of mixed code/data and overlapping candidates.
- `section_03` (`SUB1`) was imported separately: 121 real ARM functions, uITRON module, no PTP strings or opcode constants.

## PTP debug commands and next step

Public Fuji reverse-engineering notes mention vendor debug opcodes `0x9028` (ReadMemory), `0x9029` (WriteMemory), and `0x902A` (ExecCode) for patched/debug firmware. `0x9029`/`0x902A` were not used or implemented here.

A read-only diagnostic APK (Fuji ReadTest 0.1.1) was tested on the camera on 2026-12-22 (Xiaomi 2312CRAD3C, API 33, Wi-Fi connection):

- `connect rc=0`, camera `X-A5`, state `11`, remote `0x20003`, `startLiveview rc=0`, state `6`;
- `0x902B` capabilities returned 360 bytes; `D212` returned 134 bytes;
- `0x9028` ReadMemory at `0xC0000000`, length 64 returned `rc=-8197` = PTP response `-0x2005` (Operation Not Supported);
- the package stopped after the first error and disconnect was clean; no hang or camera reset was required.

Conclusion: the stock X-A5 does not expose `0x9028` ReadMemory over Wi-Fi PTP/IP. This rules out a software RAM dump through that command; a RAM dump would require hardware access, USB debugging, or a patched debug firmware, none of which are available for this camera yet.

Suggested next steps:

1. `0x9028` is closed on the stock camera; do not send `0x9029` or `0x902A` on it.
2. Continue static analysis of the real Thumb-2 call graph and descriptor tables.
3. A RAM dump now requires hardware access, USB debugging, or patched debug firmware, none of which is available yet.
4. Before any firmware write: only with a second camera or a verified recovery method.
