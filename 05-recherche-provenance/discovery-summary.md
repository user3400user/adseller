# Discovery-Summary — Lead-Akquise DACH (Käufer-Perspektive)

**Datum:** 2026-06-01 · **Layer:** 1 (Discovery, breit+flach) · **Status:** fertig → **wartet auf User-Triage**
**Frage:** Wie gewinnen die potenziellen Lead-Käufer im DACH-Raum (Solar-/Speicher-Installateure & PV-Versicherer/-Makler) heute ihre Leads/Neukunden, mit welchem System (oder ohne), und wo sind die belegbaren Schmerzpunkte? (Zweck: Gesprächs-Hebel für Validierungs-Anrufe.)

## Tool-Lage (wichtig)
**Alle 4 Such-MCP-Server weiterhin tot** (Tavily HTTP 400 · Exa fetch-failed · Brave fetch-failed · Firecrawl 404 — identisch zum 2026-05-27-Run). Discovery lief daher auf **WebSearch (8/8 Cap ausgeschöpft)** + **WebFetch (5 Calls, 4 ok / 1 Redirect-Loop)**. Deutschsprachige Queries lieferten trotz „US-only"-WebSearch sehr gute .de-Treffer.
**Caps nach Discovery:** WebSearch 8/8 (voll) · WebFetch 5/10 · Tavily/Exa/Brave/Firecrawl 0 nutzbar.

## Quellen-Inventar
**33 katalogisierte Quellen** in `discovery.jsonl` (S-001…S-033), davon **4 per WebFetch tiefer angelesen** (S-001 andreas-may, S-002 landacquisition, S-003 leadscraper, S-004 telefonakquise-agentur). Restliche Treffer als Inventar mit vorläufiger Relevanz.

---

## Cluster-Befunde (vorläufig, noch nicht tief-verifiziert)

### K1 — Lead-Portale & Marktplätze DACH  → SIGNAL STARK
- **Preisspanne pro Lead:** ~**20–200 €**. Shared/Multi-Lead **25–75 €**, exklusiv + telefonisch vorqualifiziert **120–200 €** (S-001, S-003, S-005).
- **Anbieterlandschaft:** Wattfox (volumenstärkster), DAA/TapTapHome (günstig), Aroundhome/Vergleichsportale; dazu viele Marketing-Agenturen & Lead-Shops (S-006, S-011).
- **Mehrfachverkauf bestätigt:** Portal-Lead geht typ. an **3–8 Solarfirmen** gleichzeitig → **validiert das „6–8×"-Argument des Users** (S-001).
- **Qualitäts-/Frische-Benchmark:** „gut" = max **24–48 h** alt, exklusiv oder max 2–3 Betriebe, vorqualifiziert (S-001, S-006).
- **Conversion-Schmerz:** Shared-Leads nur **3–8 % Abschluss**; eigener Kanal 15–25 % bei 45–88 €/Lead (S-001).

### K2 — Akquise-Realität & Digitalisierungsgrad  → SIGNAL MITTEL-STARK
- **Genutzte Kanäle:** Empfehlungsmarketing (gilt als wirkungsvollste Form), lokales Netzwerk/Partner-Gewerke, Google/Social Ads, Lead-Kauf, lokales SEO, lokale Sichtbarkeit (S-013).
- **„Kein System"-Indizien:** Outbound-Callcenter (comcare360, S-014) und „planbare Aufträge"-Agenturen (leadsharks, S-015) verkaufen genau das, was vielen Betrieben fehlt = systematische/planbare Akquise.
- **Digitalisierungs-Reifegrad (Bitkom 2025, S-017):** Handwerk benotet sich mit **3,0**; 85 % ≥1 digitaler Service; 62 % WhatsApp; Hürden Datenschutz 96 %, Investkosten 69 %. → eher reaktiv, CRM-Durchdringung lückenhaft.

### K3 — Gewerbespeicher-Markt & Kundengewinnung (Käufertyp A)  → SIGNAL STARK
- **Käufer-Kandidaten:** pv-magazine-Marktübersicht **80 Anbieter / 500+ Produkte ≥30 kWh** (Hersteller, Systemintegratoren, EPCs — S-020).
- **Markt-Asymmetrie = Kern-Logik:** Speicher **+67 % YoY** in Q1/2026 (>2 GWh), während PV-Zubau fällt (S-030) → Speicher-Anbieter sind hungrig + haben Budget; PV-ohne-Speicher = warmer **Nachrüst**-Markt.
- **Aber:** Gewerbe-Segment laut Branchentitel „zurückhaltend" (S-021, WebFetch scheiterte → Layer-3-Nachhol).

### K4 — PV-Versicherung: Vertrieb & Timing (Käufertyp B)  → SIGNAL SCHWACH (Lücke)
- **Käufer-Kandidaten reichlich:** Direktversicherer (Allianz, ERGO, Württembergische, Nürnberger, Baloise, INTER) + Makler (MFG, Funk, impuls, rosa) — S-023…S-025.
- **ABER:** *Wie* diese neue PV-Policen akquirieren und welche Rolle der Anmelde-Zeitpunkt spielt, ist aus den Treffern **nicht belegt**. Klare Recherche-Lücke.

