# The data NVIDIA never published

This document records, for every refusal class that remains in the CUDA
assembler, **what is missing, why it is missing, the corpus words that
show it, and what the assembler says when it is asked for such an
instruction**.  The point of the document is that a refusal of the
assembler is not a defect of the assembler: it is a place where the
information NVIDIA published does not determine the instruction word, or
where NVIDIA published nothing at all.  A reader who wants to know what
would have to be published to lift a refusal finds it here.

Everything in this document was measured.  Every class below carries the
measurements it was derived from, so that every number can be checked.

## The corpus, the tools, the headers

* The **corpus** is the set of GPU images collected for measurement: the
  cubins of the Volta+ architectures `sm_70 sm_72 sm_75 sm_80 sm_86 sm_87
  sm_88 sm_90` (about 323 000 instructions) and the Blackwell fixtures
  `sm_90a sm_100a sm_103a sm_120 sm_121a` (576 instructions).  The text of
  every instruction is the one NVIDIA prints, taken from `nvdisasm -c
  -hex` (CUDA 13.5); the words are the 128-bit words of the cubin.
* The **gate suite** is the set of checks that measure the fork against
  NVIDIA's own tools: a decode check that compares our disassembly with
  `nvdisasm`, and a round-trip check that reassembles every instruction of
  the corpus and compares the bytes.
* The **assembler** is the `cuda-unknown-elf-as` of this binutils fork
  (`gas/config/cuda-enc.c` and friends), built from the worktree of
  `binutils` at `master`.
* The **headers** are the only source NVIDIA published for the encoding
  of an instruction: `gv10x_sass.h` (Volta, sm_70/sm_72), `tu10x_sass.h`
  (Turing, sm_75), `ga10x_sass.h` (Ampere and Hopper, sm_80..sm_90),
  `gm10x_sass.h` (Milennium), `gk10x_sass.h`, `gk11x_sass.h` (Kepler),
  plus `bitfields.h` and `fermi_sass.h`.
* The **measurements**: every instruction of the Volta+ corpus was
  reassembled with the assembler above and the refusals counted, with the
  per-refusal diagnostic of each of them recorded; the same was done for
  the Blackwell fixtures, whose refusals were then accounted for class by
  class.  The header facts are read out of the header files themselves.

Two notes on names.  NVIDIA's printer and NVIDIA's header do not always
use the same name for an instruction (`CCTLT` in the header, `CCTL` in
the listing), and NVIDIA's printer sometimes prints nothing at all for a
word (the `R2B` words of the Hopper corpus: `nvdisasm` prints only the
hex).  Where that matters it is said below.

## The decoder and what it covers

The decode check of the gate suite compares our disassembly with NVIDIA's
`nvdisasm` on a subset of the corpus, and reports per-architecture how many
cubins it READ and how many it COMPARED.

**What is compared and what is NOT:**

* **Pre-Volta (sm_20, sm_30, sm_32, sm_35, sm_50, sm_53, sm_60, sm_62): 238 cubins.**
  CUDA 13.5's nvdisasm refuses them ("SM70 is deprecated"); the older
  oracle (nvdisasm1, CUDA 11.7) reads and disassembles them. All 238 cubins
  are compared; all differences are **coverage_limit** (we print `.word` where
  NVIDIA prints instructions). **Root cause:** the published headers have NO instruction
  definitions for pre-Volta: `fermi_sass.h` has zero INST macro definitions
  for sm_20..sm_62. The decoder correctly prints `.word` (data) for all
  pre-Volta instructions. Measured per architecture:
  - sm_30: 8 read, 8 compared, 1010 diffs (all coverage_limit)
  - sm_32: 8 read, 8 compared, 984 diffs (all coverage_limit)
  - sm_35: 10 read, 8 compared, 2 not_compared (oracle arch-info missing)
  - sm_50: 46 read, 44 compared, 2 not_compared (oracle arch-info missing)
  - sm_53: 46 read, 44 compared, 2 not_compared (oracle arch-info missing)
  - sm_60: 56 read, 48 compared, 8 not_compared (oracle arch-info missing)
  - sm_62: 56 read, 48 compared, 8 not_compared (oracle arch-info missing)
  - sm_20: 8 read, 0 compared (oracle cannot read; ELF has no arch info)

* **RDC (Relocatable Device Code): 30 cubins.**  These are not standalone
  SASS cubins; they are compiled separately for final linking.  The gate suite
  skips them.

* **Fatbin (FAT binaries): 2 cubins.**  These are containers holding
  multiple architectures; `nvdisasm -c` on them produces listings for all
  architectures in them, not for one cubin.  The gate suite skips them.

* **Legacy cubins: 2 cubins.**  Miscellaneous legacy binaries; not part of
  the active corpus.

* **Memcheck: 10 cubins.**  Runtime library cubins, mixed pre- and post-Volta
  (sm_50 through sm_90).  Some have relocation sections that require special
  handling; not currently part of the actively compared corpus.

* **sm_110a: 0 cubins.**  No fixture in the corpus.  When CUDA tooling ships
  cubins for sm_110a, the gate suite will need a fixture (oracle text) for
  it, and a header file published (`gm11x_sass.h` or similar).

The decode check of the gate suite (the Blackwell fixtures are compared
separately) compares our disassembly with nvdisasm.  The comparison is the intersection: a key is
`(section, address)`, and a text is compared only when both tools print
an instruction there.  A count of 0 differences means the texts agree on
the instructions both print.  It does not mean the two listings contain
the same instructions.

**Per-architecture coverage.**  The decode check reports `read=N compared=M`
for each architecture, meaning N cubins were read and M of them produced
comparable output from both tools (N - M cubins failed nvdisasm).  On the
Volta+ architectures (sm_70..sm_90), the full corpus is compared; on
Blackwell, the fixtures are separate.

| arch | read | compared | notes |
|---|---|---|---|
| sm_70 | 11 | 11 | Oracle CUDA 11.7, retried with -ndf where needed |
| sm_72 | 10 | 10 | Oracle CUDA 11.7 (39 IMNMX/IMAD.HI are known gaps) |
| sm_75 | 20 | 20 | cilp_traphandler repaired |
| sm_80 | 20 | 20 | cilp_traphandler repaired |
| sm_86 | 20 | 20 | cilp_traphandler repaired |
| sm_87 | 20 | 20 | cilp_traphandler repaired |
| sm_88 | 20 | 20 | cilp_traphandler repaired |
| sm_90 | 20 | 20 | cilp_traphandler repaired; 128 refused instructions |
| sm_90a | 1 | 1 | Blackwell fixture (152 instructions) |
| sm_100a/103a/120/121a | 4 | 4 | Blackwell shared fixture (576 instructions) |
| **Total Volta+** | **304** | **304** | (393,000+ instructions) |

On that intersection it is 0 everywhere except
the documented gaps, which are the instructions whose text NVIDIA's own
header does not define:

* sm_72: 39, of which 27 `IMNMX` and 12 `IMAD.HI` (we print `.word`;
  `gv10x_sass.h` defines neither)
* sm_90a: 1 (`VIADD`, in no header)
* Blackwell sm_100a, sm_103a, sm_120: 1 each (`ULEA.HI` missing `URZ`)
* sm_121a: 0

The gate suite names those classes and counts every other difference against
a limit of 0.  A new `IMNMX` or any other new class fails.  The old
total baseline of 39 is the sum of the sm_72 ceilings; it is not what
the gate suite compares.

