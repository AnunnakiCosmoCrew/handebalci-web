# handebalci-web

Av. Hande Balcı'nın kişisel avukatlık sitesi. Tek sayfa, TR (`/`) + EN (`/en/`),
saf HTML/CSS, GitHub Pages. Hedef adres `handebalci.av.tr` (bağlama adımları README'de).

## Hard rules

- **Sıfır client-side JS, harici istek yok.** Font, analytics, CDN, çerez, izleme yok.
  Dil anahtarı iki statik sayfa arasındaki linktir.
- **Tüm linkler göreli.** Site hem `github.io/handebalci-web/` alt path'inde hem custom
  domain kökünde çalışmalı — asla `/` ile başlayan mutlak path yazma.
- **Reklam yasağına uygunluk.** İçerik TBB meslek kurallarına uygun, bilgilendirme
  amaçlı kalmalı; "en iyi", "kazandırır" gibi reklam/övgü dili kullanma. Footer'daki
  bilgilendirme notunu kaldırma.
- **İki dil senkron.** `index.html`'de yapılan her içerik değişikliği `en/index.html`'e
  de yansıtılmalı (ve tersi).
- **CNAME dosyasını alan adı tescil edilmeden ekleme** — Pages'i ölü domaine yönlendirir.

## Placeholder listesi

Gerçek bilgi geldikçe `[KÖŞELİ PARANTEZ]` içindekiler değiştirilecek (iki dilde birden):

| Placeholder | Neresi |
|---|---|
| `[TAGLINE]` | Hero alt başlığı |
| `[ÜNİVERSİTE]` / `[UNIVERSITY]` | Hakkında |
| `[BARO]` / `[BAR]` | Hakkında |
| `[ŞEHİR]` / `[CITY]` | Hakkında, meta description |
| `[DENEYİM]` / `[EXPERIENCE]` | Hakkında 1. paragraf |
| `[İKİNCİ PARAGRAF]` / `[SECOND PARAGRAPH]` | Hakkında 2. paragraf |
| `[+90 5XX XXX XX XX]` | İletişim telefonu (`tel:` href'i de güncellenmeli) |
| `[OFİS ADRESİ]` / `[OFFICE ADDRESS]` | İletişim adresi |
| Çalışma alanları kartları | 6 alan varsayılan/geçici — Hande Balcı'nın gerçek alanlarıyla doğrulanacak |

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed
at the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This is a plain HTML/CSS site on GitHub Pages with no build and
no live server, so several factors say what holds instead.

1. **Codebase:** this repository is the one codebase of the site, and GitHub Pages publishes it
   from the root of `main`. Code from another repository is moved here, never copied by hand.
2. **Dependencies:** not a build here: plain HTML and CSS with no packages, fonts or CDN (Hard
   rules); the CI check needs only Python 3 on the runner.
3. **Config:** the site needs no settings or secrets; the custom domain will be the `CNAME` file
   and the Pages setting (`README.md`), never a file on one machine (above).
4. **Backing services:** not a server here: the site makes no external request (Hard rules).
5. **Build, release, run:** a merge to `main` is the release, and GitHub Pages serves exactly that
   commit (above). Nothing is changed by hand on the live site.
6. **Processes:** not a server here: the site is static files and keeps no state.
7. **Port binding:** not a server here: GitHub Pages serves the files.
8. **Concurrency:** not a server here: GitHub Pages carries the load.
9. **Disposability:** not a server here: any deploy can be replaced by the next commit on `main`.
10. **Dev/prod parity:** a local look opens the same files that Pages serves; all links are
    relative so the site works under both addresses (Hard rules, above).
11. **Logs:** not a server here: the site writes no logs and runs no analytics (Hard rules).
12. **Admin processes:** one-off and repeated tasks (the brand and claim check in `ci.yml`, the
    domain steps in `README.md`) run from this repository through CI or written steps, never by
    hand from memory.

## Conventions

- Stil tek dosyada: `assets/style.css`. Renk/tipografi token'ları `:root`'ta.
- Trunk-based; her değişiklik dal + PR ile gelir (`feature/N-slug`, squash merge). `main`'e doğrudan push'u `main-protection` ruleset'i sunucu tarafında, `git-guard.py` (Claude Code managed settings, özel `emirers` deposu) yerelde reddeder; ayrıntı `emirers/README.md`.
