# NVIDIA SASS support for binutils — documentation

This wiki collects the documentation of the fork of GNU binutils that
disassembles and assembles NVIDIA's SASS machine code — the code inside
CUDA cubins and fatbins.  The fork exists so that device code can be read
and written with the same tools as the rest of a program: `objdump` should
read a cubin, `as` should take a printed instruction back to the sixteen
bytes it came from, and neither should need NVIDIA's proprietary
toolchain.

Read it in this order if the machine code is new to you:

| | |
|---|---|
| [The SASS encoding](The-SASS-encoding) | how the encoding works, and how the disassembler is built on top of it |
| [The hidden fields](The-hidden-fields) | the fields NVIDIA does not print, and how they are printed under `-M lossless` |
| [The encoder's recipe](The-encoder's-recipe) | the rules the assembler rests on, with worked examples |
| [The data gaps](The-data-gaps) | every instruction the assembler still refuses, with the header, the bits and the corpus words that show why |
| [The container formats](The-container-formats) | the cubin and fatbin containers |
| [The device-link plugin](The-device-LTO-plugin) | the CUDA plugin that `ld` loads, and its contract with the device-link helper |
| [How this fits into binutils](How-this-fits-into-binutils) | what was changed in the GNU tree, file by file |
| [Building the fork](Building-the-fork) | dependencies, configure, the two-level build, the container |

## Where the code is

The fork itself is the `binutils` repository, and it is the only part of
this work that is published.  Two of the things the numbers in these pages
were measured with are not published:

* the **corpus** — the set of GPU images collected for measurement: the
  cubins of every architecture NVIDIA has published an encoding for, plus
  the Blackwell fixtures.  The text of every instruction in it is the text
  NVIDIA's own `nvdisasm` prints.
* the **gate suite** — the set of checks that measure the fork against
  NVIDIA's own tools: a decode check that compares our disassembly with
  `nvdisasm` instruction by instruction, and a round-trip check that
  reassembles every instruction of the corpus and compares the bytes.

The table generators that build the decoder and encoder tables from the
CUDA headers are not published either.  Every number quoted in these pages
was produced by the corpus and the gate suite.

## The short version

* The disassembler prints what NVIDIA's own `nvdisasm` prints, on every
  instruction of the corpus, for every architecture — except where NVIDIA
  never published the instruction's definition, which is listed in
  [the data gaps](The-data-gaps).
* The assembler takes a printed instruction back to the sixteen bytes it
  came from, on seven of the eight Volta+ architectures for every
  instruction of the corpus, and on 99.7% for `sm_90`; it refuses rather
  than guesses, and every refusal names the header, the bits and the corpus
  words involved.
* No instruction is ever assembled to wrong bytes: the count of silently
  wrong words is zero on all nine architectures.