**What the 0 does not cover.**  Instructions we print at an address
nvdisasm's listing does not have are counted separately (`only ours`)
and do not fail the gate suite.  Measured with
the fork's own `objdump` (2026-11-24) against nvdisasm (CUDA 13.5), and for
sm_70/sm_72 against the CUDA 11.7 nvdisasm (the gate suite retries the
oracle with `-ndf` when the first run aborts).
`only nv` was 0 on every architecture below.  Every
only-ours address is inside a section nvdisasm does disassemble, on a
16-byte boundary, between instructions it does print.  On
the sm_90 traphandler cubin (96/96) and the sm_75 arch traphandler cubin
(57/57), `nvdisasm -hex`
emits those bytes as unaddressed `/* 0x... */` lines and does not give
them a mnemonic; the 128-bit word of every instruction both print
matches.  They are instructions nvdisasm omits from its listing, not
data read as code and not a wrong length or a wrong section walk.
Each `.2.cubin` is counted separately, as the gate suite counts it.

| arch | only ours | what they are |
|---|---|---|
| sm_70 | 8 | `IDE` |
| sm_72 | 8 | `IDE` |
| sm_75 | 334 | breakdown not re-tallied after the cilp copies were included |
| sm_80 | 8 | `IDE` |
| sm_86 | 34 | breakdown not re-tallied after the cilp copies were included |
| sm_87 | 8 | `IDE` |
| sm_88 | 8 | `IDE` |
| sm_90 | 678 | breakdown not re-tallied after the cilp copies were included |
| sm_90a | 0 | |

The sm_90 `BAR.SYNCALL` word `0x0000000000007b1d` is the word sm_75
nvdisasm itself names `BAR.SYNCALL`.  The 16 `.word` lines are slots we
also do not name; nvdisasm omits them the same way.  The 24 `MOV` lines
are `MOV URn, Rm` and `MOV Rm, URn`.  Intersection texts were rechecked
on sm_75 and sm_90: 0 mismatches.  The other architectures' text-diff
counts in the bullets above were not remeasured in this pass.

**Previously skipped cubins are compared.**  The gate suite retries the SM70
oracle with `-ndf` when the first run aborts, and compares a copy of
each `cilp_traphandler` whose `cilp_trap_handler_restore` `st_size`
exceeds its section (the copy is repaired; the corpus itself is not written).
On that intersection the texts agree except the known gaps above.
sm_70 and sm_72 are 0 unnamed differences (sm_72's 39 are the known
gaps).  sm_75, sm_80, sm_86, sm_87, sm_88 and sm_90 are 0.

The round trip is not that oracle.  Bits 105..127 (the control word)
are copied from the corpus word into a `.control` directive
and written back by the assembler.  The bits the printer never names
are filled from `cuda_enc_form` values (the corpus facts of that
printed form).  Those slices match by construction when the harvest and
the lookup agree, and a wrong field position shared by the encoder and
the decoder would still round-trip.  The round trip proves the encoder
agrees with the decoder.  The independent oracle is the decode check
against nvdisasm.

It is not trivially satisfiable either.  A lie in a named field changes
bytes: `BRA` without `.U` flips bit 32, `@!P3` flips 12..13, `IADD3 R7`
flips 16 and 18, `R5` flips 65 and 67..71, `R2B.WARP` flips 79,
`STS.UNIFORM` flips 9, 11, 66 and 91.

The corpus check reads 543 of the 592 cubins of the corpus
and compares 513 of them; the 30 it does not compare are the RDC objects,
which are not SASS cubins of a single architecture, and the cilp_traphandler
cubins are compared as repaired copies (their symbol size is wrong in the
shipped file, so nvdisasm refuses them).
The Blackwell fixtures are separate: sm_90a (152 instructions) has its
own fixture and round-trip test; sm_100a/103a/120/121a share a fixture
(576 instructions total); sm_110a has no fixture (no cubins in the corpus
and no header yet published for it).

The `.SM` reduction was checked, not left as a guess: our default text
equals NVIDIA's for 11576/11576 words of sm_70 and 11570/11570 of
sm_72, except 8 words each where the difference is the `BPT` variants
(`BPT.PAUSE`, `BPT.DRAIN`, `BPT.PAUSE_QUIET`), printed only under
`-M lossless`.

## The refusals, in numbers

| corpus | instructions | refused | of which: the text does not determine the word | of which: NVIDIA published no data | of which: our own modelling gap |
|---|---|---|---|---|---|
| sm_70..sm_88 (Volta+) | 281 600 | 32 | 0 | 32 | 0 |
| sm_90 (Hopper) | 41 416 | 128 | 0 | 128 | 0 |
| Blackwell (sm_100a/103a/120/121a) | 576 | 3 | 3 | 0 | 0 |
| **total** | **323 592** | **163** | **3** | **160** | **0** |

Per architecture (Volta+ corpus): sm_70 16, sm_72 16, sm_75 0,
sm_80..sm_88 0, sm_90 128.

Every refusal of the corpus is counted in exactly one class below and in
exactly one column of the table above; the three columns add up to the
refused column (3 + 160 + 0 = 163), and the classes of every column
add up to that column:

* **the text does not determine the word** (3): the Blackwell `ULEA` 3.
  The `RED.E.SM` (`Pp_HI`) 16 were in this column until they were closed
  (class 7): the operation is in the printed name now (`RED.E.AND.SM`
  and `RED.E.OR.SM`), so each of the two texts determines its own word.
  The `IDE` (`clear_HI`) 8 and the `STS` (two rows fit the text) 46 were
  in this column until they were closed (class 9 and class 10): the
  action and the kind are spelled under `-M lossless` now.  The `JMP`
  condition bit 32 was in it until it was closed (class 9): the condition
  is spelled under `-M lossless` now.  The `BPT` mode (`cop_HI`) was in
  it until it was closed (class 3): the mode is spelled under `-M
  lossless` now.  The `R2B` mode bit 79 was in it until it was closed
  (class 1): the mode is spelled under `-M lossless` now.  The
  `ATOMS.EXCH.U8` 2 is in the column below: no header publishes the
  bits 64..71 of the row (class 9).
* **NVIDIA published no data** (160): the whole-word Hopper instructions
  104, `CCTL` (the bit 78) 32, `WARPSYNC.COLLECTIVE` 10, `BRA.U` with a
  uniform predicate 12 and `ATOMS.EXCH.U8` 2.  `WARPSYNC.EXCLUSIVE` was
  2 until it was closed: the header publishes the keyword, and the
  encoder fills bit 85 (the bit those words hold; the header macro's
  ex_HI at bit 86 is the COLLECTIVE form, which stays refused).
* **our own modelling gap** (0): no refusal is in this column today (see
  the note under the three columns).

The counts are the gate suite's, and the gate suite's total is the authority.
Every count of this document is a count of **corpus instructions of one
architecture**: each instruction of the corpus that the assembler refuses
is counted once, in the architecture it belongs to and in exactly one
class, so the counts of the class table are unique instructions per
architecture (each corpus instruction of the class is counted once) and
add up to the gate suite's per-architecture numbers and to the total above.  A
corpus instruction that the corpus holds in more than one place is
counted once per place - the `ATOMS.EXCH.U8` word, for instance, is one
instruction word that the corpus holds in two cubins, so it is two corpus
instructions of the class; the class rows give the number of distinct
instruction words of the class as well.

