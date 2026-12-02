# The hidden fields: modifier fields NVIDIA does not print

Some SASS instructions carry modifier fields — a size, a cache operation, a
barrier mode — that NVIDIA's printer never prints.  The fork prints them
under `objdump -M lossless`, because a field the printer hides is a field
the assembler cannot fill: `gas` may fill a modifier bit from a harvested
form only when every corpus word that prints the exact same text has the
same value.  This report groups the Volta+ corpus by `(architecture, encoder
row, complete objdump -M lossless text)` and compares every modifier field
inside each group.

The corpus is the set of GPU images collected for measurement: here the
cubins of every Volta+ architecture, whose instruction text is the text
NVIDIA's own `nvdisasm` prints.

The earlier estimate of 11,927 lines was too broad: it grouped by printed *mnemonic/form*, conflating fields carried by operands and signs. Exact-text grouping finds the rows below. “Words” is the sum of corpus words in ambiguous exact-text groups; “texts” is the number of distinct ambiguous texts. Evidence is stored per architecture because one table family pools several architectures (notably sm_80..sm_90).

| family | row | field (bits) | words | texts | values | architectures | NVIDIA text |
|---|---|---:|---:|---:|---|---|---|
| gv10x | SULD_D_IMM | sz_HI (74:73) | 130 | 16 | 0,2,4 | sm_70 65; sm_72 65 | different |
| ga10x | LD_SIMMOFFSET | sem_HI (80:79) | 66 | 11 | 0,1,2 | sm_90 | different |
| ga10x | SULD_D_IMM | sz_HI (74:73) | 61 | 7 | 0,2,4 | sm_90 | different |
| gv10x | SUST_D_IMM | sz_HI (74:73) | 60 | 14 | 0,2,4 | sm_70 30; sm_72 30 | different |
| ga10x | BPT_WAIT | cop_HI (86:84) | 54 | 1 | 2,4,5,6 | sm_90 | different |
| ga10x | SHF_RUIR_RIR | sz_HI (74:73) | 45 | 3 | 2,3 | sm_90 | different |
| gv10x | BPT_WAIT | cop_HI (86:84) | 44 | 2 | 2,4,5,6 | sm_70 22; sm_72 22 | different |
| ga10x | SUST_D_IMM | sz_HI (74:73) | 41 | 8 | 0,2,4 | sm_90 | different |
| tu10x | TTUOPEN | e_HI (72) | 16 | 1 | 0,1 | sm_75 | same (blank) |
| ga10x | TTUOPEN | e_HI (72) | 16 | 1 | 0,1 | sm_86 | same (blank) |
| ga10x | MEMBAR | dstfmt_HI (75:72) | 14 | 1 | 2,3 | sm_90 | different |
| ga10x | STG_MEMDESC__RA64 | sem_HI (80:79) | 8 | 1 | 0,1 | sm_90 | different |
| ga10x | LDG_MEMDESC__RA64 | sem_HI (80:79) | 8 | 1 | 0,1 | sm_90 | different |
| gv10x | SHF_RUIR_RIR | ftz_HI (80) | 4 | 2 | 0,1 | sm_70 2; sm_72 2 | different |
| gv10x | LDS_SIMMOFFSET | sz_HI (76:73) | 4 | 2 | 12,13 | sm_70 2; sm_72 2 | different |
| ga10x | ST_SIMMOFFSET | sem_HI (80:79) | 4 | 2 | 0,2 | sm_90 | different |

The SM70 oracle (the CUDA 11.7 `nvdisasm`) classifies every gv10x pair as a plain decoder bug: it prints different text.  The sm_90 pairs are plain decoder bugs: CUDA 13.5 prints different text. TTUOPEN is a lossless candidate: CUDA 13.5 prints neither word at all, so the NVIDIA texts are identical (blank).

## Example pairs

Words are written high half first. Each pair has identical `objdump -M lossless` text.

