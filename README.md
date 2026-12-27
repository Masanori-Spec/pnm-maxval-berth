# PnmMaxvalBerth

[配布ZIPをダウンロード](./PnmMaxvalBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: README.ja.md） · Sources（配布ZIP内: docs/SOURCES.md） · MIT

**Exact full-range Maxval conversion for single raw PGM/PPM images, with a byte-exact inverse receipt.**

Actual native PNG comparison（配布ZIP内: examples/native-display-comparison.png）

A P6 image with Maxval 15 and RGB (0,5,15) represents the same normalized encoded ratios as Maxval 255 and (0,85,255). Pillow already understands this. GDAL's tested default no-scale PNG conversion retains the literal sample codes, appropriate for raw measurement data but producing a darker displayed PNG in this normalized-image workflow. This tool makes the full-range representation explicit, refusing any rounding.

**Do not use this for categorical labels, scientific raw integers or arbitrary-valued pseudo-PNM images.** The explicit meaning contract is normalized sample ratios, not preservation of numerical raw codes.

## Use

Python 3.10+, standard library only; no network, native apps or third-party dependencies needed for the CLI.

    python3 pnm_maxval_berth.py audit examples/rgb15-source.pnm --meaning normalized-samples
    python3 pnm_maxval_berth.py apply examples/rgb15-source.pnm --meaning normalized-samples --expect-sha256 <source_sha256-from-audit> --output separate.pnm --receipt separate.json
    python3 pnm_maxval_berth.py restore separate.pnm separate.json --output original-copy.pnm

Audit reports both targets 255 and 65535, required denominator, exact feasibility, and the first noninteger sample index, pixel coordinate, channel and remainder for each unavailable target. Auto does not reduce source storage width. Explicit --target 255 allows exact narrowing; --target 65535 allows exact widening. READY writes a separate candidate and receipt, NOOP preserves the original bytes, HOLD exits 2 without creating files from a rejected plan. Apply requires the actual source SHA-256 and new output/receipt paths. Restore uses the receipt and never overwrites existing paths.

## Proof and inverse

For source Maxval M and samples v_i, target T is 255 or 65535. The only exact new integer code is w_i = v_i*T/M. The least common denominator of the reduced ratios is D=M/gcd(M,v_0,v_1,...); all samples fit if and only if T is a multiple of D. M=15 fits 255 in full. M=6 also fits 255 if only 0,2,4,6 are used, even though M does not divide T. M=31 with code 1 fits neither. M=257 fits 65535 fully; lower width requires checking actual used codes individually. Preserving used ratios does not preserve every unused future level.

The CLI changes the Maxval token and affected sample codes. All header bytes outside that token, P5/P6 format, dimensions, comments, delimiter, pixel order and RGB channel ordering remain unchanged. Two-byte values are read and stored **big-endian**. Every emitted ratio is cross-multiplication verified.

The receipt contains original header Base64, source/candidate SHA-256 and both Maxvals, **not the original raster**. Restore verifies candidate hash, header, dimensions and Maxvals, then computes each inverse v_i=w_i*M/T without rounding, reconstructs original header+raster, and checks original SHA-256. Apply checks this inverse before writing either file. Keep the receipt local if comments contain metadata. Hashes are identity/integrity checks, not authentication or a guarantee of atomic dual-file writes under disk errors.

## Narrow support

- Single raw P5/P6, width and height 1–65535, at most 8 million samples, at most 32 MiB per source/candidate, ASCII header ≤64 KiB. P2/P3, PBM, PAM/PFM, multiple images, trailing bytes, malformed or out-of-range samples HOLD.
- Printable ASCII comments before Maxval and decimal dimensions/Maxval. Exactly one ASCII whitespace byte separates Maxval and raster. No extra CRLF delimiter or post-Maxval comments. A first raster byte that itself equals whitespace or # is not skipped. CR delimiter immediately followed by an LF-valued raster sample is valid when length is exact.
- Exact normalized **encoded** channel fractions under the same color interpretation. No raw-code preservation, gamma/ICC/color-space conversion, resampling, alpha generation or guarantee across arbitrary display interpretations. No external converters in production.

## Measured verification

- Independent struct writer and Fraction/lcm oracle, separate from production gcd. 1,222 cases: 1,200 seeded random + 14 native scenarios + 8 exhaustive/boundary. 947 READY, 76 NOOP, 199 representation HOLD. P5 605, P6 617; 476 two-byte sources, 207 width increases and 117 exact reductions. 283,531 exact ratios, 586,715 original bytes restored identically. 42 additional invalid inputs/prefixes, 12 invalid receipts, 26 CLI checks.
- GDAL 3.10.3: 12/12 accepted small scenarios PASS. 342 actual PNG channel samples across original/candidate/reference. Source raw samples correct; ordinary source PNG normalized ratios differ for 83/114 samples, candidate and independent reference differ for 0. This is a normalized display-path distinction, not a GDAL bug.
- ImageMagick 7.1.1-43 Q16: 11/12 accepted small scenarios pass four-way original/candidate/reference/restored equality. One native equality HOLD: Maxval 65534 original white endpoints read 65534 instead of normalized 65535 (two source + two restored observations); candidate/reference are correct 65535. Exact ratio proof and inverse still pass; do not count this as four-way native equality. Two mathematically nonrepresentable cases yield rounded Q16 observations but are rejected by the CLI.
- Pillow 13: 462 small-case samples match their actual mode's expected quantization. Two full-16-bit no-op grids (every 0–65535 in P5 and independently in each RGB channel) give 262,144 actual sample observations. ImageMagick Q16 bytes, GDAL PNM raw and GDAL 16-bit PNG values all exact. Pillow P5 mode I confirms 65,536 values; 16-bit P6 mode RGB returns an 8-bit view (196,608 nearest-8-bit results exact, not a 16-bit readback). The full grids are no-op read checks; separate cases validate width changes.
- All examples are original artificial images. General depth conversion exists, e.g. Netpbm pamdepth; exactness gate, witness, header retention and compact reversible receipt are this tool's additions.

## Replay

    sh tests/verify_release.sh replay

Uses the recorded Pillow 13, ImageMagick Q16 7.1.1-43, and GDAL 3.10.3 Python bindings only for tests. Generates a fresh directory, reruns independent/native/CLI checks and compares all example bytes. Set GDAL_PYTHON if necessary. Different dependency versions may serialize PNGs/reports differently. No third-party code or assets bundled.