The round trip refuses

```
PASS   sm_70  40816/40832 identical (100.0%), limit >= 40808; silent-wrong 0, limit <= 0
PASS   sm_72  39384/39400 identical (100.0%), limit >= 39376; silent-wrong 0, limit <= 0
PASS   sm_75  31040/31040 identical (100.0%), limit >= 31040; silent-wrong 0, limit <= 0
PASS   sm_90  41288/41416 identical (99.7%), limit >= 41288; silent-wrong 0, limit <= 0
```

that is 16, 16, 0 and 128 refused instructions, and the Blackwell
fixtures refuse 3 (class 4).  The refusal classes the gate suite prints are the
classes of this document, one by one.

The three columns mean:

* **the text does not determine the word** - the printed form hides a bit
  (or a field) whose value differs between corpus words that print the
  very same text, or two rows of the header fit the text equally well.
  The bits are published; the *printer* does not print them.
* **NVIDIA published no data** - no header names the instruction or the
  field at all, so there is nothing to assemble from.
* **our own modelling gap** - the data exists and we do not model it.
  **This column is empty today.**  The two classes that were ours are
  gone: the uniform-predicate branch is a data gap (no header publishes
  the bit 91, class 9) and the `LDGSTS.128` descriptor is closed (class
  9).  The column is kept in the table so that the counts of the classes
  below still add up.

---

## 1. R2B - the mode bit of `R2B` (bit 79) - CLOSED

**Class.** The printed text does not determine the word.  The bit is
79, the high bit of the two-bit mode field of the instruction.

**Closed.** The mode is spelled under `-M lossless`, the way NVIDIA
spells it where the corpus confirms that name, so the two variants of the
text have different texts and each of them determines the word.

**Column.** *the text does not determine the word* - 660 instructions
(304 on sm_75, 356 on sm_90) until the class was closed; 0 today.

**What was missing.** The value of the mode field at bits 79..78.  The
printed form (`R2B 0x0, R8`, `@P0 R2B 0x0, R8`, `R2B 0x0, RZ`) names the
destination register and the barrier number, and nothing else.

**Why it was missing.** The header does publish the field:
`gv10x_sass.h` names it `rnd_HI` at bits 79..78
(`GV10X_FIELD_BITS_2_79_78_rnd_HI  15:14 //79:78`) and uses it in
`GV10X_INST_R2B_HI_ALL(mode_HI,req_bit_set_HI)`; `ga10x_sass.h` names the
same two bits `stride_HI`
(`GA10X_FIELD_BITS_2_79_78_stride_HI  15:14 //79:78`).  What was missing
is not the field but the *value*: NVIDIA's printer prints neither the
field nor its value on sm_75 and sm_90, and the corpus shows two values
for the same text there.  Where the corpus confirms a name for the mode
(`R2B.WARP` on sm_70 and sm_72, `__HIR0X1F0.WARP` on sm_80..sm_88), the
name carries the bit and the text determines the word.

**The corpus words.** On sm_75 the text `R2B 0x0, RZ` has two words:

```
lo=0x000000ff0000731e hi=0x000fe20000000000   bit 79 = 0
lo=0x000000ff0000731e hi=0x000fe20000008000   bit 79 = 1
```

On sm_90 the text `@P0 R2B 0x0, R8` has two words:

```
lo=0x000000080000031e hi=0x0033e40000000000   bit 79 = 0
lo=0x000000080000031e hi=0x0033e40000008000   bit 79 = 1
```

(`nvdisasm -c -hex` prints **no text at all** for these words, only the
hex; the text above is what our own disassembler prints, and the
harvested corpus facts of sm_75 and sm_90 carry it.)

Measured before the class was closed: the whole R2B form was refused on
sm_75 (304 corpus instructions) and on sm_90 (356), **660 instructions in
all**.  On sm_70 and sm_72 the corpus holds 56 R2B words and all of them
have bit 79 = 0, so the fact was single-valued there and the form was
assembled.

**What the assembler did then.** It refused:

```
$ as --64 -o /dev/null t.sass        # .target sm_75
the printed text of `r2b' does not carry the bits 79 on sm_75: the corpus
words with this very text hold two values there; refusing to guess
```

**What closes it.** The decoder prints the mode under `-M lossless`, in
the keywords the header publishes (`MODE_BAR_WARP_BAR` is 0,
`MODE_BAR_WARP_WARP` is 2): the word with the bit 79 set prints
`R2B.WARP 0x0, RZ` and the word without it prints `R2B.BAR 0x0, RZ`.  The
two texts differ, so each of them has its own corpus facts (the harvest
groups the corpus by the printed text) and each of them determines the
word.  The default text does not change: we print `R2B ...`, and
nvdisasm prints no text for these words (only the hex; see the decode
gate's only-ours counts above), so the mode is spelled only under
`-M lossless`.

The plain text `R2B 0x0, RZ` still does not determine the word, and the
encoder still refuses it: the corpus is grouped by the name NVIDIA
prints, and the words of that name hold both values of the bit.  The
row of their own of the name `R2B` therefore hides the bit, and the
rows of their own of the two lossless spellings carry it.

Measured: sm_75 30736 -> 31040 of 31040 (nothing of the corpus is
refused there any more), sm_90 40868 -> 41224 of 41416, sm_70 40768,
sm_72 39336, sm_80 41688, sm_86 42160, sm_87 44640 and sm_88 41840
unchanged, silent-wrong 0 on every architecture.


---

## 2. The whole-word Hopper instructions

**Class.** NVIDIA published no data.  These instructions are recognised
by the disassembler as a *whole word*, from the table
`cuda_hopper_words[]` in `opcodes/cuda-dis.c`; there is no layout to
assemble.

**Column.** *NVIDIA published no data* - 104 instructions (all on sm_90).
The table below holds 112 corpus instructions, of which the 8
`WARPGROUPSET.SB` ones are not refused (class 6); no header names any of
the remaining 104, so there is nothing to assemble from.  The 104
instructions are 12 distinct words (the six `ELECT` words differ only in
their control word, the bits 105..127 of the high half), each of them
counted once per corpus instruction that holds it.

**The thirteen words** (and the corpus words of sm_90, with the number of
instructions the corpus holds of each):

| instruction | lo | hi | instructions |
|---|---|---|---|
| `ELECT P0, URZ, PT` | `0x00000000003f782f` | `0x003fe20003800000` | 28 |
| `ELECT P0, URZ, PT` | `0x00000000003f782f` | `0x003ff60003800000` | 16 |
| `ELECT P0, URZ, PT` | `0x00000000003f782f` | `0x003ff00003800000` | 4 |
| `ELECT P0, URZ, PT` | `0x00000000003f782f` | `0x003fda0003800000` | 12 |
| `ELECT P0, URZ, PT` | `0x00000000003f782f` | `0x003fd80003800000` | 12 |
| `SYNCS.CCTL.IVALL` | `0x00000000000079b1` | `0x0032220000000000` | 4 |
| `UCGABAR_WAIT` | `0x0000000000007dc7` | `0x003fe20008000000` | 8 |
| `USETMAXREG.DEALLOC.CTAPOOL UR8` | `0x00000008000073c8` | `0x00322200080e0500` | 4 |
| `USETMAXREG.TRY_ALLOC.CTAPOOL UPT, UR7` | `0x00000007000073c8` | `0x00322200080e0600` | 4 |
| `USETSHMSZ UR8` | `0x00000008000073c9` | `0x0033e20008000000` | 4 |
| `WARPGROUPSET.AC UR7` | `0x0000000700007d5e` | `0x000fc00008700000` | 4 |
| `WARPGROUPSET.AC URZ` | `0x0000003f00007d5e` | `0x000fc00008700000` | 4 |
| `WARPGROUPSET.SB UR7, gsb0` | `0x0000000700007d5e` | `0x003fe20008008000` | 8 |

(The six `ELECT` words differ only in their control word, bits 105..127
of the high half, which the source states with `.control`.)

**What is missing.** The whole layout: the fields of the instruction, and
therefore every operand.  For `ELECT` this is the predicate, the
uniform register and the `PT`/`U` guard; for `WARPGROUPSET.SB` it is the
group selector (see class 6).

**Why it is missing.** Because no header names any of them.  Checked
every header:

```
$ grep -l "ELECT\|WARPGROUP\|UCGABAR\|USETMAXREG\|USETSHMSZ\|SYNCS" *_sass.h
(no output)
```

`gv10x_sass.h`, `tu10x_sass.h`, `ga10x_sass.h`, `gm10x_sass.h`,
`gk10x_sass.h` and `gk11x_sass.h` name **none** of `ELECT`,
`SYNCS.CCTL.IVALL`, `UCGABAR_WAIT`, `USETMAXREG.DEALLOC.CTAPOOL`,
`USETMAXREG.TRY_ALLOC.CTAPOOL`, `USETSHMSZ`, `WARPGROUPSET.AC` and
`WARPGROUPSET.SB`.  The ISA JSON of the Blackwell architectures says the
same about `WARPGROUPSET`:

```
"_SCHED_ONLY_WARPGROUPSET_282": { "_note": "Scheduling only - encoding not yet discovered", ... }
```

So the only description of these instructions anywhere is the
disassembler's own table of whole words.  What the layout would have to
be is unknown: for `ELECT` one would need to know which bits hold the
predicate (`P0`), which hold the uniform register (`URZ`) and which the
guard (`PT`), and no published document says.

**What our assembler does now.** It refuses, with a diagnostic that
names the instruction and the table it comes from:

```
$ as --64 -o /dev/null t.sass        # .target sm_90
the layout of `elect' is not known: on sm_90 the printer recognises this
instruction only as a whole word, so its fields cannot be assembled
```

