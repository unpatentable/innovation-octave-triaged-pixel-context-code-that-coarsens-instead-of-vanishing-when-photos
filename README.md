# Octave-Triaged Pixel Context Code That Coarsens Instead of Vanishing When Photos Are Reshared

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Digital Preservation](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=digital-preservation)

---

### Why We Invented This Technology
Roughly 5 billion smartphone users each hold thousands of personal photos and videos that lose their context the moment they are shared or backed up: messaging apps and social platforms strip capture date, location, and captions, and filenames become meaningless strings. Each person loses a small amount of time often (about 30 seconds re-finding or re-identifying a photo, several times a week, by my estimate), and a larger amount permanently, when families inherit archives where nobody can say who is pictured, when, or where. If nothing changes, the most photographed generation in history leaves trillions of images that are technically preserved but effectively anonymous. This estimate is from general knowledge, not from a web search.

### The Innovation
## Abstract
Photo context (when, where, who, caption) is lost because it travels beside the pixels, and robust watermarks that could carry it fail all-or-nothing. This disclosure describes a registry-free, weight-free pixel code that borrows physiological stress triage: vital functions are kept and the rest shed in order. A prefix-ordered context word is written into the phases of octave-spaced frequency annuli, with coarse prefixes (year, region) in the lowest octaves and fine suffixes (minute, street, caption) in higher ones. Each octave repeats all coarser bits. Downscaling therefore coarsens the context at the same rate it coarsens the picture, and cropping loses nothing. Compliant libraries rewrite the recovered context into standard metadata and regenerate the mark without accumulating distortion.

