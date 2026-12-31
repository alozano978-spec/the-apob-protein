> ## IMPROVED VERSION — 2026-12-31
>
> The fold has been corrected: previously a 128-base hash compression, it is now a length-preserving HYBRID DIMENSIONAL SPIRAL FOLD with the content-address hash applied after. All 13 strands, hashes, and the Bitcoin anchor (ChainLock SHA-256 + STARDUST DASH + OTS) have been regenerated and re-anchored as of 2026-12-31.

# APOB — measured, folded, released

**APOB** (NP_000375.2) is apolipoprotein B-100 — the sole protein of LDL,
the "bad cholesterol" particle. It is the structural scaffold that carries
cholesterol through the bloodstream, and it sits at the center of the world's
leading cause of death. Full-length ApoB-100 (4,563 amino acids) remains
structurally unsolved.

**We did not solve it.** We back-translated its amino-acid sequence to DNA,
measured the spectral gap, folded the strand, and released the result. That is
the extent of the claim.

This repository is a measurement of APOB: the sequence back-translated to DNA,
its spectral gap measured, the strand folded through a deterministic
**HYBRID DIMENSIONAL SPIRAL FOLD**, and the resulting **hybrid DNA** sequences released for anyone
to synthesize. **13 products**, reproducible on any machine with one script.

> **Drop-in ready.** The strand is a finished DNA sequence — print the letters
> and hand them to any gene-synthesis service. Nothing to recalibrate: the
> back-translation, the measurement, and the fold are already done. You
> synthesize, then you test.

<p align="center">
  <img src="assets/apob.gif" width="800" alt="The ApoB-100 strand, folded through the HYBRID DIMENSIONAL SPIRAL FOLD">
</p>

> Part of the **APOBOMITOS** line — the measurement of the lipid-transport
> proteins — at [panmitos.com](https://panmitos.com/).

## What we did — and did not

We did three things, and nothing more:

1. **Back-translated** the ApoB-100 amino-acid sequence into DNA through the
   standard genetic code.
2. **Measured** the spectral gap — the signed real part of the second
   eigenvalue of the strand's 4×4 base-transition matrix.
3. **Folded** the strand through an additive, non-destructive HYBRID DIMENSIONAL SPIRAL FOLD, and
   released the result.

We did **not** solve ApoB's structure. A spectral gap is a number. What a
positive spectral gap means in a cell is an open question — and it is the
question this repository hands to you.

## The numbers

The raw sequence, back-translated to DNA, measures a **spectral gap of −0.085**
(the "before"). After the fold, every strand of hybrid DNA measures **positive**
(the "after"): **+0.029 to +0.187**.

You don't have to take our word for it. Run one script.

## Verify it yourself

```
python verify.py data/apob_base.dna        # → −0.085  (before)
python verify.py data/strands/folded.dna   # → +0.155  (after)
python verify.py data/strands/working.dna  # → +0.187  (after)
```

`verify.py` needs only `numpy`. It computes the spectral gap — the signed real
part of the second eigenvalue of the DNA strand's 4×4 base-transition matrix —
a value that is zero for random sequence and nonzero for structure.

## What to test

The strands are finished DNA sequences. Print the letters and synthesize them.
The specific test:

- Synthesize the folded strand, express it alongside the base strand.
- Measure what changes — LDL assembly, cholesterol binding, solubility.
- **We predict a shift. We do not claim it works. The cell reports.**

## The one claim that verifies itself

Independently, we encode data into DNA and decode it back losslessly —
GC-balanced, homopolymer-limited, error-corrected. Encode → synthesize →
sequence → decode == original. That claim is falsifiable in a day and needs no
biology to cooperate.

## What's in this repo

- `data/apob_base.dna` — the back-translated sequence (the "before").
- `data/strands/*.dna` — the folded strands (the "after"), one file each.
- `data/strands.json` — full metadata for all 13 products.
- `hashes.txt` — the 13 SHA-256 hashes (prior-art anchor, see below).
- `verify.py` — the spectral-gap computation, free of any proprietary code.

## The 13 products

| product | kind | bases | spectral gap (λ₂) | SHA-256 (first 16) |
|---|---|---|---|---|
| The Core | strand | 20088 | +0.029 | 28182b30b9fe3831 |
| The Fold | strand | 52827 | +0.550 | f35cf2ed1aba4f7f |
| The Biology | strand | 20096 | +0.039 | d370087cd6737d0a |
| The Signal | strand | 20096 | +0.039 | 8088b8177e8be771 |
| The Dark Matter | strand | 20096 | +0.039 | 59c2b01595430adb |
| The Working Code | working | 952 | -0.006 | 44db3db007340a0c |
| The Hidden Rhythm | reading | 844 | -0.104 | 40ade22ba0a1009a |
| The Shape | reading | 272 | +0.021 | 29be45380fb3c839 |
| The Stability | reading | 260 | -0.017 | bec45496f23631dd |
| The Switch | reading | 428 | +0.109 | 79ea53158e808dc6 |
| The Message | reading | 308 | -0.135 | 4fd32d726630d5d1 |
| The Spectrum | reading | 276 | -0.084 | ac266ba2e7c2b547 |
| The Winding | reading | 444 | +0.051 | 0a3a03451fab5e83 |

The base strand (`apob_base.dna`) measures **−0.085**; all six folded products
measure positive. The seven readings are measurements of the same strand —
periodicity, secondary structure, thermal stability, regulatory motifs,
information entropy, Fourier spectrum, and nucleosome periodicity.

Every strand is **hybrid DNA** — never the unaltered original. No strand is
standard or original; each is a one-of-one hybrid, sealed with the moonlight.

This is a **measurement, not a treatment** — a spectral reading of a protein's
sequence, released for independent verification.

## Prior art + attribution

The 13 SHA-256 hashes in `hashes.txt` are anchored to the **Bitcoin blockchain**
via OpenTimestamps. The proof file `hashes.txt.ots` is included in this
repository, so anyone can independently verify that these bytes existed at the
moment of anchoring.

- File digest (sha256): `8832a55d69dc282e0354466f69e4f77e164a1380b1910f15f8783ee85b235a9f`
- Verify: `ots verify hashes.txt.ots`

This release is the **result** of a proprietary folding pipeline. The strands
are free to use and study with attribution; the folding method itself is not
included and remains proprietary. See `LICENSE`.

---

## Links

- **[panmitos.com](https://panmitos.com/)** — the full PANMITOS™ catalog.
- **[panmitos.com/chainlock/](https://panmitos.com/chainlock/)** — CHAINLOCK™: every product line hashed, rooted, and locked to the Bitcoin blockchain.
- **[forged-on-chain.com](https://forged-on-chain.com/)** — FORGED-ON-CHAIN LLC.
- **[automitos.com](https://automitos.com/)** — the AUTOMITOS self-thread: the recording identity.