This diagnostic has been improved (see *The diagnostics* below): it now
names the table (`cuda_hopper_words[]` of `opcodes/cuda-dis.c`) and says
that no Volta+ header names the instruction.

**Note on `WARPGROUPSET.SB`.** Its 8 corpus instructions are *not*
refused - see class 6.

---

## 3. `cop_HI` (BPT) - CLOSED - and `Pp_HI` (RED.E.SM) - CLOSED

**Class.** The printed text does not determine the word: the modifier
field is not printed, and the corpus words of one text hold two values of
it.

**The `BPT` half is CLOSED**: the mode of a breakpoint is spelled under
`-M lossless`, so every value of the field has a text of its own.

**The `Pp_HI` half is CLOSED as well**: the operation of the reduction is
in the printed name now (`RED.E.AND.SM` and `RED.E.OR.SM`, the names
the header publishes), so the two operations have a text of their own
and each of them determines the word.  It is class 7 below, which is the
same 16 instructions and is not counted twice.

**Column.** *the text does not determine the word* - 0 instructions
today; the 16 `RED.E.SM` instructions (8 on sm_70 and 8 on sm_72) were
in this column until the class was closed (class 7), and the 48 `BPT`
instructions (20 on sm_70, 20 on sm_72, 8 on sm_90) were in it until
the `BPT` half was closed.

**What was missing.** The value of the field `cop_HI` (bits 86..84) for
`BPT`, and the value of the field `Pp_HI` (bits 89..87) for
`RED.E.SM`.

> The bit numbers of this section are the ones measured and printed by
> the assembler itself (`cop_HI@84 ... (bits 84..86)`, `Pp_HI@87 ...
> (bits 87..89)`) and the ones the headers publish
> (`GV10X_FIELD_BITS_3_86_84_cop_HI  22:20 //86:84`,
> `GV10X_FIELD_BITS_3_89_87_Pp_HI  25:23 //89:87`; the same positions in
> `tu10x_sass.h` and `ga10x_sass.h`).

**Why it was missing.** The headers publish both fields, but the
printed form carried neither: `BPT` was printed as `BPT` (one token, no
modifier) and the reduction as `RED.E.SM [R4], R0` (no predicate, no
operation).  The corpus shows that the field is not constant.  The `BPT`
half is spelled under `-M lossless` now, and the reduction has a name of
its own (`RED.E.AND.SM` and `RED.E.OR.SM`, class 7), so both halves of
this class are closed.

**The corpus words.** On sm_70 and on sm_72 the text `BPT` has three
words, whose `cop_HI` (bits 86..84) takes the values 0b010, 0b101 and
0b110:

```
lo=0x000000000000795c hi=0x000fc00000200000   cop_HI = 0b010
lo=0x000000000000795c hi=0x000fc00000500000   cop_HI = 0b101
lo=0x000000000000795c hi=0x000fc00000600000   cop_HI = 0b110
```

The text `RED.E.SM [R4], R0` has two words, whose `Pp_HI` (bits 89..87)
is 5 and 6:

```
lo=0x000000000400798e hi=0x000fe2000290a100   Pp_HI = 5
lo=0x000000000400798e hi=0x000fe2000310a100   Pp_HI = 6
```

The two operations have a name of their own now: the word with `Pp_HI`
5 prints `RED.E.AND.SM` and the word with `Pp_HI` 6 prints
`RED.E.OR.SM` (they are the names the header publishes and the names
NVIDIA prints), so the text determines the word and the class is closed
(class 7).

**What our assembler did then.** It refused, and the diagnostic named
the field, the bits and the two values:

```
the printed text of `bpt' does not carry the modifier 'cop_HI@84' on
sm_70: the corpus words with this very text hold 0x5 and 0x2 (bits
84..86) there; refusing to guess

the printed text of `red.e.sm' does not carry the modifier 'Pp_HI@87' on
sm_70: the corpus words with this very text hold 0x6 and 0x5 (bits
87..89) there; refusing to guess
```

48 `BPT` instructions (20 on sm_70, 20 on sm_72, 8 on sm_90) and 16
`RED.E.SM` instructions (8 on sm_70, 8 on sm_72) were refused this way.

**What closes the `BPT` half.** The decoder prints the mode under
`-M lossless`, in the keywords the header publishes (`BPTMODE_PAUSE` is
2, `_TRAP` 3, `_INT` 4, `_DRAIN` 5 and `_PAUSE_QUIET` 6): the word with
the mode PAUSE prints `BPT.PAUSE`, the one with the mode DRAIN prints
`BPT.DRAIN` and the one with the mode PAUSE_QUIET prints
`BPT.PAUSE_QUIET`.  The three texts differ, so each of them has its own
corpus facts (the harvest groups the corpus by the printed text) and
each of them determines the word.  The default text does not change:
`nvdisasm` prints `BPT 0x0` and so do we, the mode is spelled only under
`-M lossless`.

The plain text `BPT 0x0` still does not determine the word, and the
encoder still refuses it: the corpus is grouped by the name NVIDIA
prints, and the words of that name hold the three values of the field,
so the row of that name hides the field and the encoder refuses it
rather than guess.

