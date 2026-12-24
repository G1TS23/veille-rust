# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 24 décembre 2026

- [RUSTSEC-2026-0691: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0691.html)  
  <sub>`rustsec` · securite · score 102</sub>  
  Nested Wasm entry on an async fiber gets a fresh stack limit, guest can abort host
- [Announcing Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)  
  <sub>`rust-blog` · officiel · score 100</sub>  
  The Rust team is happy to announce a new version of Rust, 1.101.0. Rust is a programming language empowering everyone to build reliable and efficient software. If you have a previous version of Rust installed via rustup, you can get 1.101.0 with: $ rustup update stable If you don't have it already, you can get rustup…
- [This Week in Rust 683](https://this-week-in-rust.org/blog/2026/12/23/this-week-in-rust-683/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [crates.io: API changes for crate versions](https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/)  
  <sub>`rust-blog` · officiel · score 100</sub>  
  TL;DR On 2027-02-01, GET /api/v1/crates/{name} will stop returning versions, keywords and categories by default. On the same day, GET /api/v1/crates/{name}/versions will always be paginated, with 10 versions per page by default. API clients that ignore meta.next_page will silently miss versions after this change. If…
- [Rust 1.101.0](https://github.com/rust-lang/rust/releases/tag/1.101.0)  
  <sub>`rustc-releases` · release · score 95</sub>  
  Language Stabilize the #\[optimize\] attribute, which lets you hint the compiler to optimize an individual function for size or speed, or to reduce optimizations with none (similar to -Copt-level=0). The attribute also applies to closures defined inside the annotated function. Allow unary operand types to be inferred…
- [RUSTSEC-2026-0707: Vulnerability in fips204](https://rustsec.org/advisories/RUSTSEC-2026-0707.html)  
  <sub>`rustsec` · securite · score 95</sub>  
  Compiler-introduced branches on secret coefficients on some targets
- [RUSTSEC-2026-0693: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0693.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  GC on another thread misses Wasm stack roots and corrupts GC heap leading to host panic
- [RUSTSEC-2026-0692: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0692.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Winch: `table.copy`, `table.fill` and `table.init` desynchronise the native stack pointer, which can let a guest corrupt host memory
- [RUSTSEC-2026-0720: Vulnerability in etherparse](https://rustsec.org/advisories/RUSTSEC-2026-0720.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Uninitialized address buffers passed to readers in `ArpPacket::read`
- [RUSTSEC-2026-0721: Vulnerability in etherparse](https://rustsec.org/advisories/RUSTSEC-2026-0721.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Uninitialized or stale bytes exposed during IP fragment reassembly

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-24 15:55 UTC
