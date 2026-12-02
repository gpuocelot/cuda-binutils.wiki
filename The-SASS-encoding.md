# The SASS encoding: how an instruction is encoded, and what is built on it

SASS is the machine code inside a CUDA cubin.  This page describes how NVIDIA
encodes it — where the opcode lives, where the operands live, how wide an
instruction is, and what the printed text leaves out — and how the
table-driven disassembler of the fork is built on top of that encoding.  It
matters because everything else in the fork follows from it: a field that the
printer does not print is a field the assembler cannot fill, and an
instruction NVIDIA never defined is an instruction nobody can assemble.

Status: research result, 2026-11-07. Scope: `cuobjdump -sass` / `objdump -d` for NVIDIA
cubins in binutils 2.47. No NVIDIA code is to be copied: the headers below are used as a
source of encoding *facts* (opcode values, field bit ranges); all emitted code must be
newly written (binutils is GPLv3, the NVIDIA headers are proprietary).

## 1. Verdict

A table-driven SASS disassembler is feasible for **Volta, Turing, Ampere and (with
caveats) Hopper**, using only NVIDIA's published assembler headers:

| cubin arch | header used | opcode match on real cubin | field-level encodings |
|-----------|-------------|---------------------------|------------------------|
| sm_70, sm_72 (Volta) | `gv10x_sass.h` | **100% / 99.7%** | 899 |
| sm_75 (Turing) | `tu10x_sass.h` | **100%** | 1753 |
| sm_80/86/87 (Ampere) | `ga10x_sass.h` | **100%** | 1894 |
| sm_90 (Hopper) | `ga10x_sass.h` (approximation) | **99.9%** | 1894 |
| sm_50/60/62/53/35 (Maxwell/Pascal/Kepler) | `gm10x_sass.h` | 64% + missing control-flow opcodes | 1025 |
| sm_20/30 (Fermi) | `fermi_sass.h`, `gk10x_sass.h` | fragmentary (small partial headers) | few |

Maxwell/Pascal are *partially* decodable: `gm10x_sass.h` gives predicate/register/immediate
field ranges, but the opcode table omits branch/control-flow encodings (the frequent
`0x001`, `0x003`, `0x1c0` words in an sm_50 cubin are BSSY/BSYNC/SSY-class instructions
whose constants are absent), and its opcode field is at a different place (see 2).
Fermi/Kepler headers are explicitly "partial sets" and are not enough.

Milestone 1 should therefore promise: **sm_70+ disassembly with generic operand
formatting**; stubs (raw `.word` lines) for older archs. That is already useful and
matches where NVIDIA's own tooling matters today.

## 2. Instruction encoding (measured)

* **Volta and newer**: 16 bytes per instruction, split into a LO 64-bit word at offset 0
  and a HI 64-bit word at offset +8. Opcode = **LO bits 11:0** (a plain 12-bit value).
  Measured by matching the 531/497/305 opcode constants from `ga10x`/`tu10x`/`gv10x`
  against every 16-byte group of extracted cubins: 100% hit rate at bit offset 0, next
  best candidate ~45% at a wrong offset. Therefore `v = lo & 0xfff`; the rest of LO and
  all of HI are operands (HI field bit numbers in the headers are 64..127 and are applied
  modulo 64 to the HI word).
* **Fermi through Pascal**: 8 bytes per instruction; opcode lives in the top bits
  (bits 63:52 for the `gm10x` family, i.e. a constant such as `0xefd0000000000000`), with
  control bits inside the same word. A 960-byte `.text` section held 120 instruction
  words, confirming 8-byte granularity.
* **Arch selection**: cubin `e_flags & 0xff` is the SASS SM number (sm_80 → `0x50`,
  sm_50 → `0x32`, sm_70 → `0x46`, sm_90 → `0x5a`; measured: sm_80 e_flags `0x500550`,
  sm_90 `0x5a055a`, sm_72 `0x480548`). Bits 16..23 mirror the *PTX virtual* SM
  (`(e_flags >> 16) & 0xff`), bit 0x400 means 64-bit addressing. Only the low byte may
  select the SASS table.
* `.text.<kernel>` sections are aligned 32 (sm_50) or 128 (sm_80+); size is always a
  multiple of the instruction size; there is no `sh_entsize` hint, so the size must come
  from the arch.

