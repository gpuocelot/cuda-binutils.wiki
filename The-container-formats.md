# The container formats: the cubin and the fatbin

Two containers carry NVIDIA's device code, and both have to be read before
the code inside them can be: the **cubin**, an ELF object of machine type
`EM_CUDA`, and the **fatbin**, a small position-independent container of
cubins and PTX images.  The fork reads both — a cubin as a first-class BFD
ELF target, a fatbin as a read-only container target — and this page
specifies the two formats: what identifies them, how their headers are
laid out, what their sections, symbols and relocations mean, and which
parts of them are still unexplained.

The facts below were read out of NVIDIA-proprietary headers and driver code
and verified against images collected for the measurement; they are an
independent description of the on-disk formats, not a copy of NVIDIA's
code, and the fork defines its own constants and structures for them.

The corpus referred to throughout is the set of GPU images collected for
measurement: the cubins of every architecture NVIDIA has published an
encoding for, plus the Blackwell fixtures.

## Part one — the cubin (EM_CUDA)

Status: research draft, derived from the CUDA driver/toolkit sources and
verified against 542 cubins collected for the measurement (see Appendix A).

Provenance and licensing: the facts below were read out of NVIDIA-proprietary
headers and driver code (the toolkit's internal ELF definitions and its own
readelf implementation). The text here is an independent
description of the on-disk format; no NVIDIA code or comments are reproduced.
A GPL implementation (binutils) must define its own constants and structures
(for example `include/elf/nvidia.h`, `bfd/elf64-nvidia.c`), not copy the
NVIDIA headers.

### 1. Identification

A cubin is a normal ELF object with:

| Field | Value |
|---|---|
| `EI_MAG0..3` | `7f 45 4c 46` |
| `EI_CLASS` | `ELFCLASS32` (1) or `ELFCLASS64` (2) — both occur for every SM |
| `EI_DATA` | `ELFDATA2LSB` (1) only; no big-endian cubins |
| `EI_VERSION` | `EV_CURRENT` (1) |
| `EI_OSABI` | ABI-7: `ELFOSABI_CUDA` = **0x33** (51). ABI-8: **0x41** (65). See §1.1. |
| `EI_ABIVERSION` | ABI-7: 0..7, the corpus uses 7. ABI-8: **8**. See §1.1. |
| `e_type` | `ET_REL` (1) for nvasm/hand-written SASS, `ET_EXEC` (2) for compiler output. Both are loadable; do not reject either. |
| `e_machine` | `EM_CUDA` = **190** |
| `e_version` | ABI-7: **CUDA toolkit version × 10**, not `EV_CURRENT`. Observed: 70, 75, 85, 111, 115, 116 (= 7.0 … 11.6). The driver compares it against thresholds such as `100` and `110`. ABI-8: **1**. See §1.1. |
| `e_entry` | 0 in observed files |
| `e_flags` | SM + ABI flags, see §2 |
| `e_ehsize` | 52 (ELF32) / 64 (ELF64) |
| `e_phentsize` | 32 / 56; `e_phnum` usually 0 |
| `e_shentsize` | 40 / 64 |
| `e_shnum == 0` | extended numbering: real count is `sh_size` of section 0 |
| `e_shstrndx == 0xffff` | extended numbering: real index is `sh_link` of section 0 |

#### 1.1 ABI-7 versus ABI-8 [verified against samples]

Two header conventions exist in the wild.  Everything else in this document
describes ABI-7 unless a paragraph says otherwise.

**Provenance of the labels.**  The ABI-7/ABI-8 *shapes* below are verified
against the images collected for the measurement — the corpus, the set of GPU
images the fork is measured on (the sm_20..sm_90 cubins are all ABI-7; the
sm_1xx Blackwell fixtures are ABI-8).  The toolkit-version labels in the column headings are **not
derivable from the corpus** — an ABI-8 cubin carries `e_version = 1` and no
toolkit number — they come from the toolchains that produced the fixtures
(CUDA 11.5 for the corpus, CUDA 12.9/13.5 for the Blackwell fixtures).
Treat the numeric boundary as inferred (I), not verified (V); the rest of
this document does not otherwise depend on it, because readers must dispatch on
`EI_OSABI`/`EI_ABIVERSION`.

| Field | ABI-7 (observed: CUDA 11.5 fixtures) | ABI-8 (observed: CUDA 12.9/13.5 fixtures) |
|---|---|---|
| `EI_OSABI` | 0x33 | **0x41** |
| `EI_ABIVERSION` | 7 | **8** |
| `e_version` | toolkit version × 10 (0x73 = 11.5) | **1** |
| SM location in `e_flags` | bits 0..7 | **bits 8..15** |
| virtual/PTX SM | bits 16..23 | not observed (0) |
| `e_flags` high bits | 0x400 = 64-bit addressing | 0x06000000 seen |

Evidence from the committed ABI-8 samples:

The header fields of the Blackwell fixtures read as follows:

```
sm_100a  OSABI=0x41 ABIVER=8 e_version=0x1 e_flags=0x0600640a SM[8..15]=100
sm_103a  OSABI=0x41 ABIVER=8 e_version=0x1 e_flags=0x0600670a SM[8..15]=103
sm_120   OSABI=0x41 ABIVER=8 e_version=0x1 e_flags=0x06007802 SM[8..15]=120
sm_121a  OSABI=0x41 ABIVER=8 e_version=0x1 e_flags=0x0600790a SM[8..15]=121
sm_90a   OSABI=0x33 ABIVER=7 e_version=0x81 e_flags=0x005a0d5a SM[8..15]=13
```

In ABI-8 the low byte of `e_flags` is not the SM: it is 0x0a for
sm_100a/103a/121a and 0x02 for sm_120.  Its meaning is not established here;
do not read the SM from it.

The sm_90a Blackwell fixture is ABI-7 (`0x33`/7/`e_version` 0x81, SM in bits
0..7 = 90) even though it sits with the Blackwell fixtures.  That is
**one observation (n=1)** that the ABI is chosen by the producing toolchain,
not by the architecture; it is consistent with an ABI-8 sm_90a cubin being
possible, but the corpus does not contain one and the claim is therefore
recorded as an observation, not a rule.

A reader should therefore dispatch on `EI_OSABI`/`EI_ABIVERSION`, not on
`e_version` and not on the architecture.

`EI_ABIVERSION` values:

| Value | Meaning |
|---|---|
| 0 | 16-bit `ctaid.x` |
| 1 | 32-bit `ctaid.x` |
| 2 | relocations in DWARF |
| 3 | Fermi ABI |
| 4 | syscall support |
| 5 | updated Fermi/Kepler ABI |
| 6 | revised r16–r19 |
| 7 | runtime JIT link / latest (ABI-7 form) |
| 8 | ABI-8 header form: SM moves to `e_flags[8..15]`, `e_version` becomes 1, `EI_OSABI` 0x41 (see §1.1) |

The class (32 vs 64 bit ELF) and `EF_CUDA_64BIT_ADDRESS` are independent: a
64-bit ELF can carry 32-bit device addresses and vice versa.

### 2. `e_flags`

ABI-7 (the layout used by every cubin of the corpus):

```
bits  0..7   SASS SM version          (20, 30, 32, ..., 90)
bits  8..11  ABI option bits
bits 16..23  virtual/PTX SM version   (same encoding as bits 0..7)
```

ABI-8 (`EI_OSABI`/`EI_ABIVERSION` 0x41/8) moves the SM:

```
bits  0..7   not the SM (observed 0x0a, 0x02); meaning unknown
bits  8..15  SASS SM version          (100, 103, 120, 121 in the corpus)
bits 16..23  zero in observed samples
bits 24..31  0x06 in observed samples
```

ABI option bits:

| Bit | Name | Meaning |
|---|---|---|
| 0x100 | TEXMODE_UNIFIED | unified texture/sampler mode |
| 0x200 | TEXMODE_INDEPENDENT | independent texture and sampler slots |
| 0x400 | 64BIT_ADDRESS | pointers are 64-bit in the ABI |
| 0x800 | SW_1729687 | legacy (Pascal texture WAR); deprecated |
| 0x1000 | SW_1729687_v2 | legacy/deprecated |

Helpers: `SM = flags & 0xff`, `VIRTUAL_SM = (flags >> 16) & 0xff`.
ABI-7 SM values seen in the corpus: 20, 30, 32, 35, 50, 53, 60, 62, 70,
72, 75, 80, 86, 87, 88, 90.  Values above 87 are not in the driver header
snapshot but follow the same encoding.  Typical observed flags: `0x140114`
(sm_20, unified, 32-bit), `0x320532` (sm_50, unified, 64-bit), `0x5a055a`
(sm_90, unified, 64-bit).

ABI-8 SM values seen in the Blackwell fixtures: 100, 103, 120, 121, encoded in
bits 8..15 (`0x0600640a`, `0x0600670a`, `0x06007802`, `0x0600790a`).  An ABI-8
reader must use `SM = (flags >> 8) & 0xff`; the ABI-7 helper `flags & 0xff`
returns 10 or 2 for those files.

