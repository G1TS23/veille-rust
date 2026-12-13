# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 13 décembre 2026

- [This Week in Rust 681](https://this-week-in-rust.org/blog/2026/12/09/this-week-in-rust-681/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0656: Vulnerability in starship](https://rustsec.org/advisories/RUSTSEC-2026-0656.html)  
  <sub>`rustsec` · securite · score 95</sub>  
  Starship Rust module can execute a compiler path controlled by a project
- [RUSTSEC-2026-0667: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0667.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Predictable MIME boundaries on `wasm32-unknown-unknown` allow MIME part injection
- [RUSTSEC-2026-0672: Vulnerability in oxml](https://rustsec.org/advisories/RUSTSEC-2026-0672.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Denial of service through DTD entity references
- [RUSTSEC-2026-0663: Vulnerability in gotatun](https://rustsec.org/advisories/RUSTSEC-2026-0663.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  gotatun: oversized UDP datagram stops inbound processing on Windows
- [RUSTSEC-2026-0664: Vulnerability in ark-crypto-primitives](https://rustsec.org/advisories/RUSTSEC-2026-0664.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `MultiPath::verify` accepts Merkle multi-proofs in which only the first opening is valid
- [RUSTSEC-2026-0666: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0666.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Quadratic conversion of line endings allows denial of service
- [RUSTSEC-2026-0668: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0668.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  CR and LF in custom header names allow header injection
- [RUSTSEC-2026-0665: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0665.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Path traversal in `FileTransport::read` allows reading emails outside of its directory
- [RUSTSEC-2026-0669: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0669.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Line breaks in SMTP command arguments allow SMTP command injection

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-13 21:45 UTC