## 3. What the headers contain

`gm10x/tu10x/ga10x_sass.h` are generated assembler tables with three layers:

1. `ARCH_OPCODE_<NAME> <value>` — opcode constants (aliases included, e.g. `BRACBU_PIPE`
   and `BRA` are the same value 0x947; `IADD3_IMM__RSIR_RIR` = 0x810).
2. `ARCH_INST_<NAME>_<part>(params...)` — one encoder macro per *encoding variant*,
   composed of `OPCODE | SET_FIELD_BITS_<width>_<hi>_<lo>_<field>(param) | ...`.
   `part` is `_LO`/`_HI`/`_LO_ALL`/`_HI_ALL`/`_ALL`: for Volta+ the LO half carries the
   opcode and most operands, the HI half carries the extra operands (e.g. `S2R`'s special
   register is `HI` bits 79:72).
3. Keyword enums (`ARCH_KEYWORD_<MOD>_<VALUE>`) for literal modifiers (`.E`, `.U8`,
   `.STRONG.SM`, cache policies, ...).

Layer 2 is the key: it gives, per instruction, the *ordered operand list* (macro parameter
order matches printed operand order) and every operand's bit range and width. Example
(Ampere):

```
#define GA10X_INST_S2R_LO_ALL(Pg_LO,Rd_LO)  GA10X_OPCODE_S2R |
    GA10X_SET_FIELD_BITS_3_14_12_Pg_LO(Pg_LO) |
    GA10X_SET_FIELD_BITS_8_23_16_Rd_LO(Rd_LO)
#define GA10X_INST_S2R_HI_ALL(SRa_HI,req_bit_set_HI) 0x0ULL |
    GA10X_SET_FIELD_BITS_8_79_72_imm8_HI(SRa_HI) | ...
```

What is **missing**: scheduling/control fields (stall count, yield, write/read barrier,
dependency barriers). They appear only as reserved/unused bit ranges in the headers. So
the `{ /* control info */ }` annotation block that nvdisasm prints cannot be produced from
the published headers; milestone 1 omits it (the decoder can still show the raw HI word when asked).

## 4. Worked decodes (real instructions, sm_80 `memcheck` cubin)

A decoder that parses the `GA10X_INST_*` macros and decodes 16-byte groups
produced the following.  The first bytes of the `.text.MCICperAccess` kernel
decode as:

```
/*0000*/ IADD3 R1, R1, 0xfffffff8, RZ            ; lo=fffffff801017810 op=0x810
/*0010*/ STL  [R1+0x0], R17                      ; lo=0000001101007387 op=0x387
/*0020*/ LD   R3, [R6+0x8]                       ; lo=0000000806037980 op=0x980
/*0030*/ YIELD                                   ; lo=0000000000007946 op=0x946
/*0040*/ BSSY 0xe8                               ; lo=000003a000007945 op=0x945
/*0050*/ IMAD  RZ, RZ, RZ, RZ                    ; lo=000000ffff007224 op=0x224
/*0060*/ ISETP ...                               ; lo=000000ff0300720c op=0x20c
/*0070*/ BRA   0x3fa80                           ; lo=0000000000d88947 op=0x947
```

The same kernel decodes identically on sm_70/sm_75/sm_90 (same source, same layout). Field
values for the first instruction: `Pg=7 (PT)`, `Rd=1`, `Ra=1`, `Sb=0xfffffff8`, which is
exactly `IADD3 R1, R1, -8, RZ` — a normal prologue stack adjustment, so the field
positions are verified, not guessed.

Caveats visible in this example: mnemonic canonicalisation (`STL_SIMMOFFSET` → `STL`,
`ISETP_RRR_RRR_NOEX` → `ISETP`) and operand presentation (constant-bank folding into
`c[bank][ofs]`, special-register names for `S2R`, branch targets as offsets) need a small
curated table on top of the generated one.

## 5. Output format to imitate

The in-tree CUDA debugger shells out to the real tool and parses its output, which documents
the format:

