# The smallest sorting networks on 14 and 15 channels have 51 and 56 comparators: Lean proofs, source archive

A sorting network on n channels with the fewest comparators has S(n) of them. We have Lean 4 proofs that S(14) = 51 and S(15) = 56. That networks of these sizes exist was known; the proofs show that no smaller ones do. This repository holds every Lean text and every number file of both proofs, in two releases.

| release | what it proves | size |
|---|---|---|
| [`s15-v1.0`](https://github.com/tejasvi/sorting-networks-s14-s15-lean/releases/tag/s15-v1.0) | the step from S(14) >= 51 to S(15) >= 56 | 266 GB, 737,779 modules |
| [`s14-v1.0`](https://github.com/tejasvi/sorting-networks-s14-s15-lean/releases/tag/s14-v1.0) | S(14) >= 51; it uses modules of the first release | 617 GB, 4,269,376 modules |

S(15) = 56 rests on both. The first release alone does not prove that S(14) is at least 51.

## Where to begin

1. **What is claimed.** Load `S15_README_and_lists.tar.zst` (136 MB) from the first release. `statement/S13/Defs.lean` in it defines network, sorting and length in about 100 lines. The two final theorems are in `final/`.
2. **One piece.** The same archive has `check.py`. `python3 check.py list 'S030.*'` names the archives that one complete start needs (12.4 GB). `python3 check.py build 'S030.*'` compiles it with everything below it and compares each compiled file with the checksum of our build. This takes about 7 processor hours and 10 GB of memory.
3. **The rest** works in the same way. The README in each release says how, and what other pieces cost.

You need Lean 4.35.0-rc3 and Mathlib at commit `c55e6e786f49471c72fbddbec5415808896aec1e`.

## Limits

- On an empty machine, from these archives and with the full kernel check, we compiled 75,760 of the 737,779 modules of the first release and 51,913 of the 4,269,376 of the second. Every one gave the file of our build or, where that file holds a folder name, the second checksum. The other modules were not compiled there. `MODULES.tsv` in each release says for each module what was done instead.
- For every other module the text is tied to its compiled file in one of these ways: it was compiled again elsewhere, mostly with the kernel check left out, a program wrote it back out of the compiled file, or the run that made the compiled file wrote down its checksum. This shows that the texts are the right ones. It is no second check of the proof.
- 71 modules of the first release were published without their second checksum, so `check.py` reports them as different. Three files beside the archives of `s15-v1.0` correct this; begin with `SUPPLEMENT_s15.md`.
- By our estimate, compiling the whole first release takes 100,000 to 200,000 processor hours, and both take more. The last module of the first release needs 794 GB of memory.
- The compiled files are not public, only their checksums.
- No second proof checker has checked the whole proof. The two final modules were also checked by nanoda.

## Paper and packages

- The paper: [10.5281/zenodo.25795509](https://doi.org/10.5281/zenodo.25795509)
- Small packages with the statements, the final modules and the axioms: [S(14) = 51](https://doi.org/10.5281/zenodo.25795676), [S(15) = 56](https://doi.org/10.5281/zenodo.25795675)
- [S(16) = 60](https://doi.org/10.5281/zenodo.25701150)

## Licences

Lean texts and programs: Apache License 2.0 (`LICENSE`). Data and lists: CC BY 4.0 (`LICENSE-CC-BY-4.0.txt`). The data for 11 channels are converted from the certificate by Jannis Harder ([doi:10.5281/zenodo.4108365](https://doi.org/10.5281/zenodo.4108365), CC BY 4.0).
