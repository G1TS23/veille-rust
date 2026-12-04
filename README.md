# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 4 décembre 2026

- [Announcing Rust 1.100.1](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/)  
  <sub>`rust-blog` · officiel · score 105</sub>  
  The Rust team has published a new point release of Rust, 1.100.1. Rust is a programming language that is empowering everyone to build reliable and efficient software. If you have a previous version of Rust installed via rustup, getting Rust 1.100.1 is as easy as: $ rustup update stable If you don't have it already,…
- [This Week in Rust 680](https://this-week-in-rust.org/blog/2026/12/02/this-week-in-rust-680/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [This Week in Rust 679](https://this-week-in-rust.org/blog/2026/11/25/this-week-in-rust-679/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0627: cap-async-std is unmaintained](https://rustsec.org/advisories/RUSTSEC-2026-0627.html)  
  <sub>`rustsec` · securite · score 98</sub>  
  `cap-async-std` has been discontinued
- [RUSTSEC-2026-0602: Vulnerability in dryoc](https://rustsec.org/advisories/RUSTSEC-2026-0602.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Ed25519 signing key pairs with an inconsistent embedded public key are accepted
- [RUSTSEC-2026-0628: Vulnerability in calamine](https://rustsec.org/advisories/RUSTSEC-2026-0628.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  calamine: crafted .xls / .xlsb / .ods files cause panics and unbounded allocations (DoS)
- [RUSTSEC-2025-0174: cargo-component is unmaintained](https://rustsec.org/advisories/RUSTSEC-2025-0174.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  cargo-component is unmaintained
- [RUSTSEC-2026-0625: Vulnerability in libcrux-ecdsa](https://rustsec.org/advisories/RUSTSEC-2026-0625.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Timing side channel in P-256 scalar validation leaks leading zero bytes of nonces and signing keys
- [RUSTSEC-2026-0624: Vulnerability in sevenz-rust2](https://rustsec.org/advisories/RUSTSEC-2026-0624.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Extraction could write files outside the destination directory
- [RUSTSEC-2026-0626: Vulnerability in snow](https://rustsec.org/advisories/RUSTSEC-2026-0626.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `HandshakeState` error rollback does not restore the `CipherState`, leading to unauthenticated DoS and potential encrypted public key leak

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-04 14:55 UTC