### 3. Program headers

Compiler-produced `ET_EXEC` cubins may carry program headers; `ET_REL` cubins
usually have none. Observed:

| Type | Value | Meaning |
|---|---|---|
| `PT_PHDR` | 6 | program header table itself |
| `PT_LOAD` | 1 | loadable segment (PF_R|PF_X = 5 for code, PF_R|PF_W = 6 for data; zero-length LOAD may appear) |
| `PT_CUDA_LOAD_ENTRY` | `0x60000000` | loadable segment for one entry; the symbol-table index of that entry is encoded in the upper 24 bits of `p_flags` (`index = p_flags >> 8`) |

Only PT_PHDR/PT_LOAD were observed in this corpus. A dumper can rely on
section headers for everything; program headers are supplementary.

### 4. Sections

#### 4.1 Types

| Value | Name |
|---|---|
| 0 | SHT_NULL |
| 1 | SHT_PROGBITS |
| 2 | SHT_SYMTAB |
| 3 | SHT_STRTAB |
| 4 | SHT_RELA |
| 7 | SHT_NOTE (defined, never observed in cubins) |
| 8 | SHT_NOBITS |
| 9 | SHT_REL |
| 0x70000000 | SHT_CUDA_INFO — `.nv.info`, `.nv.info.<entry>` |
| 0x70000001 | SHT_CUDA_CALLGRAPH — `.nv.callgraph` |
| 0x70000002 | SHT_CUDA_PROTOTYPE — `.nv.prototype` |
| 0x70000003 | SHT_CUDA_RESOLVED_RELA — `.nv.resolvedrela*` |
| 0x70000004 | SHT_CUDA_METADATA — `.nv.metadata` |
| 0x70000005 | SHT_CUDA_PGO_INFO — `.nv.pgoinfo.*` |
| 0x7000000b | `SHT_CUDA_RELOCINFO` — always the section named `.nv.rel.action`; 444 in the corpus, all toolkit 11.5+. Payload is a fixed per-toolchain action catalogue, not per-module data (see §9). |

`SHT_REL` and `SHT_RELA` both occur. Older cubins use `SHT_REL` for
`.rel.<target>`; newer ones use `SHT_RELA` for `.rela.<target>`; both may
coexist in one file (e.g. `.rel.debug_frame` next to `.rela.text.*`).

#### 4.2 Flags

Standard ELF flags are used: `SHF_WRITE` 1, `SHF_ALLOC` 2, `SHF_EXECINSTR` 4,
etc. In addition, bits 20..26 hold the **barrier count**:

```
barriers = (sh_flags & 0x07f00000) >> 20
```

Observed flag combinations:

| Flags | Meaning |
|---|---|
| 0x6 | `.text.*`: ALLOC+EXEC, 0 barriers |
| 0x100006 | `.text.*`: ALLOC+EXEC, 1 barrier |
| 0x1000006 | `.text.*`: ALLOC+EXEC, 16 barriers |
| 0x2 | `.nv.constant*`: ALLOC |
| 0x3 | `.nv.shared.*`: WRITE+ALLOC (NOBITS) |
| 0 | metadata/debug/symtab/strtab |

#### 4.3 Names and section-header conventions

| Name | Contents |
|---|---|
| `.text.<entry>` | SASS code of one function; PROGBITS, ALLOC+EXEC. `sh_link` = symtab index; `sh_info = (registers << 24) \| entry_symbol_index` (low 24 bits). `sh_addralign` = 16 |
| `.nv.info` | global function attributes (see §7); type SHT_CUDA_INFO, `sh_info` = 0 |
| `.nv.info.<entry>` | per-function attributes; `sh_info` = index of the `.text.<entry>` section (not a symbol index) |
| `.nv.constant<bank>` / `.nv.constant<bank>.<entry>` | constant bank contents (PROGBITS, ALLOC). `<bank>` is parsed with `sscanf(".nv.constant%d")`; banks 0 and 2 are common. For the per-entry form `sh_info` = index of the `.text.<entry>` section |
| `.nv.global`, `.nv.global.init` | global memory image / initializer |
| `.nv.shared.<entry>` | shared memory of one entry; NOBITS, WRITE+ALLOC; `sh_info` = index of the `.text.<entry>` section |
| `.nv.local.<entry>` | local memory of one entry |
| `.nv.callgraph` | call graph records (§8) |
| `.nv.prototype` | function prototypes (§8) |
| `.nv.metadata`, `.nv.metadata.<entry>` | NVVM/mercury metadata tree (§8) |
| `.nv.pgoinfo.<text-section>` | PGO instrumentation info |
| `.nv.resolvedrela.<target>` | relocations already resolved by the linker |
| `.nv.rel.action` | action relocations (opaque, §9) |
| `.symtab`, `.strtab`, `.shstrtab` | standard; `sh_link` of `.symtab` points at `.strtab`, `sh_info` = index of first global symbol |
| `.rel[a].<target>` | REL/RELA relocations; `sh_link` = symtab, `sh_info` = target section index, `sh_entsize` = 8/12 (REL) or 16/24 (RELA) |
| `.debug_*` | DWARF (`.debug_frame`, `.debug_info`, `.debug_line`, …), with `.rel.debug_*` on old cubins |
| `.nv_debug*` | legacy debug namespace defined by the driver; not observed |

CUDA 11+ cubins produced by ptxas are section-oriented: there is no separate
kernel-name field anywhere except the section/symbol names.

### 5. Symbols

`st_info` is the standard `(bind << 4) | type`.

Types: NOTYPE 0, OBJECT 1, FUNC 2, SECTION 3, FILE 4, COMMON 5, and
CUDA-specific: CUDA_TEXTURE 10, CUDA_SAMPLER 11, CUDA_SURFACE 12,
CUDA_OBJECT 13.

`st_other` is heavily overloaded (bits are independent):

| Mask | Meaning |
|---|---|
| 0x03 | standard visibility: DEFAULT 0, INTERNAL 1, HIDDEN 2, PROTECTED 3. For EM_CUDA, STV_INTERNAL means "never present in ET_EXEC" (compiler temporaries). |
| 0x04 | CUDA managed symbol |
| 0x08 | obscured symbol |
| 0x10 | **entry function** — this is the authoritative kernel marker |
| 0xe0 | memory space for STT_CUDA_OBJECT: GLOBAL 0x20, SHARED 0x40, LOCAL 0x60, CONSTANT 0x80 |

A kernel is enumerated as: `STT_FUNC` symbol whose `st_other & 0x10` is set.
The section it points to (`.text.<entry>`) gives code, and its `sh_info` gives
the register count and the canonical entry symbol index (aliases/clones are
skipped by comparing `sh_info & 0xffffff` with the symbol index).
Device (non-entry) functions also get their own `.text.<name>` section,
`st_value` 0 and `st_other` without 0x10: verified with
`racecheckBarrierPatchCommon` in an sm_20 cubin (symbol type FUNC,
`st_other` 0, section `.text.racecheckBarrierPatchCommon`, size 584).
A SASS dumper should therefore iterate all `STT_FUNC` symbols with a
`.text.*` section and use 0x10 only to mark kernels.

Observed distribution over 542 cubins: LOCAL/NOTYPE 67530,
LOCAL/SECTION 8164, GLOBAL/FUNC 6026, GLOBAL/NOTYPE 1028,
GLOBAL/CUDA_SURFACE 336, WEAK/FUNC 106, LOCAL/OBJECT 72,
LOCAL/CUDA_OBJECT 16. `st_other` observed: 0x00 (81128), 0x10 (2134),
0x81 (16 = 0x80 constant space + STV_INTERNAL).

Special symbol names defined by the driver:
`.nv.unified.texrefDescSize`, `.nv.independent.texrefDescSize`,
`.nv.independent.samplerrefDescSize`, `.nv.ptx.const0.size`,
`.nv.surfrefDescSize`.

### 6. Relocations

`r_info` is standard ELF32 (sym<<8 | type) / ELF64 (sym<<32 | type). NVIDIA
defines one flat `R_CUDA_*` space; several names also exist as deprecated
`R_NV_*` aliases (`R_NV_32` = `R_CUDA_32`, …) and `R_CUDA_INSTRUCTION8` is an
alias for `R_CUDA_INSTRUCTION64`.

Types 0..74 (name — operation/bit range):