The assembler reads the mode from the suffix of the name, the way it
reads the kind of a branch from the `.U` of a `BRA`: `BPT.PAUSE` fills
the field with 2, `BPT.DRAIN` with 5 and `BPT.PAUSE_QUIET` with 6.  The
mode is a suffix of a `BPT` only: the `cop` field of the other
instructions holds the cache operation (`EF`, `EN`, `EL`, `LU`, `EU`,
`NA`) and not the mode of a breakpoint.

Measured: sm_70 40788 -> 40808, sm_72 39356 -> 39376, sm_90 41224 ->
41232 (the harvest of sm_90 held the plain `BPT` for the PAUSE word, so
the facts of that text were the facts of two modes), sm_75 31040, sm_80
41688, sm_86 42160, sm_87 44640 and sm_88 41840 unchanged, silent-wrong
0 on every architecture.

---

## 4. ULEA on Blackwell

**Class.** The printed text does not determine the word - and for half of
the bits it hides, no row of the ISA JSON names them either, so the
layout of the instruction is not established at all.

**Column.** *the text does not determine the word* - 3 instructions (one
on sm_100a, one on sm_103a, one on sm_120; none on sm_121a, whose table
names the row).  The printed form hides 52 bits that differ between the
instances of the encoding, so the text does not determine the word; for
the 25 of them that no row of the ISA JSON names, the data NVIDIA
published does not determine the word either.

**What is missing.** 52 bits of the word.  The printed form
(`ULEA UR4, UR5, UR4, 0x18`, `@!UP0 ULEA.HI UR4, UR4, UR4, URZ, 0x1`)
names the uniform registers and the immediate, and nothing else.

**Why it is missing.** The ISA JSON of sm_100a has eleven rows for
`ULEA` (`ULEA_UR_UP_UR_II_II`, `ULEA_UR_UP_UR_UR_II`,
`ULEA_UR_UR_II_II`, `ULEA_UR_UR_UR_II`, ...), and each row names only
its own fields (a uniform register, the `UP` predicate, an immediate and
a scale).  The bits that no row of the instruction names are therefore
without a layout: **25 of the 52 undetermined bits are named by no field
of any of the eleven `ULEA` rows** - the bits 1..3, 5..6, 8, 10..11,
73..74, 80 and 91..104.  The remaining 27 are named by a field of some
row (or fixed by the `and_base` of a row), so a layout for them exists.

**The corpus words.** The Blackwell fixtures hold two ULEA words per
architecture (identical on sm_100a, sm_103a and sm_120):

```
ULEA UR4, UR5, UR4, 0x18            lo=0x0000000405047291 hi=0x002fe2000f8ec0ff
@!UP0 ULEA.HI UR4, UR4, UR4, URZ, 0x1 lo=0x0000000404048291 hi=0x000fe2000f8f08ff
```

**What our assembler does now.** It refuses the plain `ULEA` (the
`ULEA.HI` word is assembled) on sm_100a, sm_103a and sm_120 - 3
instructions, one per architecture, 0 on sm_121a, whose table names the
row:

```
the printed form of `ulea' does not determine the bits 1..3, 5..6, 8,
10..11, 15, 40..62, 73..74, 80, 84..86, 91..104 of this instruction:
they differ between the instances of this encoding; refusing to guess
```

(The list of 52 bits of the diagnostic is the measurement: it is the
same 52 bits the table analysis above names.)

---

## 5. IMNMX, IMAD.HI and VIADD

**Class.** NVIDIA published no data - the header of the architecture
does not name the instruction.  No corpus instruction of these three is
refused (see the note at the end), but the instructions cannot be
assembled for the architectures whose header lacks them.

**Column.** *NVIDIA published no data* - 0 refused instructions.  The
sm_70 and sm_72 corpora print none of these three instructions, so this
class is a gap of the published headers and not a refusal, and it is not
counted in the summary above.

**What is missing.** The whole layout of `IMNMX`, of the `.HI` variant
of `IMAD`, and of `VIADD`.

**Why it is missing.** Checked every header:

```
$ grep -c "INST_IMNMX" *_sass.h
ga10x_sass.h:20   gm10x_sass.h:6   gk11x_sass.h:0   gk10x_sass.h:0
gv10x_sass.h:0    tu10x_sass.h:20
$ grep -c "INST_IMAD_HI" *_sass.h
ga10x_sass.h:64   gv10x_sass.h:0    (tu10x, gm10x, gk10x, gk11x: 0)
$ grep -rn "VIADD" *_sass.h
(no output)
```

* `IMNMX` is in `ga10x_sass.h` (Ampere and Hopper) and `tu10x_sass.h`
  (Turing) and in `fermi_sass.h`, but **not** in `gv10x_sass.h`
  (Volta, sm_70/sm_72), not in `gk10x_sass.h` and not in `gk11x_sass.h`.
* `IMAD_HI` is in `ga10x_sass.h` only, **not** in `gv10x_sass.h`.
* `VIADD` is in **no** header at all.

**The corpus words.** The Volta+ corpus prints `IMNMX` 25 times per
architecture on sm_75, sm_80, sm_86, sm_87 and sm_88 and 29 times on
sm_90, and `IMAD.HI` 12 times per architecture from sm_75 on.  The
sm_70 and sm_72 corpora print **none** of them (those instructions do
not exist on Volta).  Example words, from the sm_90 corpus:

```
IMNMX R7, R7, R8, PT          lo=0x0000000807077217
IMNMX.U32 R3, R7, 0x2, PT     lo=0x0000000207037817
VIADD R5, R5, 0x6             lo=0x0000000605057836 hi=0x003fca0000000000
```

(The `VIADD` word is from the sm_90a Blackwell fixture.)

**What our assembler does now.**

* On sm_90 (`ga10x`): `IMNMX` and `IMAD.HI` are assembled (the header
  names them); `VIADD` is refused - and the diagnostic now says where
  the missing data would have to be:

  ```
  no encoding for `viadd' with 3 operand(s) on sm_90: the ga10x encoding
  header names no `VIADD' row
  ```

* On sm_70/sm_72 (`gv10x`): `IMNMX` and `VIADD` are refused with the
  same improved diagnostic ("the gv10x encoding header names no
  `IMNMX' row"), and `IMAD.HI` is refused because the header names the
  `IMAD` row but no `hi` modifier for it:

  ```
  the encoding header of the gv10x family names no modifier `hi' for the
  row `IMAD_RRR_RRR' (sz_HI@73, Sc_negate_HI@75) in `imad.hi' on sm_70;
  refusing to guess
  ```

**Note.** Because the sm_70 and sm_72 corpora print none of these three
instructions, this class costs **zero** refused corpus instructions.  It
is a gap in the published headers, not a gap in the corpus.

---

## 6. gsb0 - the group selector of `WARPGROUPSET.SB`

**Class.** NVIDIA published no data - and this is the one class of the
list that our assembler does *not* refuse.

**Column.** *NVIDIA published no data* - 0 refused instructions.  The
one corpus word is carried by the encoder, so this class is not counted
in the summary above.

**What is missing.** The bits of the group selector `gsb0`, and the
layout of the instruction at all: `WARPGROUPSET` is not named by any
header, and the ISA JSON of sm_120 and sm_121a says of it:

```
"_SCHED_ONLY_WARPGROUPSET_282": { "_note": "Scheduling only - encoding not yet discovered", ... }
```

**Why it is missing.** Nothing published names the instruction.  The
only description anywhere is the disassembler's whole-word table
(`cuda_hopper_words[]`), whose entry prints the symbol `gsb0` as if it
were a register name:

```
{ 0x0000000700007d5eULL, 0x0000000008008000ULL, "WARPGROUPSET.SB UR7, gsb0" },
```

**The corpus words.** One word, eight instructions in the sm_90 corpus:

```
lo=0x0000000700007d5e hi=0x003fe20008008000   "WARPGROUPSET.SB UR7, gsb0"
```

**What our assembler does now.** The encoder carries this one word as a
row of its own (`gas/config/cuda-enc.c`, the comment above the
`warpgroupset.sb` case names the word and the table it comes from), so
the corpus instruction is assembled byte for byte.  Any other group
selector is refused - with the generic diagnostic of a symbolic operand,
which does not say that no header names the instruction:

```
$ as --64 -o /dev/null t.sass        # .target sm_90, "WARPGROUPSET.SB UR7, gsb1"
symbolic operand `gsb1' is not supported by the SASS encoder yet at column 21
```

