# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 31 décembre 2026

- [This Week in Rust 684](https://this-week-in-rust.org/blog/2026/12/30/this-week-in-rust-684/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0747: Vulnerability in fulgur](https://rustsec.org/advisories/RUSTSEC-2026-0747.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Named strings could exhaust memory during rendering
- [RUSTSEC-2026-0748: Vulnerability in falcon-rust](https://rustsec.org/advisories/RUSTSEC-2026-0748.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  The Gaussian sampler used insufficient precision
- [RUSTSEC-2026-0750: Vulnerability in snark-verifier](https://rustsec.org/advisories/RUSTSEC-2026-0750.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  The aggregation circuit mishandled identity proof points
- [RUSTSEC-2026-0749: Vulnerability in snark-verifier](https://rustsec.org/advisories/RUSTSEC-2026-0749.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  The EVM verifier accepted noncanonical accumulator limbs
- [RUSTSEC-2026-0744: Vulnerability in risc0-groth16](https://rustsec.org/advisories/RUSTSEC-2026-0744.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Field elements read from the STARK proof not range-checked in the Groth16 wrapper circuit
- [RUSTSEC-2026-0745: Vulnerability in risc0-circuit-recursion](https://rustsec.org/advisories/RUSTSEC-2026-0745.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Unconstrained result address in recursion VM operations allows forged receipts
- [RUSTSEC-2026-0746: Vulnerability in risc0-circuit-rv32im](https://rustsec.org/advisories/RUSTSEC-2026-0746.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Paging index not tied to the paging mode allows forged receipts
- [RUSTSEC-2026-0743: Vulnerability in risc0-zkvm](https://rustsec.org/advisories/RUSTSEC-2026-0743.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Forged receipts through three under-constrained circuits
- [RUSTSEC-2026-0742: http-types is unmaintained](https://rustsec.org/advisories/RUSTSEC-2026-0742.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `http-types` is unmaintained

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-31 16:43 UTC
