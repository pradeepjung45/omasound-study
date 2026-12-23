# OmaSound — Double-Blind Laptop Speaker Listening Study

Live study page: **https://pradeepjung45.github.io/omasound-study/**

This public repository hosts strictly the static web player and **ITU-R BS.1770 loudness-matched (`-18.0 LUFS`, `|Δ| <= 0.1 LU`) lossless 48 kHz FLAC** clips for the OmaSound double-blind laptop speaker evaluation.

- **Double-blind integrity:** Which sample (`A` or `B`) is processed vs. unprocessed is randomized per track. The unblinding answer key is kept offline and cryptographically committed via SHA-256 in `clips/manifest.json` (`826db829f9a76e08b6a609441a8ad859c8eb22dc4e3630493e7b94e45245effd`) prior to data collection.
- **Audio licenses:**
  - *Griphop*, *Big Rock*, *The Complex*, *Midsummer Sky* — Kevin MacLeod (`incompetech.com`), licensed under **CC BY 4.0**.
  - *The City Dead-House* (Walt Whitman) — LibriVox, **Public Domain (CC0)**.
