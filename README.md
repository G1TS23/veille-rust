# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 1 janvier 2027

- [This Week in Rust 684](https://this-week-in-rust.org/blog/2026/12/30/this-week-in-rust-684/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0751: Vulnerability in zgvariant](https://rustsec.org/advisories/RUSTSEC-2026-0751.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Untrusted data can use up memory, overflow the stack or cause a panic
- [RUSTSEC-2026-0754: Vulnerability in asar](https://rustsec.org/advisories/RUSTSEC-2026-0754.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Links in crafted archives can lead outside the destination folder
- [RUSTSEC-2026-0753: Vulnerability in asar](https://rustsec.org/advisories/RUSTSEC-2026-0753.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Crafted archives can write and read files outside the intended folder
- [RUSTSEC-2026-0755: Vulnerability in asar](https://rustsec.org/advisories/RUSTSEC-2026-0755.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Crafted archives can crash the program or use up all memory
- [RUSTSEC-2026-0752: Vulnerability in zbus](https://rustsec.org/advisories/RUSTSEC-2026-0752.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  A deadlock can stop a D-Bus service from answering calls
- [RUSTSEC-2026-0758: Unsoundness in rootcause](https://rustsec.org/advisories/RUSTSEC-2026-0758.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Data race in `Report::try_into_mutable`
- [RUSTSEC-2026-0757: Unsoundness in rootcause](https://rustsec.org/advisories/RUSTSEC-2026-0757.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Covariant report and attachment types allow type confusion
- [RUSTSEC-2026-0756: Vulnerability in ammonia](https://rustsec.org/advisories/RUSTSEC-2026-0756.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Panic via deeply nested CSS in the `style` attribute
- [RUSTSEC-2026-0747: Vulnerability in fulgur](https://rustsec.org/advisories/RUSTSEC-2026-0747.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Named strings could exhaust memory during rendering

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2027-01-01 16:54 UTC