| # | Name | Meaning |
|---|---|---|
| 0 | R_CUDA_NONE | no relocation |
| 1 | R_CUDA_32 | 32-bit absolute address |
| 2 | R_CUDA_64 | 64-bit absolute address |
| 3 | R_CUDA_G32 | 32-bit generic address |
| 4 | R_CUDA_G64 | 64-bit generic address |
| 5 | R_CUDA_ABS32_26 | absolute address into bits 26–57 |
| 6 | R_CUDA_TEX_HEADER_INDEX | texture header index, bits 0–19 |
| 7 | R_CUDA_SAMP_HEADER_INDEX | sampler header index, bits 20–31 |
| 8 | R_CUDA_SURF_HW_DESC | surface HW descriptor, 32 bytes |
| 9 | R_CUDA_SURF_HW_SW_DESC | HW+SW surface descriptor |
| 10/11 | R_CUDA_ABS32_LO_26 / _HI_26 | low/high 32 of 64-bit address, bits 26–57 |
| 12 | R_CUDA_ABS32_23 | absolute address, bits 23–54 |
| 13/14 | R_CUDA_ABS32_LO_23 / _HI_23 | low/high halves, bits 23–54 |
| 15 | R_CUDA_ABS24_26 | 24-bit address, bits 26–49 |
| 16 | R_CUDA_ABS24_23 | 24-bit address, bits 23–46 |
| 17 | R_CUDA_ABS16_26 | 16-bit address, bits 26–41 |
| 18 | R_CUDA_ABS16_23 | 16-bit address, bits 23–38 |
| 19 | R_CUDA_TEX_SLOT | 8-bit texture slot, bits 32–39 |
| 20 | R_CUDA_SAMP_SLOT | 5-bit sampler slot, bits 40–44 |
| 21 | R_CUDA_SURF_SLOT | 6-bit surface slot, bits 26–31 |
| 22 | R_CUDA_TEX_BINDLESSOFF13_32 | 13-bit bindless offset>>2, bits 32–44 |
| 23 | R_CUDA_TEX_BINDLESSOFF13_47 | bits 47–59 |
| 24 | R_CUDA_CONST_FIELD19_28 | constant offset/bank field |
| 25 | R_CUDA_CONST_FIELD19_23 | constant offset/bank field |
| 26 | R_CUDA_TEX_SLOT9_49 | 9-bit texture slot, bits 49–57 |
| 27 | R_CUDA_6_31 | 6-bit symbol value, bits 31–36 |
| 28 | R_CUDA_2_47 | 2-bit symbol value, bits 47–48 |
| 29 | R_CUDA_TEX_BINDLESSOFF13_41 | bits 41–53 |
| 30 | R_CUDA_TEX_BINDLESSOFF13_45 | bits 45–57 |
| 31 | R_CUDA_FUNC_DESC32_23 | 32-bit function descriptor, bits 23–54 |
| 32/33 | R_CUDA_FUNC_DESC32_LO_23 / _HI_23 | halves of 64-bit descriptor |
| 34 | R_CUDA_FUNC_DESC_32 | 32-bit descriptor address |
| 35 | R_CUDA_FUNC_DESC_64 | 64-bit descriptor address |
| 36 | R_CUDA_CONST_FIELD21_26 | 16-bit offset + 5-bit bank, bits 26–46 |
| 37 | R_CUDA_QUERY_DESC21_37 | query descriptor, bits 37–57 |
| 38 | R_CUDA_CONST_FIELD19_26 | constant offset/bank |
| 39 | R_CUDA_CONST_FIELD21_23 | constant offset/bank |
| 40 | R_CUDA_PCREL_IMM24_26 | 24-bit PC-relative branch, bits 26–49 |
| 41 | R_CUDA_PCREL_IMM24_23 | bits 23–46 |
| 42 | R_CUDA_ABS32_20 | absolute address, bits 20–51 |
| 43/44 | R_CUDA_ABS32_LO_20 / _HI_20 | halves, bits 20–51 |
| 45 | R_CUDA_ABS24_20 | 24-bit address, bits 20–43 |
| 46 | R_CUDA_ABS16_20 | 16-bit address, bits 20–35 |
| 47 | R_CUDA_FUNC_DESC32_20 | descriptor, bits 20–51 |
| 48/49 | R_CUDA_FUNC_DESC32_LO_20 / _HI_20 | halves |
| 50 | R_CUDA_CONST_FIELD19_20 | constant offset/bank |
| 51 | R_CUDA_BINDLESSOFF13_36 | bindless offset, bits 36–48 |
| 52 | R_CUDA_SURF_HEADER_INDEX | surface header index, bits 0–19 |
| 53 | R_CUDA_INSTRUCTION64 | replace 64 bits of an instruction |
| 54 | R_CUDA_CONST_FIELD21_20 | constant offset/bank |
| 55 | R_CUDA_ABS32_32 | absolute address, bits 32–63 |
| 56/57 | R_CUDA_ABS32_LO_32 / _HI_32 | halves, bits 32–63 |
| 58 | R_CUDA_ABS47_34 | 47-bit address>>2, bits 34–80 |
| 59 | R_CUDA_ABS16_32 | 16-bit address, bits 32–47 |
| 60 | R_CUDA_ABS24_32 | 24-bit address, bits 32–55 |
| 61 | R_CUDA_FUNC_DESC32_32 | descriptor, bits 32–63 |
| 62/63 | R_CUDA_FUNC_DESC32_LO_32 / _HI_32 | halves |
| 64 | R_CUDA_CONST_FIELD19_40 | constant offset/bank |
| 65 | R_CUDA_BINDLESSOFF14_40 | bindless offset, bits 40–53 |
| 66 | R_CUDA_CONST_FIELD21_38 | constant offset/bank |
| 67 | R_CUDA_INSTRUCTION128 | replace 128 bits of an instruction |
| 68 | R_CUDA_YIELD_OPCODE9_0 | 9-bit addend into bits 0–8; symbol must be null |
| 69 | R_CUDA_YIELD_CLEAR_PRED4_87 | clear 4 bits at 87–90; addend 0 |
| 70/71 | R_CUDA_32_LO / _HI | low/high 32 of 64-bit address into bits 0–32 |
| 72 | R_CUDA_UNUSED_CLEAR32 | clear 32 bits if symbol deleted |
| 73 | R_CUDA_UNUSED_CLEAR64 | clear 64 bits if symbol deleted |
| 74 | R_CUDA_ABS24_40 | 24-bit address, bits 40–63 |
| 75 | R_CUDA_ABS55_16_34 | 55-bit address (addr>>2), **split**: 8 bits at 16–23, 45 bits at 34–78. Hopper `CALL.ABS`. See §6.1. |

Types observed in the corpus: 1, 2, 5, 10, 11, 12, 13, 14, 42, 43, 44, 52,
53, 56, 57, 58, 67, 68, 69, 72, 73, 74, 75. Most frequent: 58 (1298), 57
(1284), 56 (1284), 52 (1152), 42 (840), 2 (798), 1 (798).

Method: an independent scan of every `SHT_REL`/`SHT_RELA` entry of the corpus
(9546 entries), taking the type from the low 32 bits of
`r_info` for ELF64 and the low 8 bits for ELF32.  The counts match Appendix B
exactly.  An earlier revision of this line quoted 1310/1296/1152/892; no
corpus subset reproduces those numbers.

#### 6.1 Type 75 = `R_CUDA_ABS55_16_34`

Resolved from the driver's own `KNOWN_RELOC_INFO[]` table
(`src/cui/cuielf.c:394`), which is indexed by relocation type:

```c
// R_CUDA_ABS55_16_34 - 55bit (absolute_address(sym) >> 2) -> bits 16-23 and 34-80
{EIVALUE_SYM_KIND_ADDR, 2, {{ 2, 8, 16}, { 10, 45, 34}}},
```

Action record fields are `{src_start, num_bits, dst_start}` relative to
`absolute_address(sym)`; the second struct field is the `>> 2` shift (low two
address bits are assumed zero). The two pieces are therefore:

| Piece | Address bits | Instruction bits | Size |
|---|---|---|---|
| low | 2..9 | 16..23 | 8 bits |
| high | 10..54 | 34..78 | 45 bits |

The 55-bit "width" counts address bits 0..54 including the two implicit zero
bits. In practice the relocation is used on 16-byte `CALL` instructions
(opcode 0x943) of sm_90 cubins; on sm_80 the same call sites use type 58
`R_CUDA_ABS47_34`. All 97 ELF64 occurrences in the corpus are of this shape,
addend 0, target a function symbol. `.rela.text.*` and `.rel.text.*` both
occur. A full experiment log underlies this section; the geometry it
established is what is given here.

#### 6.2 Types 76–101 (from the driver table)

The CUDA 11.5-era driver knows more types than the 2019 `nvelf` header
snapshot. Names (all are generic address/descriptor byte extractors):

```
76..83   R_CUDA_8_0, 8_8, 8_16, 8_24, 8_32, 8_40, 8_48, 8_56
84..91   R_CUDA_G8_0 ... G8_56
92..99   R_CUDA_FUNC_DESC_8_0 ... FUNC_DESC_8_56
100      R_CUDA_ABS20_44
101      R_CUDA_SAMP_HEADER_INDEX_0
```

Their action geometry is `{src = 0/8/.../56, num_bits = 8, dst = 0}` for the
`_8_` families, `{0, 20, 44}` for `ABS20_44`, and `{0, 12, 0}` for
`SAMP_HEADER_INDEX_0`. Names 24, 25, 36–39, 50, 54, 64, 66 are the constant
field and query-descriptor relocations already listed above (37 is
`R_CUDA_QUERY_DESC21_37`).