## Background & Prior Work
EXIF, XMP and IPTC fields live in container segments that messaging and social pipelines discard, and screenshots discard everything but displayed pixels. C2PA "durable" credentials (from recall) bind a watermark or fingerprint identifier to a remote manifest store. They depend on that registry surviving and on the identifier decoding in full. Neural watermarks such as TrustMark (recall) and [InvisMark](https://arxiv.org/pdf/2411.07795) carry a flat ID plus error correction and need specific model weights. Digimarc's ["Geographically watermarked imagery"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6950519) patents put coordinates in a flat tiled payload (196 bits in a 128×128 tile, per the search summary). Phone "frame watermarks" print the date and place visibly and are lost on cropping.

All of these are flat codes: below a quality threshold the whole payload disappears. None orders the meaning of the payload against the image's own scale-space. Multiresolution watermarking and quantization index modulation (Chen & Wornell, 2001) exist as components; this disclosure combines them differently.

## Competitive Landscape & Strategic Edge
Adobe, Digimarc, Google (SynthID), Meta and the C2PA coalition optimise for provenance and authenticity: an unforgeable pointer to a signed record, aimed at publishers and AI labelling. Their blind spot is the personal archive. A descendant does not need proof; they need "1998, near Lisbon, from Aunt Rosa" to be readable decades after any registry has closed. Platform vendors also assume that either all metadata survives or none does. This design's edge is semantic graceful degradation with no server, no account and no trained model. The decoder is an FFT, a lattice rule and a convolutional decoder, specifiable in a few pages and re-implementable by future archivists. Open publication suits its role as a shared layer between competing platforms.

## Core Concept
**Triage-ordered context word.** Context is serialised so that every prefix is a valid, coarser statement.
- **T (28 bits):** minutes since 1900-01-01 UTC, a range of about 510 years. The top 9 bits give a bucket of about one year (2^19 min ≈ 364 days), the top 14 about 11 days, the top 18 about 17 hours.
- **G (32 bits):** Morton-interleaved latitude and longitude, 16 bits each. The full cell is about 0.3 × 0.6 km at the equator. Prefixes of 8, 16 and 24 bits give cells of 11.25° × 22.5°, about 78 × 156 km, and about 5 × 10 km.
- **W (16 bits):** a truncated hash of the originator's contact identifier. It is k-anonymous: about 10^10/65,536 ≈ 150,000 identifiers share each token, while a false match within 500 local contacts has probability of about 0.8%.
- **F (3 bits):** version and field-valid flags.
- **C (192 bits, optional):** caption or names, as 32 six-bit characters or 24 UTF-8 bytes.

**Carrier geometry.** Luma is partitioned into square tiles of side P = E/4, where E is the long edge, anchored at the top-left corner. Partial tiles use symmetric extension. Each tile is transformed by a 2-D DFT. Layer k (k = 0…4) is the annulus 1.5·2^k ≤ r < 3·2^k cycles per tile, which is 6·2^k to 12·2^k cycles per long edge. It contains about 10.6·4^k conjugate-unique complex coefficients: roughly 10, 42, 170, 679 and 2,714. The annuli are disjoint, so the layers are orthogonal. Each layer carries all coarser bits plus its own:

| Layer | Bits added | Cumulative bits | Target minimum long edge (px) |
|---|---|---|---|
| L0 | F, T[27:19], G[31:24] | 20 | ~96 |
| L1 | T[18:14], G[23:16] | 33 | ~192 |
| L2 | T[13:10], G[15:8], W | 61 | ~384 |
| L3 | T[9:0], G[7:0] | 79 | ~768 |
| L4 | C | 271 | ~1,536 |

The size targets are design estimates at JPEG quality of about 70, set at four times the Nyquist requirement of each band's upper edge. Because the layers nest, any single surviving layer yields the complete context at that layer's precision. Downscaling removes layers from the top, which coarsens the context. Cropping at retained resolution defeats only the tile-sparse low layers, and the high layers that remain carry everything.

**Embedding by phase lattice.** Each layer's bits plus a CRC (8 bits for L0–L1, 16 for L2–L4) are encoded with a rate-1/3, constraint-length-7 tail-biting convolutional code. The coded bits are repeated cyclically to fill the layer, with a tile-dependent starting offset so that neighbouring tiles carry complementary segments. One eighth of the coefficients are pilots with fixed bits. For coefficient i with phase θ_i, coded bit b_i and published pseudo-random dither d_i ∈ [0, Δθ):

θ_i′ = Δθ·round((θ_i − d_i − b_i·Δθ/2)/Δθ) + d_i + b_i·Δθ/2

Magnitude is unchanged and conjugates are mirrored. Δθ = π/16 by default, with a usable range of π/32 to π/8. The embedding operates on the host's own phase, so the host image does not act as interference. An additive spread-spectrum mark cannot offer this in low octaves, where image energy dominates. Phase is also invariant to gain, contrast and linear-phase resampling filters. Distortion is multiplicative: Δθ²/12 ≈ 0.32% of band energy. For luma with standard deviation of about 50 and a 1/f² spectrum, that is an estimated 42 dB PSNR, concentrated where content masks it. After 8-bit rounding, embedding is iterated two or three times.

As a form of stress inoculation, the embedder then runs a reference battery: 1,600 px at quality 70, 384 px at quality 60, and 96 px at quality 75. Where a layer fails its target, coefficients below a magnitude floor are raised to it, within a 40 dB cap.

**Decoding and rehydration.** The decoder runs in four steps.
1. It hypothesises frame-anchored tiles (P = E′/4). If that fails, it searches scale and offset for maximum pilot coherence, for crops and screenshots.
2. It refines the affine alignment from coarse to fine, fitting pilot phase ramps at L0 and then at each higher layer. Low octaves tolerate misalignment about 16 times larger than L4, so the layer structure also serves as a synchronisation pyramid.
3. It computes soft metrics m_i = cos(2π(θ̂_i − d_i)/Δθ), weighted by w_i = |c_i|²/(|c_i|² + σ²), and combines them across tiles.
4. It Viterbi-decodes layers from finest to coarsest and accepts the first that passes its CRC.

The gallery then writes standard EXIF and XMP fields with explicit uncertainty, for example GPSHPositioningError for the place cell and a date-range property for time. Search and timelines then work without user action.

**Load meter and recovery.** For each layer, λ_k = (1 − ⟨|m_i|⟩_w)/(1 − 2/π). It is 0 when fresh and 1 when the phases are uniformly scrambled. When a compliant library decodes a layer and finds λ_k > 0.4, it re-applies the embedding equation with the decoded bits, typically while idle or charging. Re-quantisation is idempotent: each phase moves only by its accumulated error, so repeated regeneration does not stack distortion the way additive re-marking does. Where the library holds a sibling copy with deeper layers (matching prefix and perceptual similarity), the finer context is restored to the coarse copy.

**Privacy dial.** At share time the sender caps precision per field (for example G to 16 bits, C omitted), mirroring existing "include location" toggles. Re-quantising with random bits erases the mark. An optional embodiment adds a second tile lattice offset by P/2 for deeper crops, at the cost of extra distortion.

## Physics & Logical Feasibility
Resampling to a long edge of N pixels preserves spatial frequencies below N/2 cycles per edge, so each octave layer has a hard, predictable survival size. Coefficient power in natural images rises by about four times per octave downward, which gives lower layers large phase signal-to-noise ratios. Phase noise is approximately σ/|c|. For L4 at 1,600 px and quality of about 70, the estimated tangential noise is about 0.02 rad against a decision threshold of Δθ/4 ≈ 0.05 rad. That gives a raw error rate of a few percent, correctable at the layer's code rate of about 0.1. These figures are estimates, not measurements.

Critical assumptions:
- The image is a natural photograph with texture or sensor noise. Flat synthetic graphics fall in JPEG dead zones and carry fewer layers.
- No strong geometric warping has been applied.
- A crop retains at least one whole tile, which is guaranteed when at least 50% of each dimension is kept.
- L0–L1 need several tiles and so are meant for uncropped thumbnails.

## Implementation Readiness & Key Constraints
All components are mature: FFT, dithered lattice quantisation, convolutional coding and CRC. A proposed roadmap:
1. **Months 0–6:** an open reference codec (C/Rust/WASM) with the stress battery and a conformance corpus.
2. **Months 6–18:** measured survival through real messaging, social, screenshot and cloud-migration pipelines; psychovisual tuning of Δθ per layer; mobile optimisation. Per-tile FFTs are computationally trivial on phones.
3. **Months 18–36:** a published specification, integration into open-source galleries and camera apps, and proposals to operating-system photo pipelines and standards bodies as a self-contained complement to C2PA soft bindings.

The main dependencies are default-on embedding at capture or export, and decoding at library ingest. Legacy photos are marked once from their surviving EXIF. Estimated development cost is under $20 million, far below the ceiling.

## Utility & Purpose
The context travels inside the picture, so no hop can separate them. A forwarded, recompressed photo arrives already dated and placed. A screenshot of a thumbnail still files itself under the right year and region. Scanned prints labelled once stay labelled. This removes the repeated scrolling, guessing and re-labelling the problem statement describes. Beneficiaries include families, heirs, genealogists, community archives, journalists handling forwarded material, humanitarian family-tracing services and memory institutions ingesting donated personal collections. Immediate uses are gallery auto-organisation, metadata-preserving cloud migration, and messaging apps that restore context on receipt.

## Potential Applications & Impact
Beyond personal libraries, the same code can carry accession numbers for museums, coarse capture context for citizen-science imagery, and rights or contact tokens for photographers. Video can use it per keyframe with temporal soft-combining. The load meter gives archives a quantitative "generations-from-original" indicator for copy selection.

The wider consequence is a change in what counts as successful preservation. Metadata usually either survives or is lost. Here it survives at reduced precision, and the remaining uncertainty is stated explicitly. That principle could extend to audio, documents and 3-D assets. A public, model-free specification also reduces reliance on vendor registries and trained decoders, which are major long-term risks in digital preservation, and it gives provenance systems a registry-independent fallback layer.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per image is negligible: a few FFTs. No servers, accounts or licences are required. Two mobile operating-system vendors and a handful of messaging platforms control most capture and transit, so a small number of integrations would reach billions of users. Open-source galleries can lead and interoperate at once, because the code needs only pixels. The barriers are platform incentive, privacy review, and a demonstration that the mark is imperceptible across diverse content. The enabling factors are existing industry and regulatory momentum around content credentials, on-device compute, and user frustration with stripped metadata. Open, unpatented publication removes the licensing friction that has confined robust watermarking to proprietary ecosystems.

## Risk & Counterarguments
- **Privacy:** platforms strip GPS partly to protect users, and a pixel-borne location could re-expose them. The precision cap, conservative defaults and the erase tool are therefore essential. Data-protection law may treat the payload as personal data.
- **Forgery:** the context is an unauthenticated caption and can be forged. It complements signed provenance and does not replace it.
- **Destruction:** generative re-rendering, heavy filters, rotation and warping can destroy the mark. Search results confirm regeneration attacks defeat robust watermarks generally.
- **Capacity limits:** flat or synthetic images hold fewer layers.
- **Unverified estimates:** robustness and imperceptibility figures are untested and may require a larger Δθ or fewer layers.
- **Adoption:** without default embedding, coverage stays partial.

## Open Questions & Future Research Directions
- What are the perceptual thresholds for low-octave phase quantisation, where PSNR is a poor proxy?
- What are the measured survival curves per layer across real platform pipelines and repeated hops?
- How should HDR gain maps, wide-gamut content and video inter-frame coding be handled?
- Would rotation-tolerant synchronisation, non-binary lattices or polar codes raise capacity?
- Can compact name encodings serve non-Latin scripts within 192 bits?
- Can selectively encrypted fine layers give family-only precision without key-management friction?
- How should coarse context be reconciled with conflicting sidecar metadata?
- Can the regeneration loop be formally shown to have bounded drift?
- Could optional signatures in L4 link the code to C2PA manifests?

## Novelty Threshold Justification
**Medium Novelty.** The components are known: phase and QIM watermarking, multiresolution embedding, and geographic payloads. The closest prior art found is:
- Digimarc's geographic watermark patents, which use flat payloads.
- [Quality-scalability-aware watermarking](https://doi.org/10.1109/tip.2016.2599785), which scales by coefficient bit-planes and not by payload meaning.
- Flat-ID neural marks with timestamps, such as [arXiv 2610.40204](https://arxiv.org/pdf/2610.40204).
- Feedback embedding in [US 8,045,748](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8045748).

Three searches surfaced no disclosure of the following, though three searches are not exhaustive:
1. Prefix-ordered time and place fields cumulatively nested across octave annuli, so that context precision degrades in step with image resolution.
2. The same layers serving as a synchronisation pyramid.
3. Idempotent phase-lattice regeneration triggered by a per-layer load metric.

## References & Prior Art Checks
- Chen & Wornell, "Quantization Index Modulation," IEEE Trans. Inf. Theory, 2001 (recall).
- C2PA Technical Specification, soft bindings (recall).
- Bui et al., "TrustMark," arXiv 2311.18297 (recall).
- [US 6,950,519](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6950519) and [US 8,027,506](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8027506), Digimarc geographic watermarking.
- [US 8,045,748](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8045748), channel-adapted embedding.
- [Quality Scalability Aware Watermarking](https://doi.org/10.1109/tip.2016.2599785), IEEE TIP 2016.
- [InvisMark](https://arxiv.org/pdf/2411.07795).
- [Latent Coordinate Sign Clamping](https://arxiv.org/pdf/2610.40204).
- [Re-Watermarking as Removal](https://arxiv.org/pdf/2605.16796).

**Prior art searched:**
1. Query: `watermark "re-embedding" OR "regeneration" OR "refresh" restore watermark strength after repeated recompression generation loss measured detection margin`. Used: US 8,045,748 and arXiv 2605.16796. No refresh-to-set-point scheme was found.
2. Query: `multiresolution robust image watermark payload timestamp geolocation hierarchical "unequal error protection" graceful degradation metadata survives social media stripping`. Used: arXiv 2610.40204 and InvisMark. No tiered context fields were found.
3. Query: `watermark payload "most significant bits" embedded in lower frequency subbands coarse-to-fine "successive refinement" OR "hierarchical modulation" OR "layered" geohash OR timestamp prefix survives downscaling thumbnail`. Used: IEEE TIP 2016 and the Digimarc patents US 6,950,519, US 7,502,489 and US 8,027,506. No prefix-ordered layering was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/octave-triaged-pixel-context-code-that-coarsens-instead-of-vanishing-when-photos-are-reshared)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-octave-triaged-pixel-context-code-that-coarsens-instead-of-vanishing-when-photos-are-reshared)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-octave-triaged-pixel-context-code-that-coarsens-instead-of-vanishing-when-photos-are-reshared)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Octave-Triaged-Pixel-Context-Code-That-Coarsens-Instead-of-Vanishing-When-Photos-Are-Reshared.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Octave-Triaged-Pixel-Context-Code-That-Coarsens-Instead-of-Vanishing-W.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Octave-Triaged-Pixel-Context-Code-That-Coarsens-Instead-of-Vanishing.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/R58dHjVWJvwaMH3wmvPBklsRV_ZD_8lJ6uliErKsBms)
- [View Implementation Guide on Arweave](https://arweave.net/VBSFzchvKPkTmdEMJCao3e-Ijn8vm8cyj-q4VrTAEI8)

**Suggested Citation:**
> Unpatentable.org (2026). *Octave-Triaged Pixel Context Code That Coarsens Instead of Vanishing When Photos Are Reshared.* Defensive Publication Series.
> https://unpatentable.org/innovation/octave-triaged-pixel-context-code-that-coarsens-instead-of-vanishing-when-photos-are-reshared

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Digital Preservation",
  "published": "2026-11-28",
  "arweave_main_tx": "R58dHjVWJvwaMH3wmvPBklsRV_ZD_8lJ6uliErKsBms",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "VBSFzchvKPkTmdEMJCao3e-Ijn8vm8cyj-q4VrTAEI8",
  "value_unlocked": "$17B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