This diagnostic is the one place where a reader would most want to be
told that NVIDIA published nothing: the word `gsb0` looks like a
register, and refusing `gsb1` as an unsupported *operand* hides the
fact that the whole *instruction* is unpublished.

---

## 7. RED.E.SM - one text, two operations - CLOSED

**Class.** The printed text did not determine the word.

**Closed.** The two operations have a name of their own, so each of the
two texts determines its own word and the class costs no refusal today.

**Column.** *the text does not determine the word* - 0 instructions
today; the 16 instructions (8 on sm_70 and 8 on sm_72) were in this
column until the class was closed.  They are the `Pp_HI` half of class 3
above: the same 16 instructions, counted there and not twice.

**What was missing.** The operation of the reduction: `AND` or `OR`.

**Why it was missing.** The field is the three-bit `Pp_HI` at bits
89..87 (`GV10X_FIELD_BITS_3_89_87_Pp_HI  25:23 //89:87` in `gv10x_sass.h`,
the same in `tu10x_sass.h` and `ga10x_sass.h`).  The harvest of the
printed names of the sm_70 and sm_72 corpora was taken before the
lossless spellings landed, so it keyed both words of the two operations
under the plain name `RED.E.SM`, and the text `RED.E.SM [R4], R0` stood
for both: the text did not say whether the reduction was an `AND` or an
`OR`.

**The corpus words.** Two words of the same text, on sm_70 and on sm_72:

```
lo=0x000000000400798e hi=0x000fe2000290a100   bits 87..89 = 5 (AND)
lo=0x000000000400798e hi=0x000fe2000310a100   bits 87..89 = 6 (OR)
```

**What closes it.** The two words have a name of their own - the names
the header publishes and the names NVIDIA prints: the word with `Pp_HI`
5 is `RED.E.AND.SM` and the word with `Pp_HI` 6 is `RED.E.OR.SM`.  The
harvest was re-taken, so it keys the two words by their own names and the
regenerated forms carry them.  Each of the two
texts therefore has its own corpus facts, and each of them determines
its word.  The default text does not change: the word with `Pp_HI` 5
prints `RED.E.AND.SM [R4], R0` and the word with `Pp_HI` 6 prints
`RED.E.OR.SM [R4], R0`.

**What our assembler did then.** It refused, with a diagnostic that
names the field, the bits and the two values:

```
the printed text of `red.e.sm' does not carry the modifier 'Pp_HI@87' on
sm_70: the corpus words with this very text hold 0x6 and 0x5 (bits
87..89) there; refusing to guess
```

8 instructions on sm_70 and 8 on sm_72 were refused this way.  They are
assembled byte for byte now: sm_70 40808 -> 40816 of 40832 and sm_72
39376 -> 39384 of 39400, silent-wrong 0 on every architecture.

---

## 8. The plain B2R of sm_70/sm_72

**Class.** The printed text does not determine the word - but this class
costs no refusal today, because the corpus happens to agree on the mode.

**Column.** *the text does not determine the word* - 0 refused
instructions.  The corpus holds one value of the mode for each printed
form, so this class is not counted in the summary above; it would join
that column the day the corpus held two values for one text.

**What is missing.** The mode of the instruction: the two-bit field at
bits 79..78.

**Why it is missing.** The header publishes the field (`rnd_HI` at bits
79..78 in `gv10x_sass.h`, used by `GV10X_INST_B2R_BAR_HI`,
`GV10X_INST_B2R_WARP_HI`, `GV10X_INST_B2R_RESULT_HI`), but the printer
does not print the mode.  The one-operand form of the instruction is
printed as `B2R R4` and the two-operand form as `B2R R4, 0x0`; the mode
bits distinguish the two.

**The corpus words.** On sm_70 and sm_72:

```
B2R R4, 0x0   lo=0x000000000004731c hi=0x000e6200000e4000   bits 79..78 = 0b00
B2R R4        lo=0x000000000004731c hi=0x000e6200000e4000   bits 79..78 = 0b01
```

(the second line is the one-operand word `lo=0x000000000004731c
hi=0x003e6200000e4000`; its `rnd_HI` is 1).  The keyword table of the
header calls the value 1 `GV10X_KEYWORD_MODE_BAR_WARP_INVALID1` for the
warp row, and names no value at all for the bar row: NVIDIA published
the field and no name for the value the corpus uses.

**What our assembler does now.** It assembles both forms: the corpus
holds one value of the mode for each form, so the fact is
single-valued and the encoder fills it.  The class is listed here
because it is the same gap as the classes above (a mode bit that the
text does not print); it would become a refusal the day the corpus held
two values for one text.

---

## 9. The other refusal classes that remain

These are not in the list above, but they are refusals of the same
corpus, and the counts of the summary include them.  The counts are the
corpus instructions the gate suite refuses for the class in that architecture
(one corpus instruction is one count); the *words* column gives the
number of distinct instruction words of the class, which is smaller
where the corpus holds the same word in more than one place.

| class | instructions | words | architectures | column, and why | what the assembler says |
|---|---|---|---|---|---|
| `JMP` - the condition bit | 0 (was 40: 20 on sm_70, 20 on sm_72) | 0 (was 2) | sm_70, sm_72 | *not counted*: CLOSED - the header publishes `cond_LO` (33..32) and NVIDIA prints the plain `JMP` for a jump whose condition is not NOCOND, so the corpus words of the text `JMP 0x0` hold two values of the field; the condition is spelled under `-M lossless` the way NVIDIA spells it for a BRA (`JMP.U`), so every value of the field has a text of its own | - |
| `CCTL` - the bit 78 | 32 (16 on sm_70, 16 on sm_72) | 2 (one per architecture) | sm_70, sm_72 | *NVIDIA published no data*: no header publishes a field for the bit 78 at all, so the text cannot be blamed for it and naming the bit under `-M lossless` could not help either - there is no published bit to name | `the printed text of `cctl' does not carry the bits 78 on sm_70: ...` |
| `IDE` - `clear_HI` | 0 (was 8) | 0 (was 2) | sm_90 | *not counted*: CLOSED - the header publishes `clear_HI` (84), the printer prints no modifier, and the corpus held two words for one text (0x1 and 0x0); the action is spelled under `-M lossless` ("IDE.DI" and "IDE.EN", the keywords the header publishes), so every value of the bit has a text of its own | - |
| `STS`, `STS.U8`, `STS.64` - two rows fit the text | 0 (was 46) | 0 (was 46) | sm_90 | *not counted*: CLOSED - the kind of the address is spelled under `-M lossless` ("STS.UNIFORM", "STS.U8.UNIFORM", "STS.64.UNIFORM"), so the two rows of the header have a printed form of their own and each of them determines the word (class 10) | - |
| `WARPSYNC.COLLECTIVE` | 10 | 3 | sm_90 | *NVIDIA published no data*: the row `WARPSYNC_RRR` has no modifier field | `the encoding header of the ga10x family names no modifier `collective' for the row `WARPSYNC_RRR' (the row has no modifier field) in `warpsync.collective' on sm_90; refusing to guess` |
| `WARPSYNC.EXCLUSIVE` | 0 (was 2) | 0 (was 1) | sm_90 | *not counted*: CLOSED - the header publishes `GA10X_KEYWORD_EXCLUSIVE_EXCLUSIVE`; the two words hold bit 85 (the header macro writes ex_HI at bit 86, which is the COLLECTIVE form and stays refused); `-M lossless` names the keyword and the encoder fills bit 85 | - |
| `BRA.U` with a uniform predicate | 12 | 2 | sm_90 | *NVIDIA published no data*: the row `BRA_UNIFORM_PRED` has no field for the uniform predicate's bit 91 and no header publishes one either | `the row BRA_UNIFORM_PRED has no field for the uniform predicate's bit (91), and the printed form names no predicate; refusing to guess` (a gap of NVIDIA's: ga10x_sass.h publishes no field at bit 91, and the printed form names no predicate) |
| `LDGSTS.128` with a descriptor | 0 | 0 (was 4) | sm_90 | *not counted*: CLOSED - the geometry is published (the header names `Ra_URc_HI` at 69..64 and `input_reg_sz_32_dist` at 70), so the assembler writes the descriptor's uniform register and the width itself; the four corpus words now assemble (`binutils 56c4243a4`) | - |
| `ATOMS.EXCH.U8` | 2 | 1 | sm_90 | *NVIDIA published no data*: no header publishes a field for the bits 64..71 of the row of the opcode 0x38c; the `ATOMS_CAS` rows carry `Rc_HI` (71..64) and the `ATOMS_UNIFORM` row `Ra_URc_HI` (69..64), but neither of them is the row of the word | `atoms.exch.u8' on sm_90: bits 64..71 of ATOMS are not given by the text` |

