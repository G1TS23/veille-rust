# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 30 décembre 2026

- [Announcing Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)  
  <sub>`rust-blog` · officiel · score 100</sub>  
  The Rust team is happy to announce a new version of Rust, 1.101.0. Rust is a programming language empowering everyone to build reliable and efficient software. If you have a previous version of Rust installed via rustup, you can get 1.101.0 with: $ rustup update stable If you don't have it already, you can get rustup…
- [This Week in Rust 683](https://this-week-in-rust.org/blog/2026/12/23/this-week-in-rust-683/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [Rust 1.101.0](https://github.com/rust-lang/rust/releases/tag/1.101.0)  
  <sub>`rustc-releases` · release · score 95</sub>  
  Language Stabilize the #\[optimize\] attribute, which lets you hint the compiler to optimize an individual function for size or speed, or to reduce optimizations with none (similar to -Copt-level=0). The attribute also applies to closures defined inside the annotated function. Allow unary operand types to be inferred…
- [RUSTSEC-2026-0742: http-types is unmaintained](https://rustsec.org/advisories/RUSTSEC-2026-0742.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `http-types` is unmaintained
- [RUSTSEC-2026-0733: Vulnerability in eventsource-stream](https://rustsec.org/advisories/RUSTSEC-2026-0733.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Panic when a stream starts with a UTF-8 byte order mark
- [RUSTSEC-2026-0734: Vulnerability in rar](https://rustsec.org/advisories/RUSTSEC-2026-0734.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Path traversal in `Archive::extract_all`
- [RUSTSEC-2026-0735: Vulnerability in cggmp24](https://rustsec.org/advisories/RUSTSEC-2026-0735.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Range Zero-Knowledge proof can be skipped during the presignature generation
- [RUSTSEC-2026-0738: Vulnerability in cggmp24](https://rustsec.org/advisories/RUSTSEC-2026-0738.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Ring-Pedersen parameters Zero-Knowledge proof can be forged
- [RUSTSEC-2026-0740: Vulnerability in zbus](https://rustsec.org/advisories/RUSTSEC-2026-0740.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  One message can cut a program off from D-Bus or use up its memory
- [RUSTSEC-2026-0741: Vulnerability in zvariant](https://rustsec.org/advisories/RUSTSEC-2026-0741.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Untrusted data can use up memory or cause a panic

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-30 16:29 UTC
