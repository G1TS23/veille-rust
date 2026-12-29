# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 29 décembre 2026

- [Announcing Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)  
  <sub>`rust-blog` · officiel · score 100</sub>  
  The Rust team is happy to announce a new version of Rust, 1.101.0. Rust is a programming language empowering everyone to build reliable and efficient software. If you have a previous version of Rust installed via rustup, you can get 1.101.0 with: $ rustup update stable If you don't have it already, you can get rustup…
- [This Week in Rust 683](https://this-week-in-rust.org/blog/2026/12/23/this-week-in-rust-683/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [Rust 1.101.0](https://github.com/rust-lang/rust/releases/tag/1.101.0)  
  <sub>`rustc-releases` · release · score 95</sub>  
  Language Stabilize the #\[optimize\] attribute, which lets you hint the compiler to optimize an individual function for size or speed, or to reduce optimizations with none (similar to -Copt-level=0). The attribute also applies to closures defined inside the annotated function. Allow unary operand types to be inferred…
- [RUSTSEC-2026-0730: Vulnerability in tiny_http](https://rustsec.org/advisories/RUSTSEC-2026-0730.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  HTTP request smuggling because the value of `Transfer-Encoding` is ignored
- [RUSTSEC-2026-0729: Vulnerability in tiny_http](https://rustsec.org/advisories/RUSTSEC-2026-0729.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  HTTP header injection because CR and LF are accepted in header values
- [RUSTSEC-2026-0731: Unsoundness in libgit2-sys](https://rustsec.org/advisories/RUSTSEC-2026-0731.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Heap buffer over-read in `git_submodule_lookup` for a name made only of `/`
- [RUSTSEC-2026-0726: Vulnerability in wsts](https://rustsec.org/advisories/RUSTSEC-2026-0726.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Coordinators accept DKG commitments for parties the sender does not own
- [RUSTSEC-2026-0727: Vulnerability in wsts](https://rustsec.org/advisories/RUSTSEC-2026-0727.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  FIRE coordinator can report a different key than the one its signers hold
- [RUSTSEC-2026-0728: Vulnerability in zlink](https://rustsec.org/advisories/RUSTSEC-2026-0728.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Clients can stop a Varlink service, or keep its other clients waiting
- [RUSTSEC-2026-0722: Unsoundness in iceoryx2-bb-container](https://rustsec.org/advisories/RUSTSEC-2026-0722.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Integer overflow allows an out-of-bounds copy in `String::remove_range`

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-29 15:06 UTC
