# Learn AR with SPECS (Round 3) — Brief för `specs-crate-digger`

> **Idé:** **Crate Digger AR** — ett hands-free AR-glasögon-filter för loppisar & skivbutiker som låter dig bläddra i en back LP-skivor med båda händerna fria, håller synfältet rent för vanliga skivor, och ger en tydlig visuell (och subtil ljud-) notis när en värdefull skiva eller wantlist-träff dyker upp – skalbart till Pokémonkort och andra samlarobjekt.
> **Arbetsflöde:** Skapa Lens Studio SPECS-projekt (`.esproj`) → installera CLAD → kör Devpost Learn-skillen `plan-lens` (som intervjuar dig och skriver `devpost/design-brief.md`) → bygg & testa med CLAD + LEAF-tester i Lens Studio-previewn.

---

## 1. Hackathon-fakta & viktiga datum

- **Hackathon-sida:** https://learn-specs.devpost.com
- **Resurser / Quick Start:** https://learn-specs.devpost.com/resources
- **Skill pack (redan förinstallerat lokalt i `.agents/skills/plan-lens/`):** https://github.com/challengepost/learn-specs
- **CLAD setup-guide (Snap):** https://developers.specs.com/docs/clad
- **Live feedback-session ("Before It Ships"):** **Fredag 8 jan 2027 kl. 17:00 CET** (11 AM ET) — https://luma.com/74kcjzqo
- **Deadline (Round 3):** **Måndag 25 jan 2027 kl. 23:00 CET** (2:00 PM PST)
- **Bedömning:** 26 jan – 2 feb 2027 · **Vinnare:** ca 4 feb 2027
- **Priser:** 2 500 USD totalt (**1:a 1 250 USD**, **2:a 750 USD**, **3:a 500 USD**) + Devpost Learn badges.
- **Krav:** Nytt projekt skapat för denna runda. Inga fysiska glasögon krävs — allt byggs och testas i **Lens Studios laptop-preview**.

### Inlämningskrav
1. **Publikt GitHub-repo** som innehåller hela Lens Studio-projektmappen **inklusive `devpost/`** (t.ex. `devpost/design-brief.md` och planeringsdokument).
2. **Publik YouTube-demovideo under 3 minuter** inspelad från Lens Studio-previewn.
3. **Projektbeskrivning** på Devpost.

### Bedömningskriterier
- **Design:** Helhetskänsla och glasögon-anpassad UX (reagerar på vad du tittar på, förankrat i verklig skala i rummet, händer/ögon fria — *inte* en svävande webbsida).
- **Innovation / Idé:** Originalitet och varför upplevelsen är mycket bättre i AR-glasögon än på mobil/desktop.

---

## 2. Viktig setup-ordning (för att `plan-lens` och CLAD ska funka!)

`plan-lens` kontrollerar att det finns en **`.esproj`-fil** och **`.mcp.json`** i projektmappen innan intervjun drar igång (det är där Lens Studio MCP-verktygen laddas):

1. **Öppna Lens Studio** → välj **SPECS** → **Base Template** → **File > Save As**.
   - *Tips:* Lens Studio vill gärna spara i en egen ny mapp. Om den inte vill spara direkt i den här mappen, spara bredvid (t.ex. `specs-crate-digger-lens`) och flytta in `SPECS_BRIEF.md` + `.agents/` dit (eller döp om mappen), och initiera sen Git + skapa publika GitHub-repot (`gh repo create`) därifrån.
2. **Installera CLAD** enligt Snaps guide för din valda agent: https://developers.specs.com/docs/clad
3. **Skill pack:** `.agents/skills/plan-lens/` finns redan förinstallerat här för Antigravity. Om du kör i Claude Code / Codex / Cursor eller i en ny Lens Studio-mapp, kör bara:
   ```bash
   npx skills add challengepost/learn-specs --all -y
   ```
4. **Håll Lens Studio öppet**, öppna mappen i din coding agent och skriv **`plan-lens`** (~20–30 min intervju → skapar `devpost/design-brief.md`).
5. **Starta en ny chatt efter `plan-lens`** och bygg linsen från `devpost/design-brief.md` (eller bryt först ner `design-brief.md` i vertical slices/issues med `/to-tickets` om du vill jobba strukturerat i steg).

---

## 3. Idéfrö att ta med in i `plan-lens`

- **Scenario:** Du står på loppis / skivmässa / skivbutik med båda händerna i en LP-back.
- **Kärnupplevelse:**
  - Bläddra snabbt förbi vanliga lågvärdesskivor → synfältet förblir rent och lugnt.
  - När en värdefull pressning (över t.ex. ditt valda pris-tröskelvärde eller på wantlist) dyker upp → tydlig, diskret markering direkt på skivan + värde-indikation och subtil ljudsignal.
  - En enkel interaktion (t.ex. pinch) visar snabbinfo (artist, pressning, uppskattat marknadsvärde) och låter dig spara fyndet.
- **Data / API-vision:** Discogs API för vinylpriser (med lokal sample-data/fallback i Lens Studio-previewn så demon alltid fungerar stabilt!).
- **Framtidsvision (för pitchen):** Samma interaktionsmönster skalar till Pokémonkort, serietidningar, samlarböcker och second hand-fynd.