For binutils: only `objdump -r` / `readelf -r` naming is required; applying
relocations is not needed for a dumper.

### 7. `.nv.info` attribute sections

A `.nv.info*` section is a stream of 4-byte elements:

```
struct { u8 format; u8 attribute; union { u8 bval; u16 hval; u16 size; } value; }
```

Formats: 0 ERROR, 1 NVAL (no payload), 2 BVAL (1 byte in `value.bval`),
3 HVAL (2 bytes in `value.hval`), 4 SVAL (`value.size` bytes follow the
element). SVAL payloads are 4-byte aligned; a producer that needs 8-byte
alignment inserts `EIATTR_PAD` (1).

Attributes 0..52 (0 ERROR, 1 PAD, 2 IMAGE_SLOT, 3 JUMPTABLE_RELOCS,
4 CTAIDZ_USED, 5 MAX_THREADS, 6 IMAGE_OFFSET, 7 IMAGE_SIZE,
8 TEXTURE_NORMALIZED, 9 SAMPLER_INIT, 10 PARAM_CBANK,
11 SMEM_PARAM_OFFSETS, 12 CBANK_PARAM_OFFSETS, 13 SYNC_STACK,
14 TEXID_SAMPID_MAP, 15 EXTERNS, 16 REQNTID, 17 FRAME_SIZE,
18 MIN_STACK_SIZE, 19 SAMPLER_FORCE_UNNORMALIZED,
20 BINDLESS_IMAGE_OFFSETS, 21 BINDLESS_TEXTURE_BANK,
22 BINDLESS_SURFACE_BANK, 23 KPARAM_INFO, 24 SMEM_PARAM_SIZE,
25 CBANK_PARAM_SIZE, 26 QUERY_NUMATTRIB, 27 MAXREG_COUNT,
28 EXIT_INSTR_OFFSETS, 29 S2RCTAID_INSTR_OFFSETS, 30 CRS_STACK_SIZE,
31 NEED_CNP_WRAPPER, 32 NEED_CNP_PATCH, 33 EXPLICIT_CACHING,
34 ISTYPEP_USED, 35 MAX_STACK_SIZE, 36 SUQ_USED,
37 LD_CACHEMOD_INSTR_OFFSETS, 38 LOAD_CACHE_REQUEST,
39 ATOM_SYS_INSTR_OFFSETS, 40 COOP_GROUP_INSTR_OFFSETS,
41 COOP_GROUP_MASK_REGIDS, 42 SW1850030_WAR, 43 WMMA_USED,
44 HAS_PRE_V10_OBJECT, 45 ATOMF16_EMUL_INSTR_OFFSETS,
46 ATOM16_EMUL_INSTR_REG_MAP, 47 REGCOUNT, 48 SW2393858_WAR,
49 INT_WARP_WIDE_INSTR_OFFSETS, 50 SHARED_SCRATCH, 51 STATISTICS,
52 ERROR_LAST).

Attributes marked "global" in the driver header can appear in `.nv.info`
(shared by all functions); the rest belong in `.nv.info.<entry>`.

Payload structures (all little-endian):

| Attr | Layout |
|---|---|
| 5 MAX_THREADS, 16 REQNTID | 3 × u32 `{x, y, z}` |
| 10 PARAM_CBANK | u32 symtab index, u16 offset, u16 bytes |
| 17 FRAME_SIZE | u32 symtab index, u32 frameSize |
| 18 MIN_STACK_SIZE / 35 MAX_STACK_SIZE | u32 symtab index, i32 stackSize (−1 = unknown/recursive) |
| 23 KPARAM_INFO | u32 symtab index (0 for plain params), u16 ordinal, u16 offset, then a packed u32: `logAlign:8` (bits 0–7), `space:4` (8–11), `cbankid:5` (12–16), `isSmemParam:1` (17), `size:14` (18–31). Verified against samples: params at offsets 0/8/16 with sizes 8/8/4, cbank 31. |
| 27 MAXREG_COUNT | u16 |
| 28/29/37/39/40/45/49 | array of u32 instruction offsets |
| 47 REGCOUNT | u32 symtab index, u32 regCount |
| 50 SHARED_SCRATCH | u32 start, u32 size |
| 51 STATISTICS | u32[12] |

`space` values for KPARAM_INFO: 0 none, 1 local, 2 shared, 3 const, 4 global,
5 generic, 6 texture, 7 surface, 8 tex+samp.

**Newer attributes not in the header snapshot:** attribute 53 (format NVAL)
and attribute 55 (format SVAL, size 4, observed value 0x73) occur in
sm_80/sm_90 driver-internal cubins. Print them as unknown numbers.

### 8. Other metadata sections

All structures are arrays of little-endian words, section-relative.

`.nv.callgraph` (SHT_CUDA_CALLGRAPH): sequence of 2-word records. If the first
word is 0, the second is a marker: −1 (`0xffffffff`) starts a run of
`{u32 caller_sym, u32 callee_sym}` direct-call records; −2 starts
`{u32 func_sym, u32 prototype_strtab_off}`; −3 starts
`{u32 icaller_sym, u32 prototype_strtab_off}` for indirect calls.

`.nv.prototype` (SHT_CUDA_PROTOTYPE): array of `{u32 function_symbol_index,
u32 prototype_strtab_offset}` pairs terminated by section size, no sentinel.
Verified: `.nv.prototype` size 40 in an sm_35 cubin = pairs
`(1,0x1b3) (3,0x1b3) (5,0x1ad) (7,0x1a9) (9,0x1a2)`.

`.nv.metadata` (SHT_CUDA_METADATA): nodes of
`{u32 node_index, u32 name_strtab_off, u32 value_count}` followed by
`value_count` values `{u32 format, u32 value}`, format 1 word, 2 node index,
3 string index; a node with index −1 terminates a group.

`.nv.pgoinfo.*` (SHT_CUDA_PGO_INFO): `{u32 request_type, u32 num_entries}`
then entries `{u32 id, u32 num_offsets}` followed by that many u32 offsets;
request type 0 = execution count.

### 9. `.nv.rel.action` = `SHT_CUDA_RELOCINFO` (type 0x7000000b)

Present in 444 of 542 cubins (all toolkit 11.5/11.6 ones), `sh_entsize` = 8,
`sh_link`/`sh_info` = 0, alignment 8. Section type 0x7000000b is named
`CUDA_RELOCINFO` in the public reverse-engineering literature; the driver
source only contains `FIXME: Handle .nv.rel.action`.

**It is not per-module relocation data.** Byte-level experiment:

* 444 sections across 222 ELF64 images (plus ELF32 twins) contain exactly
  **two distinct payloads**: 216 bytes (338 sections) and 296 bytes (106).
* The 296-byte payload is the 216-byte payload plus an 80-byte extension
  (identical prefix).
* The same payload appears across sm_50…sm_90, unrelated modules, and both
  ELF classes.
* `ptxas` RDC output (`a.1`, `b.1`) has **no** `.nv.rel.action`; `nvlink`
  (`-dlink` and final) **adds** the fixed 216-byte template and never rewrites
  it.

Proposed layout (high confidence for records, speculative for the header):

```
offset 0x00  u32  0x4b (75)        maybe: number of known R_CUDA types
offset 0x04  u32  0
offset 0x08  u64  0x222f0a1008020200   opaque; not explained
offset 0x10  records, 8 bytes each:
             u16 kind       0, 1, 2 (base); 9 (296-byte variant only)
             u8  src_start  source bit offset
             u8  num_bits   width
             u16 dst_start  destination instruction bit
             u16 reserved   always 0
```

The records decode exactly onto the driver's generic patch actions:

| kind | records | matches |
|---|---|---|
| 0 | 8× `{src 0,8,…,56, num 8, dst 0}` + `{src 0, num 20, dst 44}` | `R_CUDA_8_*` (76–83), `R_CUDA_ABS20_44` (100) |
| 1 | 8× `{src 0,8,…,56, num 8, dst 0}` | `R_CUDA_G8_*` (84–91) |
| 2 | 8× `{src 0,8,…,56, num 8, dst 0}` | `R_CUDA_FUNC_DESC_8_*` (92–99) |
| 9 (ext) | `{0,32,0}`, `{0,64,0}`, 8× `{0…56,8,0}` | `FUNC_DESC_32` (34), `FUNC_DESC_64` (35), `FUNC_DESC_8_*` |

Interpretation: a serialized catalogue of generic source-bit → instruction-bit
patch actions, grouped by a class id (probably the symbol kind). It lets the
loader apply the byte-extraction relocations without knowing the producing
toolkit's type numbering, and it is the only relocation-related section that
survives into a final cubin.

Recommendation for cuobjdump/readelf: name the type `SHT_CUDA_RELOCINFO`,
print the section header, and treat the payload as opaque (hexdump under
`-s`). Do not parse it for relocation display.