```
code for sm_13
        --------------
                Function : DISASSEMBLY
        /*0000*/         MOV.U16 R1L, g [0x1].U16;
```
newer:
```
	/*0000*/ 	/*0xlx*/ 	MOV R1, R0 { OPEX/ANNOTATION };
```
The code searches for the literal `*/ \t` and takes the rest of the line, so the
instruction line is `/*<hex offset>*/ \t<mnemonic> <operands>;`. Everything else in the
format (the `Function :` banner, `.headerflags`, per-instruction encoding comment lines
`/* 0x... */`) is conventional; only `code for sm_<N>`, `Function : <name>` and the
`/*addr*/` prefix are directly evidenced here. Matching those three is enough for
`cuobjdump` compatibility with the debugger's use case.

## 6. Design for binutils

**Placement**: keep the decoder in `opcodes/`, not inside `binutils/cuobjdump.c`.
Rationale: `objdump -d` on a cubin should work as soon as the ELF target is registered;
`cuobjdump` is then a thin program that walks fatbin containers and calls the same
`print_insn_*`; and binutils' convention is that instruction decoding belongs to opcodes.
BFD gets a new architecture (`bfd_arch_cuda`) whose `mach` is the SM number, so
`objdump -m cuda:sm_80` and the ELF target's `disassembler()` can select the table.

**Table schema** (generated, one file per architecture family):

```c
struct cuda_sass_operand {
  unsigned char width;      /* bits */
  unsigned char hi, lo;     /* global bit numbers 0..127, lo/hi in the 128-bit insn */
  unsigned char kind;       /* CUDA_OP_PRED, _GPR, _UGPR, _IMM, _CBANK, _BAR, ... */
  const char *name;         /* "Rd", "Sb", ... used for wording/debug */
};
struct cuda_sass_insn {
  unsigned short opcode;    /* 12-bit value, Volta+ */
  unsigned short mnemonic;  /* index into string table */
  unsigned short first_op, nops;
};
```

Decoder: `op = le64(lo) & 0xfff`; binary/linear search the per-arch array; print guard
(`Pg` field: 7 = no predicate, else `@P0`/`@!P0`), mnemonic, then operands in order with
kind-specific formatting. Multiple encodings share an opcode (152 of 531 Ampere opcodes
have more than one field layout; most are pure aliases such as `_LO_ALL` vs `_LO`, a few
are real variants like `TXQ` vs `TXQ_B`). Strategy: merge the `_LO` and `_HI` halves of an
instruction name into one entry, prefer the `_ALL` variant, and where layouts genuinely
differ choose the first by a stable ordering; a secondary discriminator bit can be added
later without ABI concerns because the table is internal.

**Generator**: the tables are generated, not written by hand.  A generator (which
lives outside this repository) parses the headers into the schema and emits
`opcodes/cuda-sass-<family>.c` plus a `cuda-sass.h`. Generated files are checked in (binutils releases ship generated tables;
this avoids a Python build dependency and keeps `make` simple). Each output file carries a
provenance comment: derived from encoding tables, not copied code. The generator is
re-runnable when a new architecture header appears.

**Milestones**:
1. sm_70/75/80/86/87/90: opcode, guard predicate, GPR/UGPR, immediates, basic
   const-bank operands; unknown opcodes printed as `.word 0x...;`. No scheduling block,
   no relocation-aware branch targets.
2. Canonical mnemonics/modifiers, S2R special-register names, const-bank folding,
   branch targets resolved via ELF symbols/relocations, `.headerflags` banner,
   per-instruction encoding comments.
3. Scheduling/control annotation block and Maxwell/Pascal (needs either more headers or
   an external encoding reference; **not** available in the published headers).

**Risks / limits**:
* sm_90 is decoded with the Ampere table: opcode values match almost perfectly, but
  Hopper-only instructions and changed operand layouts will be wrong. Mark such output
  as "best effort for sm_90+" or gate it behind `-M cuda=ga10x`.
* Blackwell (sm_100/120) is entirely absent from the published headers; raw ELF dump only.
* Maxwell/Pascal control-flow opcodes and any Fermi/Kepler support require encoding data
  not present here; plan them as "unsupported arch, ELF dump still works".
* The headers give *no* control/scheduling bits, so output cannot be byte-for-byte
  identical to nvdisasm/cuobjdump; compatibility target is the `/*addr*/ mnemonic op;`
  line consumed by the debugger.
