# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 17 décembre 2026

- [Announcing rustup 1.29.4](https://blog.rust-lang.org/2026/12/17/Rustup-1.29.4/)  
  <sub>`rust-blog` · officiel · score 105</sub>  
  The rustup team has published a new point release of rustup, 1.29.4. Rustup is the recommended tool to install Rust, a programming language that empowers everyone to build reliable and efficient software. What's new in rustup 1.29.4 This is a small release which brings the following changes: rustls and OpenSSL are…
- [This Week in Rust 682](https://this-week-in-rust.org/blog/2026/12/16/this-week-in-rust-682/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [This Week in Rust 681](https://this-week-in-rust.org/blog/2026/12/09/this-week-in-rust-681/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0667: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0667.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Predictable MIME boundaries on `wasm32-unknown-unknown` allow MIME part injection
- [RUSTSEC-2026-0688: numkeys-types contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0688.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `numkeys-types` was removed from crates.io for malicious code
- [RUSTSEC-2026-0686: numkeys-client contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0686.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `numkeys-client` was removed from crates.io for malicious code
- [RUSTSEC-2026-0689: numkeys contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0689.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `numkeys` was removed from crates.io for malicious code
- [RUSTSEC-2026-0690: numkeys-core contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0690.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `numkeys-core` was removed from crates.io for malicious code
- [RUSTSEC-2026-0687: numkeys-crypto contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0687.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `numkeys-crypto` was removed from crates.io for malicious code
- [RUSTSEC-2026-0683: crate-seal contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0683.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `crate-seal` was removed from crates.io for malicious code

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-17 15:21 UTC