### 10. What each tool needs

Readelf-style dump (`cuobjdump -elf` / `readelf -a` on cubin):
§1, §2, §4.1–4.3, §5, §6 names, §7 attribute names. No SASS knowledge.

objdump `-d` / disassembly: additionally the code range of each `.text.*`
section (section-relative offset 0) and the per-generation instruction
encoding/size (see [the SASS encoding](The-SASS-encoding); instruction width
is not uniform across Fermi..Blackwell). Function boundaries come from symbols and `.text.*`
sizes, not from ELF `e_entry`. Section alignment is 16 for `.text.*`.

cuobjdump `-sass` function enumeration: §4.3 (`sh_info` registers + entry
index), §5 (`STO_CUDA_ENTRY`), `.nv.info` for parameters/registers
(attrs 23/27/47/17/18/16). The SASS encoding itself is out of scope here.

### 11. Unknowns / decisions

1. Reloc type 75 is resolved as `R_CUDA_ABS55_16_34` (see §6.1); the only
   residual doubt is the exact upper bit of the
   high piece (driver action record says 45 bits at 34, driver comment says
   "to 80").
2. `.nv.rel.action` record layout is decoded (§9); the 16-byte header words
   and the `kind` values remain speculative. The 216/296 variant selector is
   unknown.
3. `EI_ABIVERSION` 7 is used by all ABI-7 cubins of the corpus; older
   values 0–6 are from the driver header and are not exercised by the corpus.
   `EI_ABIVERSION` 8 with `EI_OSABI` 0x41 is the ABI-8 form (see §1.1), which
   the separately-shipped Blackwell fixture corpus exercises.
4. `ET_REL`/`ET_EXEC` is not a reliable "compiler vs assembler" discriminator
   for toolkits after 10.0; do not use it for validation.
5. The corpus contains driver-internal kernels (syscall trampolines,
   traphandlers) compiled by an internal toolkit reporting `e_version` 111,
   115, 116; these are still valid cubins and make good regression tests.

### Appendix A — corpus extraction

The corpus was extracted from the toolkit's own generated kernel sources:
every `*.cubins.c` file was scanned, the `static const unsigned long long
__cubin_sm_XX_name[]` arrays were decoded as little-endian 64-bit words, the
trailing padding was trimmed, and the result was stored per architecture
(deduplicated by SHA-256).

Result: **542 cubins, 16 MB**, sm_20 through sm_90, both ELF classes, both
`ET_REL` and `ET_EXEC`, CUDA toolkit versions 7.0/7.5/8.5/11.1/11.5/11.6.
The aggregate report of Appendix B is reproduced from that corpus.

### Appendix B — verification over the corpus

```
files: 542  (the ABI-7 corpus; the ABI-8 Blackwell corpus is separate)
ELF header variants (class, e_type, e_version):
  104 ELF64 ET_REL e_version=115     104 ELF32 ET_REL 115
   89 ELF64 ET_EXEC 115               89 ELF32 ET_EXEC 115
   34 ELF64 ET_REL 116                34 ELF32 ET_REL 116
   20 ELF64 ET_EXEC 85                20 ELF32 ET_EXEC 85
    8 ELF64 ET_REL 70                 8 ELF32 ET_REL 70
    8 ELF64 ET_REL 75                 8 ELF32 ET_REL 75
    7 ELF64 ET_EXEC 116                7 ELF32 ET_EXEC 116
    1 ELF64 ET_REL 111                 1 ELF32 ET_REL 111
  ... every file of the ABI-7 corpus: EI_OSABI=0x33, EI_ABIVERSION=7,
      e_machine=190
```

section types: PROGBITS 6840, CUDA_INFO 3362, RELA 2226, REL 1404,
  STRTAB 1084, NULL 542, SYMTAB 542, 0x7000000b 444, NOBITS 72,
  CUDA_CALLGRAPH 40, CUDA_PROTOTYPE 34
section flags: 0 (9822), 0x6 (4506), 0x2 (2058), 0x100006 (108),
  0x3 (72), 0x1000006 (24)
program headers: PT_LOAD 80, PT_PHDR 40 (only in ET_EXEC)
symbols: LOCAL/NOTYPE 67530, LOCAL/SECTION 8164, GLOBAL/FUNC 6026,
  GLOBAL/NOTYPE 1028, GLOBAL/CUDA_SURFACE 336, WEAK/FUNC 106,
  LOCAL/OBJECT 72, LOCAL/CUDA_OBJECT 16
st_other: 0x00 81128, 0x10 2134, 0x81 16
relocations: 58×1298, 57×1284, 56×1284, 52×1152, 42×840, 2×798, 1×798,
  43×472, 44×352, 53×304, 67×238, 75×194, 68×188, 69×188, 73×54,
  72×54, 5×12, 12×12, 74×8, 10/11/13/14×4
section names: .text.<entry> 4638, .nv.info.<entry> 2840,
  .rela<target> 2226, .nv.constant<bank>[.<entry>] 2058, .rel<target> 1404,
  .nv.info 522, .nv.rel.action 444, .debug_* 144, .nv.shared.<entry> 72,
  .nv.callgraph 40, .nv.prototype 34
```

### Appendix C — observed per-arch `e_flags`

ABI-7 (the corpus):

```
sm_20: 0x140114 (32-bit) / 0x140514 (64-bit)
sm_30: 0x1e011e / 0x1e051e          sm_32: 0x200120 / 0x200520
sm_35: 0x230123 / 0x230523          sm_50: 0x320132 / 0x320532
sm_53: 0x350135 / 0x350535          sm_60: 0x3c013c / 0x3c053c,
                                       plus 0x3c093c, 0x3c0d3c, 0x3c113c,
                                       0x3c153c (legacy WAR bits)