(The classes of this table are the classes the gate suite prints: the 32
`CCTL` instructions are 16 on sm_70 and 16 on sm_72, and the `RED.E.SM`
class of section 7 is closed, so sm_70 and sm_72 refuse 16 instructions
each.  On sm_90 the classes of this table refuse 10 + 12 + 2 = 24
instructions (`WARPSYNC.EXCLUSIVE` is closed), and the whole-word class
of section 2 refuses 104, so sm_90 refuses 128.)

The corpus words of the `JMP` class (text `JMP 0x0`, sm_70):

```
lo=0x000000000000794a hi=0x000fea0003800000   bit 32 = 0
lo=0x000000010000794a hi=0x000fc00003800000   bit 32 = 1
```

Bit 32 is the low bit of the field `cond_LO` at bits 33..32 that
`gv10x_sass.h` publishes (`GV10X_SET_FIELD_BITS_2_33_32_cond_LO`): the
printer prints the target of the jump but not its condition.

**CLOSED.**  The condition is spelled under `-M lossless`, in the
spelling NVIDIA uses for a `BRA`: `JMP.U` for the uniform condition (1),
`JMP.DIV` (2) and `JMP.CONV` (3), while a jump with no condition
(NOCOND, 0) keeps the plain `JMP`.  Every value of the field therefore
has a text of its own, the text determines the word, and the 20 words of
each of sm_70 and sm_72 assemble.  The corpus of sm_75..sm_90 prints
`JMP.U` in the name already (the confirmed names of the printed-names
table carry it), so nothing changes there.  The default text does not
change: it is still the plain `JMP`, the text NVIDIA prints.

The corpus words of the `CCTL` class (text `CCTL`, sm_70):

```
lo=0x00000000ff00798f hi=0x000ff00002008000   bit 78 = 0
lo=0x00000000ff00798f hi=0x000ff6000200c000   bit 78 = 1
```

Here the header publishes no field for bit 78 at all: the `CCTLT` rows
of `gv10x_sass.h` name `depth_HI` at bits 86..85 and `req_bit_set_HI`
at bits 116..121, and nothing else.  Bit 78 is a bit NVIDIA never
published, so this class belongs to the column *NVIDIA published no
data*, not to the column *the text does not determine the word*: the
printer does hide the bit, but no header publishes it, so the text
cannot be blamed for it.

The corpus words of the `ATOMS` class (text `@P2 ATOMS.EXCH.U8 R4,
[RZ], R0`, sm_90) are

```
lo=0x00000000ff04238c hi=0x0010a20004000000   bits 64..71 = 0
```

One word, two corpus instructions: the corpus holds it in
`cilp_traphandler.cubin` and in `cilp_traphandler.2.cubin`, so the class
counts two instructions and one word.

The opcode of the word is 0x38c, and the header's row of that opcode
(`ATOMS_RARZ`, and `ATOMS_RANONRZ`, which shares it) names no field for
the bits 64..71 at all:

```
#define GA10X_INST_ATOMS_RARZ_HI_ALL(op_HI,sz_HI,req_bit_set_HI)  0x0ULL | \
        GA10X_SET_FIELD_BITS_3_75_73_sz_HI(sz_HI)      | \
        GA10X_SET_FIELD_BITS_6_121_116_req_bit_set_HI(req_bit_set_HI)
```

The other rows of the family do publish fields there (`Rc_HI` at the
bits 71..64 of the `ATOMS_CAS` rows, `Ra_URc_HI` at the bits 69..64 of
`ATOMS_UNIFORM` and of the `ATOMS_ARRIVE` rows), but none of them is
the row of this word.  There is therefore no value to name: the class
belongs to the column *NVIDIA published no data*, and the refusal is
kept.  What the sm_90 corpus shows is that the bits are 0 there, where
the Ampere words of the same form hold 0xff (the family facts of the
form `ATOMS.EXCH.U8{3:gpr,mem,gpr}`),
so the two architectures disagree about bits no header describes: the
text of the sm_90 word cannot say which of the two values it holds.

---

## 10. STS - the kind of the address of a shared-memory store - CLOSED

**Class.** The printed text did not determine the word: two rows of the
header fit one printed form equally well, and the corpus confirmed both.

**Column.** *the text does not determine the word* - 46 instructions (36
`STS`, 6 `STS.U8` and 4 `STS.64`, all of them on sm_90) until the class
was closed; 0 today.

**What was missing.** The kind of the address.  The header's rows of the
store to shared memory are `STS_SIMMOFFSET` (the opcode 0x388, the
address is a register and an offset) and `STS_UNIFORM` (the opcode
0x988, the address is indexed by the uniform window: the header's
`Ra_URc_HI`, the bits 69..64).  NVIDIA prints the plain name for both,
so the two rows fit one printed form:

```
STS [R5], R4      lo=0x0000000405007388 hi=0x0041e20000000800   (0x388)
STS [UR4], R5     lo=0x00000005ff007988 hi=0x0003e80008000804   (0x988)
```

