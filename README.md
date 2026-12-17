# 🦀 Veille Rust

Veille automatisée sur l'écosystème Rust : 13 sources agrégées chaque jour par un collecteur écrit en Rust, tournant sur GitHub Actions.

**[→ Consulter le site](https://g1ts23.github.io/veille-rust/)** · [flux RSS](https://g1ts23.github.io/veille-rust/atom.xml) · [archives](content/digests/) · [mes notes](notes/)

---

## Top de la semaine — 17 décembre 2026

- [This Week in Rust 682](https://this-week-in-rust.org/blog/2026/12/16/this-week-in-rust-682/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [This Week in Rust 681](https://this-week-in-rust.org/blog/2026/12/09/this-week-in-rust-681/)  
  <sub>`twir` · newsletter, must-read · score 100</sub>  
  Hello and welcome to another issue of This Week in Rust! Rust is a programming language empowering everyone to build reliable and efficient software. This is a weekly summary of its progress and community. Want something mentioned? Tag us at @thisweekinrust.bsky.social on Bluesky or @ThisWeekinRust on mastodon.social,…
- [RUSTSEC-2026-0667: Vulnerability in lettre](https://rustsec.org/advisories/RUSTSEC-2026-0667.html)  
  <sub>`rustsec` · securite · score 94</sub>  
  Predictable MIME boundaries on `wasm32-unknown-unknown` allow MIME part injection
- [RUSTSEC-2026-0683: crate-seal contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0683.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `crate-seal` was removed from crates.io for malicious code
- [RUSTSEC-2026-0685: Unsoundness in i_triangle](https://rustsec.org/advisories/RUSTSEC-2026-0685.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `IntTriangle::set_neighbor` and `remove_neighbor` may write out of bounds
- [RUSTSEC-2026-0684: warm-cache contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0684.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `warm-cache` was removed from crates.io for malicious code
- [RUSTSEC-2026-0682: Vulnerability in fips204](https://rustsec.org/advisories/RUSTSEC-2026-0682.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Possible 32-bit overflow in ML-DSA verification; no triggering input known
- [RUSTSEC-2026-0673: Vulnerability in slack-morphism](https://rustsec.org/advisories/RUSTSEC-2026-0673.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  Signature verification errors disclose the valid request HMAC
- [RUSTSEC-2026-0677: bsr58 contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0677.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `bsr58` was removed from crates.io for malicious code
- [RUSTSEC-2026-0678: hesk contained malicious code](https://rustsec.org/advisories/RUSTSEC-2026-0678.html)  
  <sub>`rustsec` · securite · score 90</sub>  
  `hesk` was removed from crates.io for malicious code

---

## Fonctionnement

- `sources.toml` — la liste des sources et le scoring. **C'est le fichier à faire vivre.**
- [`SETUP.md`](SETUP.md) — installation, ajout d'une source, réglage du bruit, pièges connus.
- `collector/` — le collecteur (Rust) : fetch, dédup, scoring, rendu.
- `data/seen.jsonl` — index de dédup. `data/items/` — archive brute par mois.
- `content/digests/` — un digest par jour, publié via Zola sur GitHub Pages.
- `notes/` — les notes écrites à la main. C'est ce qui distingue ce repo d'un lecteur RSS.

Collecte quotidienne à 06:17 et 08:43 UTC · dernière trouvaille 2026-12-17 13:14 UTC
