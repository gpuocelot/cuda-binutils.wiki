# The encoder's recipe: matching a printed form to an encoding row

The assembler does not look an instruction up by its name: it looks it up by
the *row* of the encoding table that fixes the most bits.  This is the recipe
the encoder lanes used to make that choice evidence rather than a guess, and
it is written down because every remaining refusal of the gate suite is one
of the two cases below.

The corpus is the set of GPU images collected for measurement; the gate suite is the set of checks that measure the fork against NVIDIA's own tools
— here the Blackwell round-trip check, which reassembles every instruction
of the corpus and compares the bytes it produced with the bytes it came
from.

## The problem

The decoder picks a row by "the row that fixes the most bits".  The NAME of
an instruction is a property of the word, not of the row the decoder picked:
the corpus's `ISETP.NE.AND` decodes through the generic `ISETP.LT.AND` row.
The encoder looked its rows up BY NAME and therefore often landed on a row
that carries a different set of fields than the printed form does.  The
symptom is a refusal like

    the printed form of `ldcu.64' names 3 operand(s) but this encoding has 2

## The rule that works

The harvest of the encoder table credits a corpus word to every row of the
NAME it is printed under whose fixed bits hold in it, and the unnamed bits
are the ones the corpus observed for that name.  Three structural rules keep
the choice evidence, not a guess:

1. a field sharing the token of the GUARD is a field the encoder would drop
   silently -> the row is not usable;
2. the width of a constant bank's offset comes from the field of the ROW,
   not from the mnemonic (two encodings of one mnemonic have fields of
   different widths);
3. a field of an address the constant bank does not fill is a field the
   encoder does not fill -> the row is not usable.

When a name's row still does not carry the printed form's fields, the
generator SYNTHESISES a row of its own for that name: the fields of the row
the decoder actually selects, in printed order, with the fields the printed
form does not name taking their harvested constant value, plus that row's
MATCH/VALUE and the corpus harvest.  This is what the LDCU row of its own
(`binutils/gas/config/cuda-enc-blackwell-tab.c`, "the encoder table gives a
sized LDCU a row of its own"), the branch displacement rows and the IADD3
rows do.

A word is evidence for the rows of its NAME and for nothing else.  The row
the decoder selects is evidence for a word only when no row of the name of
the word holds it: that row is then the only description of the word there
is.  Two words of one encoding (the IMAD and the IMAD.SHL.U32 of the corpus)
decode through the SAME row, and the bits that row does not name are the
bits of the NAME, so the evidence of one name must not be read as the
evidence of another one.  A name no row of the tables carries (the
IMAD.SHL.U32 of the sm_120 corpus) gets a row of its own, like the sized
LDCU does.

The value of every field comes from the PRINTED OPERAND or from the fixed
bits OF THAT ROW.  A same-named field in a neighbouring row is a hint, not
proof.

## What the printer may and may not do

* The DEFAULT text must equal NVIDIA's text on the instructions both
  print.  The decode checks and the corpus check of the gate suite compare
  against nvdisasm and must not move.  That agreement is the
  intersection, not the same set of instructions (below).
* A field that NVIDIA hides but the row names is printed ONLY under
  `objdump -M lossless`.  The round-trip gates disassemble with `-M lossless`,
  so the extra spelling is what the assembler is asked to accept.

## What a refusal means

A refusal is not a bug: it says the printed text does not determine the
bits.  The diagnostic must name the bits that are undetermined, or the field
that is not named at all.  A refusal is right when

* the bits differ between the instances of the encoding (the corpus shows
  two words with the same text and different bits), or
* two admissible rows fix different bits (the gate suite's per-printed-text
  check refuses those), or
* the row does not describe the operand, so no source exists (this is a data
  limit, and it is recorded rather than guessed).

## The negative test

The gate suite refuses a printed text when two admissible rows give DIFFERENT
words, even if the corpus happens to contain only one of them.  That is a
per-printed-text check, not a count.

## What the round trip does not prove

The round trip proves the encoder agrees with the decoder.  It is not an
independent check against nvdisasm.  Two slices match by construction:
bits 105..127 (the control word) are copied from the corpus word into a
`.control` directive and written back, and the bits the
printer never names are filled from the harvested `cuda_enc_form` values
of that printed form.  A wrong field position shared by the encoder and
the decoder would still round-trip.  The independent oracle is the decode
check of the gate suite.  Its 0 means the
texts agree on the instructions both print.  It does not mean the
listings contain the same instructions.  Measured with
the fork's own `objdump` (2026-11-24), only-ours / cubins the
gate does not compare: sm_70 8/6, sm_72 8/6, sm_75 270/2, sm_80 8/2,
sm_86 28/2, sm_87 8/2, sm_88 8/2, sm_90 572/2, sm_90a 0/0.  `only nv` was
0.  The extra lines are instructions nvdisasm omits (its `-hex` dump
still has the bytes).  The classes, the 24 cubins, and what would cover
them are in [the data gaps](The-data-gaps).

The figure 573/576 covers only sm_100a/103a/120/121a.  sm_90a (152
instructions) and sm_110a are outside it.  The corpus check of the gate suite reads
543 of the 592 cubins of the corpus and compares 513 of them, the 30 it
does not compare being the RDC objects; the pre-Volta architectures are
compared with an older `nvdisasm`, which is the one that still reads them.

A named field is a real encode: changing the text changes bytes (`BRA`
without `.U` flips bit 32, `@!P3` flips 12..13, `IADD3 R7` flips 16 and
18, `R5` flips 65 and 67..71, `R2B.WARP` flips 79, `STS.UNIFORM` flips
9, 11, 66 and 91).
