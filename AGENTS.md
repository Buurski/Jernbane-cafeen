# Jernbanecaféen, Ikast — kundeside (Niels)
Flersides statisk HTML (`index`, `menu`, `om-os`, `takeaway`, `dagens-ret`, `thai-mad-ikast`, `404`) med fælles `jernbane-2026.css` + `jernbane-2026.js`, ingen build. Live https://jernbanecafeen.vercel.app · GitHub `Buurski/Jernbane-cafeen` (default-gren `master`) · Vercel-projekt `jernbanecafeen`. Kundedomænet `jbcafeen.dk` står i `sitemap.xml`, men er ikke live-tjekket.
Kunde: Niels (ejer). Status `lukket-aftalt`; 28/9 ønsker han ét samlet site med lejenkok.dk som underside og lavere månedspris. Intet er aftalt skriftligt, pris/scope afventer Lucas (`KB\wiki\os\niels-samlet-side-og-pris-2026-09-28.md`). Fakturering/priser: kun efter Lucas.
Hårde regler: `C:\Users\Buur\Documents\KnowledgeOS\context\hard-rules.md` (læs først). Router: `C:\Users\Buur\Documents\Websites\AGENTS.md`.

## Opgave | læs | læs IKKE
KB = `C:\Users\Buur\Documents\KnowledgeOS`. Gæt aldrig et faktum; står det ikke her eller i filen, skriv "ved ikke".

| Opgave | læs | læs IKKE |
|---|---|---|
| Tekst/indhold på siden | de relevante `.html`, `KB\wiki\kunder\jernbanecafeen.md`, `KB\context\brand-og-tone.md` | `C:\Users\Buur\_Arkiv`, andre kunders sites |
| Design/CSS | `jernbane-2026.css` (`:root` er sandheden), `KB\wiki\handoff\2026-08-24-jernbanecafeen-lejenkok.md` | `DESIGN-SYSTEM-jernbane.md` (forældet: creme/rav + Lora/Outfit, matcher ikke koden); nye farver/skrifter udenfor tokens |
| SEO | `<head>` på hver side, `sitemap.xml`, `robots.txt`, `llms.txt`, `vercel.json` (301'er; `301-redirects.csv`), kundenoten | generiske SEO-skabeloner uden at tjekke siden |
| Deploy | `C:\Users\Buur\Documents\Websites\AGENTS.md`, `KB\wiki\os\agents-detaljer.md` (afsnit "Deploy-disciplin"), `docs\deploy\ROLLBACK-2026-08-24.md` | `.vercel\` (projekt-id, rør ikke) |
| Kinly-priser, startpris, tilbud | `KB\context\priser.md` (kanon; hjemmeside fra 3.997 kr) | gamle tilbud i wiki; Niels' aftale afviger og er under genforhandling |
| Kundefakta, kontakt, status, log | `KB\wiki\kunder\jernbanecafeen.md` | `C:\Users\Buur\Documents\Kunder\`, `.send_queue\` |
| Adresser (kunder, bl.a. Ikast Autoservice), tværgående fakta (Planuko-wordmark, HQ-gates, modelvalg) | `KB\context\fakta.md` | Lucas' privatadresse må aldrig stå nogen steder |
| Selskab, CVR, adresseregel | `KB\context\selskab.md` | |
| Mails/udgående tekst til kunden | `KB\context\brand-og-tone.md`, `KB\context\forbidden-phrases.md` | |
| Alle repos og sites | `C:\Users\Buur\Documents\REPOS.md`, `C:\Users\Buur\Documents\Websites\SITES.md` | |

## Kommandoer
Ingen `package.json`, ingen build, ingen `verify`-script.
- Dev: `python -m http.server 8080` i repo-roden → http://localhost:8080 (`?noanim` slår animationer fra).
- Deploy: kun Lucas merger til `master`. `vercel deploy --prod` kun efter Lucas' ja.

## Arkitektur (kort)
- Tokens i `jernbane-2026.css :root`: `--forest`, `--linen`, `--copper`, `--brass`, `--ink`, `--display` (Anton), `--body` (Schibsted Grotesk), `--ease`. Afvig aldrig.
- Dagens ret styres af CMS (`data-cms="dagens-ret"`, felterne `dato`/`ret`/`pris`): ret ikke attributterne. Kontaktformularen er preview-only (kundenote 2026-08-24).
- Billeder i `billeder/` (logo lys/creme, `2026/`), rollback/checkpoint-noter i `docs\deploy\`, sæsonskabeloner (SVG 1080x1080) i `social\`.
- `.claude/settings.local.json` er TRACKED og dirty (git-tilladelser + vault-læseadgang, 10/10): commit ikke; afgør med Lucas om den skal untrackes. Untracked: `billeder/nudler.jpg`, `billeder/rapheephon.jpg`.

## Regler
1. Aldrig `master` uden Lucas: ny gren + Vercel-preview, Lucas merger. Samler ændringer; maks 2-3 prod-deploys/dag; `[skip vercel]` ved docs.
2. "Done" = live-check: åbn preview/prod og print HTTP-status eller screenshot; ikke kun "ser rigtigt ud i koden".
3. Udgående (mails, fakturaer, opslag til Niels) er KLADDER; Lucas sender selv. Intet sendes, ingen konti, køb eller DNS. Niels' revisor bruges aldrig som argument over for ham.
4. Dansk. Ingen AI-slop (ingen gradient-blobs, emoji-ikoner, fyldtekst). Ingen påstande om menu, priser eller åbningstider som Niels ikke har godkendt.
5. Én kode-agent pr. worktree; commit med eksplicit `git add <sti>`, aldrig `git commit -a`; ingen stash/reset/clean.