* **gv10x SULD_D_IMM sz_HI**, `SULD.STRONG.SYS R12, R12`: `000f6200001f0900b0005f000c0c7b99` (4, sm_70, `.text.memcpyA3DtoA3D+0x350`) vs `000f6200001f0100b0005f000c0c7b99` (0, sm_70, `.text.memcpyA3DtoA3D+0x550`). The oracle prints `SULD.D.BA.3D.STRONG.CTA.TRAP ...` vs `SULD.D.BA.3D.U8.STRONG.CTA.TRAP ...`.
* **ga10x LD_SIMMOFFSET sem_HI**, `LD.E R0, [R2+0x4]`: `0000e200001009000000000402007980` (0) vs `00322400001089000000000402000980` (1). NVIDIA distinguishes the latter as `@P0 LD.E.CONSTANT R0, [R2+0x4]`.
* **ga10x SULD_D_IMM sz_HI**, `SULD R9, R8`: `00016200001ea900b0008b0008097b99` (4) vs `000f6200001ea500b000900008097b99` (2). NVIDIA prints `SULD.D.BA.3D.STRONG.SM.TRAP ...` vs `SULD.D.BA.3D.U16.STRONG.SM.TRAP ...`.
* **gv10x SUST_D_IMM sz_HI**, `SUST.STRONG.SYS R4, R9`: `0201e40000110900b000600904007b9d` (4) vs `004fe20000110100b000600904007b9d` (0). The oracle prints `SUST.D.BA.3D.STRONG.CTA.TRAP ...` vs `SUST.D.BA.3D.U8.STRONG.CTA.TRAP ...`.
* **ga10x BPT_WAIT cop_HI**, `BPT`: `000fe20000400000000000000000795c` (4) vs `000fc00000500000000000000000795c` (5). NVIDIA prints `BPT.INT` vs `BPT.DRAIN`.
* **ga10x SHF_RUIR_RIR sz_HI**, `SHF R6, RZ, 0x8, R6`: `010fec000001160600000008ff067819` (3) vs `003fec000001140600000008ff067819` (2). NVIDIA prints `SHF.R.U32.HI` vs `SHF.R.S32.HI`.
* **gv10x BPT_WAIT cop_HI**, `BPT`: the same two words as above occur on sm_70/sm_72; the SM70 oracle prints `BPT.INT` vs a blank slot.
* **ga10x SUST_D_IMM sz_HI**, `SUST R16, R5`: `0201d8000010a900b0008c0510007b9d` (4) vs `000fe2000010a100b0008c0510007b9d` (0). NVIDIA prints `SUST.D.BA.3D.STRONG.SM.TRAP ...` vs `SUST.D.BA.3D.U8.STRONG.SM.TRAP ...`.
* **tu10x TTUOPEN e_HI**, `TTUOPEN`: `000fea000000010000000000000003d0` (1) vs `000fea000000000000000000000003d0` (0), at sm_75, `.text.handle_continuation+0x6e70` and `+0x6ed0`. CUDA 13.5 prints both as blank instruction slots.
* **ga10x TTUOPEN e_HI**, `TTUOPEN`: corresponding sm_86 words `000fec000000010000000000000003d0` (1) vs `000fec000000000000000000000003d0` (0); NVIDIA again prints both blank.
* **ga10x MEMBAR dstfmt_HI**, `MEMBAR`: `000fec00000030000000000000007992` (3) vs `000fcc00000020000000000000007992` (2). NVIDIA prints `MEMBAR.SC.SYS` vs `MEMBAR.SC.GPU`.
* **ga10x STG_MEMDESC__RA64 sem_HI**, `STG.E [RZ.U32+UR2+0xc], RZ`: `0033e4000810a90200000cffff000986` (1) vs `0033e4000810090200000cffff000986` (0). NVIDIA adds `.STRONG.SM` to the first.
* **ga10x LDG_MEMDESC__RA64 sem_HI**, `LDG.E R0, [RZ.U32+UR2+0xc]`: `00322400081ea90000000c02ff007981` (1) vs `00322400081e090000000c02ff007981` (0). NVIDIA adds `.STRONG.SM` to the first.
* **gv10x SHF_RUIR_RIR ftz_HI**, `SHF R4, R4, 0x2, R5`: `000fe200000102050000000204047819` (1) vs `020fe200000012050000000204047819` (0); the SM70 oracle prints `SHF.L.U64.HI` vs `SHF.R.U64`.
* **gv10x LDS_SIMMOFFSET sz_HI**, `LDS R4, [RZ]`: `000e24000000180000000000ff047984` (12) vs `000ea80000001a0000000000ff047984` (13); the SM70 oracle prints `LDS.U` vs `LDS.U.64`.
* **ga10x ST_SIMMOFFSET sem_HI**, `ST.E [R4], R2`: `0001e400001149020000000004007385` (2) vs `0001e200001009020000000004007385` (0). NVIDIA prints `ST.E.STRONG.SYS` vs plain `ST.E`.
