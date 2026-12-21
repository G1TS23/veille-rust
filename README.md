# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 21 décembre 2026

- [Announcing rustup 1.29.4](https://blog.rust-lang.org/2026/12/17/Rustup-1.29.4/)  
  <sub>`rust-blog` · officiel · score 105</sub>  
  The rustup team has published a new point release of rustup, 1.29.4. Rustup is the recommended tool to install Rust, a programming language that empowers everyone to build reliable and efficient software. What's new in rustup 1.29.4 This is a small release which brings the following changes: rustls and OpenSSL are…
- [RUSTSEC-2026-0691: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0691.html)  
  <sub>`rustsec` · securite · score 102</sub>  
  Nested Wasm entry on an async fiber gets a fresh stack limit, guest can abort host
- [crates.io: API changes for crate versions](https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/)  
  <sub>`rust-blog` · officiel · score 100</sub>  
  TL;DR On 2027-02-01, GET /api/v1/crates/{name} will stop returning versions, keywords and categories by default. On the same day, GET /api/v1/crates/{name}/versions will always be paginated, with 10 versions per page by default. API clients that ignore meta.next_page will silently miss versions after this change. If…
- [This Week in Rust 682](https://this-week-in-rust.org/blog/2026/12/16/this-week-in-rust-682/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0693: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0693.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  GC on another thread misses Wasm stack roots and corrupts GC heap leading to host panic
- [RUSTSEC-2026-0692: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0692.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Winch: `table.copy`, `table.fill` and `table.init` desynchronise the native stack pointer, which can let a guest corrupt host memory
- [RUSTSEC-2026-0699: Vulnerability in matrix-sdk-crypto](https://rustsec.org/advisories/RUSTSEC-2026-0699.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Additional unverified keys are allowed in a user identity to act as a master-signing key
- [RUSTSEC-2026-0700: Vulnerability in matrix-sdk-crypto](https://rustsec.org/advisories/RUSTSEC-2026-0700.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  An in-progress emoji (SAS) verification can be replaced with a different one
- [RUSTSEC-2026-0702: Vulnerability in matrix-sdk-crypto](https://rustsec.org/advisories/RUSTSEC-2026-0702.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Entering the recovery key may mark a homeserver-supplied cross-signing identity as verified
- [RUSTSEC-2026-0701: Vulnerability in matrix-sdk-crypto](https://rustsec.org/advisories/RUSTSEC-2026-0701.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  A malicious homeserver can inject its own master signing key during QR verification of own devices

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-21 18:11 UTC