### K5 — MaStR / Adresshandel als Lead-Quelle (Wettbewerbs-Check)  → SIGNAL: NISCHE WIRKT FREI
- **MaStR-Datenlücke bestätigt:** Daten öffentlich/filterbar, aber **keine Betreiber-Kontaktdaten & kein genauer Standort** publiziert (Verbraucherzentrale, S-026) → validiert den Anreicherungs-Schritt des Users.
- **Kein gefundener Anbieter nutzt MaStR-Neuanmeldungen** als Lead-Quelle: leadscraper trotz Namens nicht (S-003), landacquisition via Inbound-Netzwerk (S-002). → **MaStR-basierte Frisch-Leads ohne Speicher wirken als unbesetzte Nische** (mit Vorbehalt: gezielte Suche nach Daten-Brokern steht noch aus).

### K6 — Markt-Kontext 2025/26  → SIGNAL STARK (bester Hebel)
- **Q1/2026: PV-Zubau −6 % YoY; Wohn <30 kWp −21 %; GEWERBEDACH >30 kWp −33 %; schwächster Jahresstart seit 4 Jahren** (S-028, S-029). >23.000 Anbieter, steigende Akquisekosten, Konsolidierungsdruck.
- Gleichzeitig **Speicher +67 %** (S-030). → Erzählbogen für Anrufe: „Neugeschäft bricht ein, Akquise wird teurer — aber genau die frisch angemeldeten Anlagen sind euer wärmster Anschluss."

### K7 — Wildcards / weitere Käufertypen  → offen
- Bislang nur A (Speicher) + B (Versicherung) belegt. Wartung/O&M, Reinigung, Direktvermarktung, Energiemanagement/HEMS als mögliche weitere Käufer **noch nicht gesucht**.

---

## Top-5 Quellen (nach vorläufiger Relevanz)
1. **S-001 andreas-may.com** — liefert die kompletten Schmerzpunkt-Zahlen (3–8× verkauft, 3–8 % Conversion, 25–200 €, 24–48 h, Exklusivität selten). *Der Hebel in einer Quelle.*
2. **S-002 landacquisition.com** — nächster bekannter **Wettbewerber** (Gewerbedach ≥200 kWp), aber via Inbound statt MaStR → zeigt Bedarf + Differenzierung.
3. **S-028 geb-info / S-029 solarserver** — harte Markt-Rückgangszahlen (Gewerbedach −33 %) = stärkster Gesprächs-Aufhänger.
4. **S-030 photovoltaik.sh** — Speicher +67 % vs. PV-Abschwung = Kern-Logik des Nachrüst-Leads (Käufertyp A).
5. **S-026 Verbraucherzentrale (MaStR)** — beweist die Daten-/Kontaktlücke, die das Geschäft schließt.

## Konkrete Lücken (für Layer 3 / ggf. Nachsuche)
1. **K4 PV-Versicherung-Akquise** — *die* unbeantwortete Frage: Woher bekommen Makler/Versicherer heute neue PV-Policen, und nutzen sie das Anmelde-Timing? (Hat eigenen Käufertyp-B-Hebel.)
2. **K5 Daten-Broker / Adresshandel gezielt** — explizite Suche nach Anbietern, die MaStR-/Anlagenregister-Adressen verkaufen (Schober, AZ Direct, „Anlagenbetreiber-Adressen kaufen"), um die „Nische frei"-These zu härten.
3. **K2 echte Installateur-Stimmen** — Foren-Originalzitate (photovoltaikforum.com) zu Lead-Frust statt nur Agentur-Blogs (die ein Verkaufsinteresse haben → Bias-Vorbehalt).
4. **K3 Gewerbespeicher-Vertrieb konkret** — S-021 (Redirect-Loop) nachholen + wie Speicheranbieter aktiv Gewerbe-PV-Besitzer ansprechen.
5. **AT/CH** — bisher faktisch nur DE-Quellen; DACH-Breite fehlt.

## Methoden-Vorbehalt
Viele K1/K2-Treffer sind **Anbieter-/Agentur-Blogs** mit Eigeninteresse (sie verkaufen Leads/Marketing). Zahlen wie „3–8× verkauft" oder „3–8 % Conversion" sind als **[single-source, interessengeleitet]** zu behandeln, bis in Layer 3 gegengeprüft (Foren / neutrale Branchenquellen).

## Stop-Condition erreicht
`discovery.jsonl` (33) + diese Summary mit Clustern + Top-5 + Lücken liegen vor. **→ STOP. Bitte triagieren** ([HIGH]/[MED]/[SKIP] pro Quelle oder pro Cluster), dann starte ich Layer 3 (`/recherche-tief`).