sm_62: 0x3e013e / 0x3e053e          sm_70: 0x460146 / 0x460546
sm_72: 0x480148 / 0x480548          sm_75: 0x4b014b / 0x4b054b
sm_80: 0x500150 / 0x500550          sm_86: 0x560156 / 0x560556
sm_87: 0x570157 / 0x570557          sm_88: 0x580158 / 0x580558
sm_90: 0x5a015a / 0x5a055a
```

ABI-8 (the Blackwell fixtures, `EI_OSABI` 0x41 / `EI_ABIVERSION` 8 /
`e_version` 1; SM in bits 8..15):

```
sm_100a: 0x0600640a       sm_103a: 0x0600670a
sm_120:  0x06007802       sm_121a: 0x0600790a
```

The sm_90a Blackwell fixture is ABI-7 despite being an sm_90-class cubin:
`e_flags` 0x005a0d5a, OSABI 0x33, ABIVERSION 7, `e_version` 0x81.

---

## Part two — the fatbin container

Status: research draft, **byte-verified against samples produced by the real
NVIDIA tools** (CUDA 11.5 `fatbinary`, see Appendix A) and cross-checked
against the public clang emitter (`clang/lib/CodeGen/CGCUDANV.cpp`, LLVM) and
the public ZLUDA description (`cuda_types/src/dark_api.rs`). Each claim below
is marked **[verified]** (seen in a sample), **[source]** (public source) or
**[inferred]**.

Provenance/licensing: the CUDA sources in `/home/marcusmae/cuda` are
proprietary; binutils is GPLv3. This document is an independent description of
on-disk facts. Implementations must define their own structures and constants
(e.g. `bfd/nvidia-fatbin.c`, `include/elf/nvidia.h`) and must not copy NVIDIA
code, comments or headers.

Companion: the cubin format, which is part one of this page, and
[How this fits into binutils](How-this-fits-into-binutils) (the integration
blueprint).

### 1. Three different objects share the name "fatbin"

1. **New-style fatbin blob** — a small, position-independent container of
   cubins and PTX images. Magic `0xBA55ED50`. This is a file format and the
   one that belongs in BFD.
2. **Fatbin wrapper in a host ELF** — a 4-field descriptor
   (`__fatBinC_Wrapper_t`, magic `0x466243B1`) in section `.nvFatBinSegment`,
   holding a *host virtual address* of a blob that lives in section
   `.nv_fatbin`. It is a host-ELF section convention, not a file format.
3. **Legacy `__cudaFatCudaBinary`** — a host C struct full of pointers, magic
   `0x1EE55A01`, emitted by CUDA ≤ 3.x.

Only (1) gets a BFD target. (2) and (3) are traversed by `cuobjdump` with the
host ELF already open (see §4, §5).

All multi-byte fields are little-endian. There is no big-endian fatbin.
Offsets below are relative to the start of the blob (or of the entry, for
entry fields).

### 2. New-style blob (`0xBA55ED50`)

#### 2.1 Blob header (16 bytes) [verified]

| Offset | Size | Field | Observed / meaning |
|---|---|---|---|
| 0 | u32 | `magic` | `0xBA55ED50` |
| 4 | u16 | `version` | `1` |
| 6 | u16 | `headerSize` | `16` |
| 8 | u64 | `fatSize` | number of bytes **after** this 16-byte header; blob length = `16 + fatSize` |

`fatSize` excludes the header (ZLUDA's wording "size of the entire fat binary
excluding this header" is correct; the alternative "total size" is wrong).

#### 2.2 Entry header [verified]

Entries start at `headerSize` and are packed back-to-back. Each entry begins
with a common 64-byte prefix.  PTX entries extend it: **72 bytes** for
CUDA ≤ 12.x and **80 bytes** for CUDA 13.x (see §2.2.1).  ELF entries stay at
64 bytes in every sample.

| Offset | Size | Field | Observed |
|---|---|---|---|
| 0 | u16 | `kind` | `1` = PTX, `2` = ELF (cubin). `0` = terminator/padding (accept and stop). |
| 2 | u16 | `version` | `0x0101` in every sample; treat as entry-format version |
| 4 | u32 | `headerSize` | `64` for ELF, `72` (CUDA ≤ 12.x) or `80` (CUDA 13.x) for PTX |
| 8 | u32 | `payloadSize` | bytes occupied by the payload, **including padding** to an 8-byte multiple |
| 12 | u32 | `unknown0` | 0 |
| 16 | u32 | `compressedSize` | compressed byte count, `0` if stored uncompressed |
| 20 | u32 | `unknown1` | PTX: `0x40` (64); ELF: `0` |
| 24 | u32 | `unknown2` | PTX: `(ISA_major << 16) | ISA_minor` (e.g. `0x00070000` for `.version 7.0`, `0x00070001` for 7.1); ELF: `0x00010007` in all samples (meaning unresolved) |
| 28 | u32 | `smVersion` | SM number: `20`, `80`, `86`, … |
| 32 | u32 | `bitWidth` | `0` even for a 32-bit fatbin; host bitness is flag bit 0 |
| 36 | u32 | `unknown3` | 0 |
| 40 | u64 | `flags` | see §2.4 |
| 48 | u64 | `unknown5` | 0 |
| 56 | u64 | `uncompressedSize` | size after decompression; `0` when `compressedSize == 0` |
| 64 | 8 | reserved | present when `headerSize == 72`; all zero |
| 64 | u64 | `unknown6` | present when `headerSize == 80`: **`0x48`** (72) in every CUDA-13.x PTX sample |
| 72 | 8 | reserved | present when `headerSize == 80`; all zero |

#### 2.2.1 The 80-byte PTX entry (CUDA 13.x) [verified]

CUDA 13.x `fatbinary` emits PTX entries with `headerSize = 80`: the 64-byte
prefix, then `unknown6 = 0x48`, then 8 reserved zero bytes.  The value `0x48`
is 72 — the size of the older PTX header — but it is a constant, not a length
that varies with the payload.  Payload starts at `entryStart + 80`.

Observed: CUDA 11.5 PTX entries are 72 bytes (in the fatbins produced by
nvcc 11.5); CUDA 12.9.1 and 13.5 emit 80 bytes (the fatbin writer test
compares byte-for-byte against both).  A reader must use `headerSize` from the
entry, accept any value ≥ 64, and not assume 72 or 80.

The fatbin writer of the fork writes the 80-byte form; the reference parser
accepts `hsize >= 64` and therefore reads both.

Payload starts at `entryStart + headerSize` and occupies `payloadSize` bytes.
The next entry starts at `entryStart + headerSize + payloadSize`; **no extra
alignment padding is inserted between entries** (verified with a two-entry
blob: 16 + 64 + 39944 = 0x9C58 = second entry offset). Entry starts are
therefore 8-byte aligned because `payloadSize` is.

`payloadSize` is `align_up(effectiveSize, 8)`, where `effectiveSize` is
`compressedSize` when compressed, otherwise the true content size (for PTX the
NUL-terminated text length; for ELF the ELF file size). Trailing padding bytes
are zero. A reader must not treat `payloadSize` as the uncompressed payload
length; use `uncompressedSize` when compressed, the ELF header for cubins, and
`strnlen(payload, payloadSize)` for PTX.

A read-only implementation must validate, in this order:

1. `magic`, `version == 1`, `headerSize >= 16`, `16 + fatSize <= file_size`.
2. `entryStart + 64 <= 16 + fatSize` before reading the fixed part.
3. `headerSize >= 64` (72 or 80 for PTX depending on toolkit; allow larger for
   forward compatibility),
   `entryStart + headerSize <= 16 + fatSize`.
4. `payloadSize` does not overrun the blob; `compressedSize <= payloadSize`;
   when compressed, `uncompressedSize` is sane (bound it, e.g. ≤ 1 GiB, to
   avoid decompression bombs).
5. Bound the number of entries (e.g. 4096) to stop infinite chains on
   malicious input.

#### 2.3 Encodings by kind [verified]

| kind | meaning | headerSize | payload |
|---|---|---|---|
| 1 | PTX text | 72 (≤ 12.x) or 80 (13.x) | LZ4/zstd-compressed by default; NUL-terminated text after decompression |
| 2 | ELF cubin | 64 | normally stored uncompressed; may be LZ4 (or deflate/zstd) |

`unknown1 = 0x40` for PTX appears in both compressed and uncompressed PTX and
also in 32-bit hosts; its meaning is unknown (not the text length).

#### 2.4 `flags` [verified bits in samples, source for the rest]

| Bit | Name | Meaning |
|---|---|---|
| 0 | `64bit` | host code is 64-bit (set for `fatbinary -64`, clear for `-32`) |
| 1 | `debug` | debug image |
| 2 | `cuda` | CUDA (as opposed to OpenCL) |
| 3 | `opencl` | OpenCL |
| 4 | `linux` | host OS Linux |
| 5 | `mac` | host OS macOS |
| 6 | `windows` | host OS Windows |
| 12 (`0x1000`) | `deflate` | payload compressed with zlib/deflate |
| 13 (`0x2000`) | `lz4` | payload compressed with **raw LZ4 block** (no frame header) |
| 15 (`0x8000`) | `zstd` | payload compressed with Zstandard |

Observed: `0x11` = 64-bit Linux uncompressed; `0x2011` = 64-bit Linux LZ4;
`0x10` = 32-bit Linux uncompressed. Compression bits 12/15 are taken from the
public ZLUDA description and are **[inferred]** for NVIDIA's own writer;
CUDA 11.5 only produced LZ4.

#### 2.5 Compression [verified]

`fatbinary --compress` (default **true**) compresses PTX images; cubins are
left uncompressed unless `--compress-all` is used. The CUDA 11.5 writer uses
**raw LZ4 block format** (`flags & 0x2000`), not the LZ4 frame format: the
payload begins with an LZ4 token byte, not `04 22 4D 18`. Decompressing
`compressedSize` bytes from the payload start with the LZ4 block algorithm
yields exactly `uncompressedSize` bytes — verified byte-identical against the
original cubin and the canonicalized PTX (Appendix A).

Consequence for binutils: LZ4 must be supported to read ordinary PTX entries.
A ~100-line, dependency-free LZ4 block decoder is enough. zlib is already
an optional binutils dependency; zstd would be new and is only needed for
newer/optional writers.

#### 2.6 Worked example: one 64-bit Linux cubin [verified]

```
0000: 50 ed 55 ba 01 00 10 00 08 9c 00 00 00 00 00 00   header, fatSize=40008
0010: 02 00 01 01 40 00 00 00 08 9c 00 00 00 00 00 00   kind=2 hdr=64 payload=39944
0020: 00 00 00 00 00 00 00 00 07 00 01 00 50 00 00 00   csize=0 unk1=0 unk2=0x10007 sm=80
0030: 00 00 00 00 00 00 00 00 11 00 00 00 00 00 00 00   bits=0 unk3=0 flags=0x11
0040: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00   unk5=0 uncomp=0
0050: 7f 45 4c 46 02 01 01 33 ...                        ELF payload
```

### 3. Legacy `__cudaFatCudaBinary` (`0x1EE55A01`) [source]

Defined by the CUDA ≤ 3.x toolkit headers; emitted by nvcc for CUDA ≤ 3.x. It
is a host structure, not a portable container:

```c
struct __cudaFatCudaBinaryRec {
    unsigned long magic;       /* 0x1EE55A01 */
    unsigned long version;     /* 3 */
    unsigned long gpuInfoVersion;
    char *key;                 /* checksum of device text */
    char *ident;
    char *usageMode;
    __cudaFatPtxEntry   *ptx;  /* array, terminated by NULL gpuProfileName */
    __cudaFatCubinEntry *cubin;/* array, terminated by NULL gpuProfileName */
    __cudaFatDebugEntry *debug;
    void  *debugInfo;
    unsigned int flags;
    __cudaFatSymbol *exported, *imported;
    struct __cudaFatCudaBinaryRec *dependends;
};
struct entry { char *gpuProfileName; char *data; };  /* e.g. "sm_10", blob */
```

`unsigned long` and the pointers are **host-sized**: the layout depends on the
ELF class of the containing host object (32- vs 64-bit), and every pointer is
a host virtual address. Parsing therefore requires the host ELF and either a
loaded image (address == VMA) or applied relocations. Detect by symbol name
(`__cudaFatCudaBinary`, and the tree's older convention `__fatDeviceText_<n>`)
or by scanning for the magic; only attempt when the containing file is
ET_EXEC/ET_DYN (or when relocations can be applied safely). This is legacy,
best-effort, opt-in (`--legacy-fatbin`); it is **not** a BFD target.

### 4. Fatbin inside a host ELF [source + verified layout; see Appendix B]

clang (and nvcc) emit:

* `.nv_fatbin` — the new-style blob(s), aligned to 8 bytes. For relocatable
  device code (`-rdc=true`) nvcc emits `__nv_relfatbin` instead (two leading
  underscores, no dot; verified), and clang uses the same name.
* `.nvFatBinSegment` — an array of `__fatBinC_Wrapper_t` descriptors, 8-byte
  aligned.
* `__nv_module_id` — module identifier string (not needed for dumping).
* RDC objects additionally carry `.nvHRKI`, `.nvHRKE`, `.nvHRCI`, `.nvHRCE`
  — host-runtime kernel registration tables (e.g. `.nvHRKE` contains
  `"_Z3add*"`), not fatbins. Ignore them.

```c
typedef struct {           /* 32-bit host: 16 bytes; 64-bit host: 24 bytes */
  unsigned int  magic;     /* 0x466243B1 */
  unsigned int  version;   /* 1, or 2 for whole-program/prelinked fatbins */
  const void   *data;      /* version 1: fatbin blob; may be NULL if filename */
  const void   *filename_or_fatbins;
} __fatBinC_Wrapper_t;
```

The record is **24 bytes** on LP64 (two 32-bit fields plus two pointers),
not 32; clang emits exactly this type (`StructType::get(IntTy, IntTy, PtrTy,
PtrTy)`) and `.nvFatBinSegment` for one module has size 24. On ILP32 it is 16.
The wrapper's pointers are relocated differently depending on the host ELF
type (verified against synthetic and real nvcc output, Appendix B):

* ET_REL (`.o`): `data` is 0 in the file; a `R_X86_64_64` (or
  `R_AARCH64_ABS64`) relocation in `.rela.nvFatBinSegment` against
  `.nv_fatbin` fills it. Resolve the relocation to find the section.
* ET_EXEC (non-PIE): `data` holds the absolute VMA.
* ET_DYN (PIE executable or nvcc-built `.so`): `data` holds the **link-time
  VMA** (e.g. `0x86BD0` == `.nv_fatbin` `sh_addr`); the dynamic loader adds
  the load bias at run time. Map the VMA through `sh_addr` of the containing
  section, do not add a bias. A hand-built `.so` can instead carry 0 plus an
  `R_X86_64_64` dynamic relocation; both forms occur, so a reader must
  handle both and must not trust the stored pointer alone — see the
  scan-based fallback below.

Semantics **[source]**:

* `version == 1`: exactly one of `data` (blob in memory) or
  `filename_or_fatbins` (path to an offline `.fatbin` file) is non-NULL.
* `version == 2`: `data` points at the whole-program blob;
  `filename_or_fatbins` points at a NULL-terminated array of pointers to
  prelinked fatbin blobs (used by JIT linking). In a file this field is
  typically an address inside `.bss` — the runtime fills the array, so a
  static reader cannot follow it (verified: `.nvFatBinSegment` v2 wrapper
  pointed at `0xA65B0`, inside `.bss`).

A reader maps a VMA to a file offset via the host ELF's `PT_LOAD` segments
(`p_vaddr..p_vaddr+p_filesz`) or section `sh_addr..sh_addr+sh_size`, and
range-checks that the target lies inside a section with contents (never
`SHT_NOBITS`, as the v2 `.bss` case shows).

Robust traversal used by `cuobjdump` (and recommended here):

1. If the file itself starts with `0xBA55ED50` → parse it as a blob.
2. If it is a host ELF: read `.nv_fatbin` / `__nv_relfatbin` contents and scan
   for `0xBA55ED50` at aligned offsets; every hit is validated as a blob and
   parsed. The linker concatenates per-object `.nv_fatbin` sections and
   **nvcc itself puts more than one blob in the section**: a real
   `nvcc -shared` output had two blobs, the v2 whole-program blob (864 bytes,
   containing an ELF whose only sections are `.symtab` and `.nv.rel.action`)
   and the v1 image blob (7032 bytes, PTX + cubin). Both are dumped by
   `cuobjdump -lelf` (two ELF entries). Scan until the end of the section.
3. Cross-check with `.nvFatBinSegment` wrappers: resolve `data` and
   deduplicate blobs by file offset. **Do not rely on
   `filename_or_fatbins`**: in the v2 wrapper observed from nvcc it points
   into `.bss` (`0xA65B0`, NOBITS) — the prelinked-fatbin array is populated
   by the CUDA runtime at load time and has no file contents. The wrapper
   itself is in a writable (`W`) alloc section because of this.
4. Legacy: scan for `0x1EE55A01` only under `--legacy-fatbin`, using the
   symbols in §3.

All pointers/offsets are untrusted: bound every array walk, never dereference
a host pointer directly, and reject blobs whose `16 + fatSize` exceeds the
containing section.

### 5. Introducing fatbin into binutils: design

Full integration context (files, hooks, build) is in §2 of
[How this fits into binutils](How-this-fits-into-binutils). The
format-specific conclusions:

#### 5.1 Recommended: read-only BFD object target `nvidia-fatbin`

* `bfd_target_unknown_flavour`, little-endian, `EXEC_P`, section flags
  `SEC_HAS_CONTENTS | SEC_READONLY | SEC_DATA` (not `SEC_CODE`: `objdump -d`
  must not disassemble container bytes).
* `object_p` validates exactly the rules in §2.2 and stores the entry table in
  `tdata`; it must reject anything that does not start with the magic, so it
  cannot collide with ELF/COFF/archives or trigger
  `bfd_error_file_ambiguously_recognized`.
* One `asection` per entry, named
  `.nv.image.<index>.elf.sm_<NN>` / `.nv.image.<index>.ptx.sm_<NN>`
  (use `bfd_make_section_anyway` so duplicate names are allowed). Section
  contents should be the **decompressed** image: set the section size to
  `uncompressedSize` when compressed (`effectiveSize` otherwise) and
  implement `_bfd_get_section_contents` to read the stored range and run the
  LZ4/deflate decoder. Then `objdump -s`, `bfd_get_full_section_contents`
  and `bfd_openr_iovec` recursion all see a real cubin/PTX. `filepos` keeps
  the stored payload offset, so before decompressing `filepos + payloadSize`
  is the real disk range; expose both raw and logical sizes in the image
  metadata (`bfd/nvidia-fatbin.h`). Bound the decompressed size (e.g.
  1 GiB) and validate the LZ4 output length against `uncompressedSize`.
* No symbols, no relocations, no link/write/core/dynamic support.
* Expose the parsed metadata (kind, sm, flags, compressed sizes, offsets) to
  `cuobjdump` through a small non-installed header `bfd/nvidia-fatbin.h`;
  `binutils/` already compiles with `-I../bfd` and includes `elf-bfd.h`, so
  this needs no `bfd.h`/`bfd-in2.h` change.
* Recursion: for each `.nv.image...` section, read its bytes and open a
  **memory BFD** with `bfd_openr_iovec` and target `elf64-nvidia` /
  `elf32-nvidia` (chosen by the payload's ELF class). PTX is bytes, not BFD.
* Decompression lives in the container reader: LZ4 block (required, §2.5),
  deflate via zlib when available, zstd optional. Because section contents
  are the decompressed image, `cuobjdump -xelf/-xptx` and `objdump -s` both
  emit the logical (decompressed) payload; the raw stored bytes are still
  reachable through the metadata (offset + `payloadSize`).

This is option A in [How this fits into binutils](How-this-fits-into-binutils);
options B (private parser only) and
C (archive model) remain rejected for the reasons given there. A is preferred
because it makes the format first-class in BFD (`objdump -h/-s`, `bfd` users,
`objdump -i` lists it), while keeping recursion and NVIDIA presentation in
`cuobjdump`.

#### 5.2 Host ELF is not a BFD target

The wrapper (§4) cannot be a file format: it contains host pointers and
relocations. `cuobjdump` opens the host ELF with BFD, locates
`.nvFatBinSegment`/`.nv_fatbin` via `bfd_get_section_by_name`, slices the blob
out of the section contents, and opens that slice as an `nvidia-fatbin` memory
BFD. This reuses the same parser and bounds checks as a standalone `.fatbin`.

#### 5.3 Extraction and naming

NVIDIA `cuobjdump -xelf/-xptx` names extracted files
`<basename-without-last-extension>.<n>.sm_<NN>.cubin|.ptx`, where `<n>` is a
**per-kind 1-based counter** (ELF images are numbered independently of PTX
images, in blob order). Verified with `cuobjdump -lelf/-lptx`: for
`multi.fatbin` containing PTX first, then sm_80 and sm_86 ELF, the names are
`multi.1.sm_80.ptx`, `multi.1.sm_80.cubin`, `multi.2.sm_86.cubin`.
`-lelf` prints `ELF file <n>: <name>` using the same per-kind counter.
Reproduce this naming for compatibility.

#### 5.4 Acceptance checks for the implementation

1. `objdump -f fatbin` prints `file format nvidia-fatbin`; `objdump -h`
   lists exactly one row per entry with the `.nv.image.*` names.
2. `objdump -s -j .nv.image.0.elf.sm_80` on a `--compress-all` blob starts
   with `7f 45 4c 46` (decompression in the target works).
3. `bfd_openr_iovec` over a section yields an `elf64-nvidia`/`elf32-nvidia`
   BFD with `e_machine == EM_CUDA` and readable `.text.*` sections.
4. `cuobjdump -lelf/-lptx` on the fatbins and the host ELFs of Appendix A/B
   matches the names and counts given there.
5. `cuobjdump -xelf all`/`-xptx all` output is byte-identical to NVIDIA's,
   and to the extraction of the reference parser.
6. Malformed inputs (truncated header/entry, `fatSize` overrun, bogus
   `compressedSize`, LZ4 output-length mismatch, >4096 entries) are rejected
   without reading out of bounds.

### 6. Open questions

* `unknown0/1/2` for ELF entries: `0x00010007` is constant across CUDA 7-era
  and 11.x cubins; hypothesis: an ABI/ISA version encoded as
  `(major << 16) | minor`. Needs a CUDA 12/13 sample to see whether it moves.
* deflate/zstd flags are from public reverse engineering; only LZ4 was
  produced by the toolkit available here. CUDA 12+ may use zstd for `-Xfatbin
  -compress-all`.
* kind `3` and the `-xtext`/`text binary` objects are not covered.
* Payload alignment larger than 8 (e.g. 64-byte for `__constant__`?) was not
  observed; `fatbinary` writes 8.
* Exact behaviour of `version == 2` prelinked lists (JIT LTO) is described from
  source only, not exercised here.

### Appendix A — how the facts were verified

Generated with CUDA 11.5 `fatbinary` (Ubuntu 22.04 `nvidia-cuda-toolkit`):

```
fatbinary -64 --create fb.fatbin   --image3=file=memcheck.sm_80.cubin,kind=elf,sm=80
fatbinary -64 --create multi2.fatbin --image3=...,sm=80 --image3=...,sm=86
fatbinary -64 --create ptx.fatbin  --image3=file=min.ptx,kind=ptx,sm=80
fatbinary -64 --compress=false --create ptxnocomp.fatbin ...
fatbinary -64 --compress-all --create comp.fatbin ...
fatbinary -32 --create fb32.fatbin --image3=file=empty.cubin,kind=elf,sm=20
```

Real nvcc 11.5 output (`--fatbin`, `-c`, `-shared`, link) with the same
parser:

```
a fatbin produced by nvcc 11.5, parsed:
entry 0 @0x10 kind=2(elf) hdr=64 payload=6160 csize=0 sm=80 flags=0x11[64bit|linux]
entry 1 @0x1860 kind=1(ptx) hdr=72 payload=720 csize=719 sm=80 flags=0x2011[64bit|linux|lz4] uncomp=2121
a two-entry fatbin, parsed:
entry 0 @0x10   kind=1(ptx) sm=80 ...          (PTX comes first here)
entry 1 @0x328  kind=2(elf) payload=6160 sm=80
entry 2 @0x1b78 kind=2(elf) payload=6160 sm=86
```

Observed: header `(magic, version=1, headerSize=16, fatSize=len-16)`; ELF
entry header 64; PTX entry header 72; `version=0x0101`; `unknown2` =
`0x70000`/`0x70001` for PTX 7.0/7.1 and `0x10007` for ELF; flags `0x11`,
`0x2011`, `0x10`; two-entry blob starts entry 1 at `entryStart + 64 + 39944`;
LZ4 block decompression of a `--compress-all` cubin reproduces the original
file byte-for-byte (`cmp` clean), and of a default nvcc PTX entry reproduces
the canonical PTX (2121 bytes, leading newlines and trailing NUL included).
PTX payloads from nvcc are compressed by default even without `-compress`;
cubin payloads are not, unless `-Xfatbin -compress-all` is used.

Reference listing (NVIDIA `cuobjdump 11.5`):

```
$ cuobjdump -lelf multi.fatbin
ELF file    1: multi.1.sm_80.cubin
ELF file    2: multi.2.sm_86.cubin
$ cuobjdump -lptx multi.fatbin
PTX file    1: multi.1.sm_80.ptx
```

`cuobjdump -xelf all` / `-xptx all` on the two-entry fatbin produced three
files; all three are **byte-identical** to the files extracted by the
reference parser (including the LZ4-compressed PTX, decompressed and with the
trailing NUL stripped).

### Appendix B — host ELF samples (real nvcc 11.5 output)

A CUDA source file built with `nvcc -ccbin gcc-11`:

```
nvcc -gencode arch=compute_80,code=sm_80 -gencode arch=compute_80,code=compute_80 -c source.cu -o object.o
nvcc ... -Xcompiler -fPIC -shared source.cu -o shared.so
nvcc ... source.cu -o program
```

Observed:

| File | `.nv_fatbin` | `.nvFatBinSegment` |
|---|---|---|
| the relocatable object (ET_REL) | 1 blob, 7032 B, at section+0 | 1 record, 24 B, v1, `data=0`, `.rela.nvFatBinSegment`: `R_X86_64_64` → `.nv_fatbin + 0` |
| the shared object (ET_DYN) | 2 blobs: 864 B (v2 whole-program) + 7032 B (v1), contiguous, section size 0x1ED8 | 2 records, 48 B total: v2 `data=0x86BD0`, v1 `data=0x86F30`; both equal link-time VMAs |
| the PIE executable (ET_DYN PIE) | same two blobs | same two wrappers (at another VMA) |

* The 864-byte blob contains an ELF (784 B) with only `.shstrtab`, `.strtab`,
  `.symtab`, `.nv.rel.action` — the relocation-action image used for JIT
  linking (`e_flags=0x500550`), not code. `cuobjdump -lelf` on the shared
  object lists it as the first sm_80 cubin, and the code cubin from the
  second blob as the second sm_80 cubin.
* The v2 wrapper's fourth field is in `.bss` (0xA65B0), as noted in §4.
* `.nv_fatbin` sections are `A` (alloc) only; `.nvFatBinSegment` is `WA`
  (writable).
* `__nv_module_id` is a separate string section (e.g. 15 bytes).

A pure-python reference implementation finds and validates all of the above:
it parses blobs, decompresses LZ4 payloads and extracts images with
NVIDIA-compatible names.

### Appendix C — wrappers are advisory; the section scan is authoritative

The wrapper cross-check scans every section with contents for blob magic and
separately resolves every `__fatBinC_Wrapper_t` data pointer (24-byte record
on LP64, 16-byte on ILP32). It requires that each resolvable, file-backed
wrapper reference is found by the scan.

| File | Type | Wrappers | Blob refs | Scanned | Result |
|---|---|---|---|---|---|
| the synthetic shared object | ET_DYN | 1 (v1, `data=0`) | 0 | 1 at `.nv_fatbin+0` | OK |
| the synthetic PIE | ET_DYN | 1 (v1, `data=0x2000`) | 1 | 1 | OK |
| the synthetic executable | ET_EXEC | 1 (v1, `data=0x402000`) | 1 | 1 | OK |
| the nvcc 11.5 shared object | ET_DYN | 2 (v2 + v1) | 2 (`+0`, `+0x360`) | 2 | OK |
| the nvcc 11.5 executable | ET_DYN | 2 (v2 + v1) | 2 | 2 | OK |

Conclusions:

* In a shared object whose wrapper pointer is filled by a dynamic
  `R_X86_64_RELATIVE` relocation, the stored value is 0; the wrapper is
  useless to a static reader, while the `.nv_fatbin` scan still finds the
  blob. This is exactly the synthetic shared object (built with a
  `__attribute__((section(".nv_fatbin")))` blob and a zero pointer).
* The v2 wrapper's fourth field points into `.bss` (`0xA65B0` in the shared
  object, `.bss` starts at `0xA65A0`), i.e. at a runtime array of
  prelinked fatbins that has no file bytes.
* Multiple blobs concatenated in one `.nv_fatbin` are found independently of
  the wrappers (the shared object: 864-byte relocation-action ELF + 7032-byte
  code fatbin).
* Therefore cuobjdump's algorithm is correct: scan `.nv_fatbin` /
  `__nv_relfatbin` for magic, validate each container, and use wrappers only
  as a consistency check. The v2 `.bss` pointer must be ignored statically.

