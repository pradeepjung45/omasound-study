# OmaSound — Double-Blind Laptop Speaker Listening Study

Live study page: **https://pradeepjung45.github.io/omasound-study/**

This public repository hosts strictly the static web player and **ITU-R BS.1770 loudness-matched (`|Δ| = 0.0 LU`, peak-protected `-14.0` to `-16.3 LUFS`) transparent `192 kbps` AAC-LC (`48 kHz`, `.m4a`, sample-synced and encoded from lossless `48 kHz` PCM masters)** clips (`omasound-p4-v3`) for fast global playback in the OmaSound double-blind laptop speaker evaluation.

- **Double-blind & bias controls:** Both track presentation order and per-track `A`/`B` assignment are randomized per session. Prompts use neutral overall-preference wording, require an explicit playback-device selection and `>= 3.0 s` audition on both `A` and `B`, disable preference-strength ratings on ties, and stratify OS-level speaker DSP (`Linux` vs `Windows`/`macOS`).
- **Cryptographic key commitment:** The offline unblinding answer key is cryptographically committed via SHA-256 in `clips/manifest.json` (`418ab8cc5e6af94da1af922765ef60e1bba9559a257bd2cbf16daa3b3ec1bf67`) prior to data collection, alongside full LV2 render provenance (`volume = 0.65`, `Auto` mode, `Fidelity` tier).
- **Audio licenses:**
  - *Griphop*, *Big Rock*, *The Complex*, *Midsummer Sky* — Kevin MacLeod (`incompetech.com`), licensed under **CC BY 4.0**.
  - *The City Dead-House* (Walt Whitman) — LibriVox, **Public Domain (CC0)**.
