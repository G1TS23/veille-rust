# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 11 décembre 2026

- [RUSTSEC-2026-0644: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0644.html)  
  <sub>`rustsec` · securite · score 102</sub>  
  Guest-triggered host abort from component-model async internal errors
- [RUSTSEC-2026-0645: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0645.html)  
  <sub>`rustsec` · securite · score 102</sub>  
  Dangling TLS store pointer when unknown async import stub drops a resource
- [This Week in Rust 681](https://this-week-in-rust.org/blog/2026/12/09/this-week-in-rust-681/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0656: Vulnerability in starship](https://rustsec.org/advisories/RUSTSEC-2026-0656.html)  
  <sub>`rustsec` · securite · score 95</sub>  
  Starship Rust module can execute a compiler path controlled by a project
- [RUSTSEC-2026-0667: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0667.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Predictable MIME boundaries on `wasm32-unknown-unknown` allow MIME part injection
- [RUSTSEC-2026-0629: Vulnerability in wasmtime-wasi-http](https://rustsec.org/advisories/RUSTSEC-2026-0629.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  wasi-http p2: body writes past Content-Length fail but are still sent
- [RUSTSEC-2026-0630: Vulnerability in wasmtime-wasi-http](https://rustsec.org/advisories/RUSTSEC-2026-0630.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  wasi-http p3: guest can overflow host stack via nested BodyWithPrefix
- [RUSTSEC-2026-0632: Vulnerability in wasmtime-wasi-http](https://rustsec.org/advisories/RUSTSEC-2026-0632.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  wasi-http p3: guest body shorter than content-length can end without error
- [RUSTSEC-2026-0631: Vulnerability in wasmtime-wasi-http](https://rustsec.org/advisories/RUSTSEC-2026-0631.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  wasmtime-wasi-http: Guest setting many header names can result in host panic in hyper
- [RUSTSEC-2026-0647: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0647.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Panic from reusing subtask id from canceled task

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-11 01:58 UTC
