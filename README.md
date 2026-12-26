# OmaSound — Double-Blind Laptop Speaker Listening Study

Live study page: **https://pradeepjung45.github.io/omasound-study/**

This public repository hosts strictly the static web player and **ITU-R BS.1770 loudness-matched (`-18.0 LUFS`, `|Δ| <= 0.1 LU`, actual `0.0 LU` across all 5 tracks) lossless 48 kHz FLAC** clips (`omasound-p4-v2`) for the OmaSound double-blind laptop speaker evaluation.

- **Double-blind & bias controls:** Both track presentation order and per-track `A`/`B` assignment are randomized per session. Prompts use neutral overall-preference wording, require an explicit playback-device selection and `>= 3.0 s` audition on both `A` and `B`, disable preference-strength ratings on ties, and stratify OS-level speaker DSP (`Linux` vs `Windows`/`macOS`).
- **Cryptographic key commitment:** The offline unblinding answer key is cryptographically committed via SHA-256 in `clips/manifest.json` (`4362b479b763667d7d04b8239c7fec41daf69198b78b2ef3b6b187b3eaa0d369`) prior to data collection, alongside full LV2 render provenance.
- **Audio licenses:**
  - *Griphop*, *Big Rock*, *The Complex*, *Midsummer Sky* — Kevin MacLeod (`incompetech.com`), licensed under **CC BY 4.0**.
  - *The City Dead-House* (Walt Whitman) — LibriVox, **Public Domain (CC0)**.