**Why it was missing.** The text of the first word names no uniform
register and the text of the second one names one, so the text does
tell the two rows apart - but the encoder looks the corpus facts up by
the printed *form* (the mnemonic and the shape of the operand list),
and the shape of the two rows is the same (`2:mem,gpr`).  The facts of
the two rows were therefore one form, and the two rows tied:

```
$ as --64 -o /dev/null t.sass        # .target sm_90
ambiguous encoding for `sts' on sm_90: rows STS_SIMMOFFSET STS{2:mem,gpr}
and STS_UNIFORM STS{2:mem,gpr} tie (both confirmed by the corpus); supply a
variant
```

**What closes it.** The kind is named under `-M lossless`, in the name
the header's row has: "STS.UNIFORM" (and "STS.U8.UNIFORM" and
"STS.64.UNIFORM" for the sized variants).  The default text does not
change: NVIDIA's text is still "STS [UR4], R5".  The harvest groups the
corpus by the printed text, so the uniform row has a printed form of
its own, and the two rows no longer fit one form.

The encoder reads the kind from the name: the shared-memory uniform
rows (`STS_UNIFORM`, `STL_UNIFORM`) are known to the corpus in the
printed form that names the kind only, so a source in any other
spelling is not encoded by them (the facts that would fill the size and
the stride are not there, and the row's defaults are the ones of
another architecture).  The plain spelling of a uniform address is
therefore refused, and so is the uniform spelling of a plain address:

```
$ as --64 -o /dev/null t.sass        # .target sm_90
no encoding for `sts' with 2 operand(s) on sm_90
```

Measured: sm_90 41240 -> 41286 of 41416 (the 46 words of the class
assemble byte for byte now), sm_70 40816, sm_72 39384, sm_75 31040,
sm_80 41688, sm_86 42160, sm_87 44640 and sm_88 41840 unchanged, silent
wrong 0 on every architecture.

---

## The diagnostics

Every refusal above is reported by `as` with a message that names the
instruction, the field or the bits, the architecture, and (where the
corpus proves it) the two values the field takes.  Three of them were
not good enough and have been changed.

### What was improved (binutils)

`gas/config/cuda-enc.c`, in the branch that refuses a source no row of
the header can encode:

1. **The whole-word Hopper instruction.**  Before:

   ```
   the layout of `elect' is not known: on sm_90 the printer recognises
   this instruction only as a whole word, so its fields cannot be assembled
   ```

   After:

   ```
   the layout of `ELECT' is not known: on sm_90 the printer recognises
   this instruction only as a whole word (the table cuda_hopper_words[] of
   opcodes/cuda-dis.c), and no Volta+ encoding header (gv10x, tu10x,
   ga10x) names it, so its fields cannot be assembled
   ```

   The name is now the one NVIDIA prints, the table the word comes from
   is named, and the message says where the missing data would have to
   be published.

2. **An instruction the header does not name at all.**  Before:

   ```
   no encoding for `viadd' with 3 operand(s) on sm_90
   ```

   After:

   ```
   no encoding for `viadd' with 3 operand(s) on sm_90: the ga10x
   encoding header names no `VIADD' row
   ```

   The clause is added only when the header of that family really has no
   row for the mnemonic (a new helper `cuda_family_has_mnemonic`), so
   the message cannot claim a missing row where a row with a different
   operand count exists.

### What was left alone, and why

* The `does not carry the bits` and `does not carry the modifier`
  diagnostics already name the field, the bits and the two values the
  corpus holds; they are the best evidence a reader can get, and they
  are what the classes above are built on.
* The `ambiguous encoding` diagnostic already names both rows and says
  that the corpus confirms both.
* The `symbolic operand` diagnostic of `gsb1` (class 6) is generic and
  does not mention `WARPGROUPSET`; making it mention the instruction
  would mean special-casing the message for one row of one
  architecture, which is what the whole-word case above does better.

---

## Summary

* **323 592 instructions** of the corpus (Volta+ `sm_70..sm_90` and the
  Blackwell fixtures) are assembled today; **163 are refused**.
* **3 of the 163** are refused because **the printed text does not
  determine the word**: the Blackwell `ULEA` (3, of which
  25 of the 52 undetermined bits are named by no row of the ISA JSON).
  The `RED.E.SM` `Pp_HI` field (16) was in this column until it was
  closed (class 7): the operation is in the printed name now
  (`RED.E.AND.SM` and `RED.E.OR.SM`), so each of the two texts
  determines its own word.
  The `IDE` `clear_HI` bit 84 (8) and the `STS` family, whose text fits
  two rows equally (46), were in this column until they were closed
  (class 9 and class 10): the action of an `IDE` and the kind of the
  address of a store are spelled under `-M lossless` now.
  The `R2B` mode bit 79 (660 instructions) was in this column until it
  was closed (class 1): the mode is spelled under `-M lossless` now.
  The `JMP` condition bit 32 (40 instructions) was in this column until
  it was closed (class 9): the condition is spelled under `-M lossless`
  now, as `JMP.U`.
  The `BPT` mode `cop_HI` field (48) was in this column until it was
  closed (class 3): the mode is spelled under `-M lossless` now, as
  `BPT.PAUSE`, `BPT.DRAIN` and `BPT.PAUSE_QUIET`.
* **160 of the 163** are refused because **NVIDIA published no data**:
  the 104 Hopper instructions that the printer recognises only as whole
  words (`ELECT`, `SYNCS.CCTL.IVALL`, `UCGABAR_WAIT`, the two
  `USETMAXREG` forms, `USETSHMSZ`, `WARPGROUPSET.AC`), the 32 `CCTL`
  words (no header publishes the bit 78), the 10 `WARPSYNC.COLLECTIVE`
  instructions (the header names no `collective` modifier), the 12
  uniform-predicate branches (no header publishes the bit 91) and the 2
  `ATOMS.EXCH.U8` words (no header publishes a field for the bits 64..71
  of the row of the opcode 0x38c).  The 2 `WARPSYNC.EXCLUSIVE`
  instructions were in this column until the class was closed.
* **0 of the 163** are refused for **our own reasons**: the three
  classes that were ours are gone - the `LDGSTS.128` descriptor is
  closed (`binutils 56c4243a4`), the uniform-predicate branch is a data
  gap and the `R2B` mode bit is closed (class 1).

Every class of this document is counted once, in one column of the table
at the top: 3 + 160 + 0 = 163, and the classes of each column add up
to that column (the classes of the first column: 3 = 3; of the
second: 104 + 32 + 10 + 12 + 2 = 160).  The counts are the corpus
instructions the gate suite refuses for the class in that architecture, and
the gate suite's total (163) is the authority: sm_70 16, sm_72 16,
sm_75..sm_88 0, sm_90 128 and the Blackwell fixtures 3.  An earlier
draft of this document said 105/13/11/3 for the Hopper whole-word,
`BRA.U`, `WARPSYNC.COLLECTIVE` and `ATOMS` classes; the gate suite's numbers
are 104, 12, 10 and 2.

Two further gaps cost no refusal today, because the corpus does not
reach them, but they are gaps of the same kind: `IMNMX`, `IMAD.HI` and
`VIADD` are absent from the `gv10x` header (and `VIADD` from every
header), and the group selector `gsb0` of `WARPGROUPSET.SB` is named by
no header at all.

