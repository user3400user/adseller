# Discovery-Plan (Layer 6) — Neue Datenquellen zur Angebots-Erweiterung

**Datum:** 2026-06-03 · **Status:** PLAN (noch nicht ausgeführt — wartet auf Freigabe/Triage)
**Frage:** Welche **neuen, konkreten Datenquellen** (öffentliche Register, Open-Data-Feeds, scrapebare Signale, kommerzielle Datensätze/APIs) im DACH-Raum würden unser Angebot **stark erweitern** — als (a) neues Trigger-Signal → neues Lead-Produkt/Käufertyp, oder (b) bessere Anreicherung → wertvollerer Lead? Und je Quelle: **Zugang · Frische · Schlüsselfelder · welcher Käufer wird freigeschaltet · Wettbewerb.**
**Out-of-Scope (bewusst):** Rechts-/DSGVO-/UWG-Prüfung (vom User ausgeklammert) — wird je Quelle nur als **Flag** vermerkt, nicht gelöst.

## Denk-Rahmen (3 Erweiterungs-Hebel)
- **L-A · Neue TRIGGER** → neues Signal „Betrieb hat gerade X getan → braucht jetzt Y" → neues Lead-Produkt + neuer Käufer.
- **L-B · Bessere ANREICHERUNG** → mehr Wert/Qualifizierung pro bestehendem Lead (Entscheider, Telefon, Größe, Bonität, Verbrauchs-Proxy).
- **L-C · BUY-vs-BUILD** → fertige Daten-Produkte/APIs & Trigger-Daten-Wettbewerber (Abkürzung + Wettbewerbs-Check).

## Bewertungsraster (wird je Quelle ausgefüllt)
`Quelle | Zugang (offen-Download/API/Scrape/kostenpflichtig/nicht-öffentlich) | Frische (realtime/wöchtl/monatl/statisch) | Trigger-Stärke | Schlüsselfelder (Adresse/Größe/Kontakt?) | schaltet Käufertyp frei | Wettbewerb (macht's schon wer?) | Recht-Flag`

---

## Cluster & Hypothesen (Kandidaten-Quellen)

### D1 — MaStR-interne NEUE Signale (gleiche Quelle, neue Produkte) — *höchster ROI, kein neues Sourcing*
- **Post-EEG / Ü20-Anlagen** (Inbetriebnahme vor >20 J, aus MaStR-Inbetriebnahmedatum ableitbar): Förderung läuft aus → Betreiber **muss** handeln. Schaltet frei: **Direktvermarkter, Repowering, Speicher-Nachrüstung, neue Stromtarife**. Sehr heißes Pflicht-Signal.
- **Speicher-Neuanmeldungen** (Spiegelbild des heutigen Produkts): frisch angemeldeter Speicher → Schaltet frei: **VPP/Aggregatoren & dynamische Tarife** (Tibber, Octopus, 1Komma5°, sonnen VPP, Enpal), **EMS/HEMS-Anbieter, Direktvermarkter**.
- **Andere Erzeuger:** BHKW/KWK, Notstrom, Wind, Biogas, Wärmepumpe (sofern meldepflichtig) → Wartung/O&M, Direktvermarktung, Repowering.
- **Erweiterungen/Änderungen** bestehender Anlagen.

### D2 — Weitere öffentliche (Energie-)Register
- **Bundesnetzagentur Ladesäulenregister** (öffentliche Ladepunkte, Download) + **meldepflichtige Wallboxen/§14a-Verbraucher** → Schaltet frei: **E-Mobility-Services, Stromtarife, Wartung, Lastmanagement**.
- **netztransparenz.de — EEG-Bewegungsdaten / Anlagenstammdaten der ÜNB** (anlagenscharf, historische Lead-Quelle vor MaStR) → Quervalidierung + zusätzliche Felder.

### D3 — Bau & Immobilie (frühestes Signal in der Kette)
- **Bauanträge / Baugenehmigungen** (Open-Data der Länder/Kommunen, fragmentiert) → Schaltet frei: **PV, Wärmepumpe, Handwerk, Bau-/Gebäudeversicherung, Finanzierung** — Trigger *vor* der Anlage.
- **govdata.de / mCLOUD / Landes-Bauportale** als Aggregatoren prüfen.

### D4 — Unternehmens-Trigger
- **Gewerbeanmeldungen** (neue Betriebe; teils öffentlich/als Adresslisten gehandelt) → Schaltet frei: **Versicherung, Bank/Leasing, Software/Telco, Energie**.
- **Handelsregister / Bundesanzeiger** Neugründungen & Änderungen (Northdata-fähig).
- **Insolvenzbekanntmachungen.de** → Schaltet frei: **Restrukturierungs-/Asset-Käufer, Wettbewerber-Übernahme**.

### D5 — Förder-/Programm-Daten
- **BAFA / KfW** Förderlisten (Wärmepumpe, Sanierung, Ladeinfrastruktur): Empfänger-Transparenz prüfen (öffentlich? Aggregierbar?).
- **Subventions-/Transparenz-Datenbanken** (EU/Bund).

### D6 — ANREICHERUNGS-Layer (Wert pro Lead ↑)
- **North Data / Unternehmensregister / Bundesanzeiger** → Geschäftsführer, Größe, Bilanz.
- **Creditreform / D&B (Bisnode)** → Bonität (wichtig: Speicher = große Investition).
- **Google Places / OSM / Branchenbücher (wlw, 11880)** → Kategorie, Telefon, Öffnungszeiten.
- **LinkedIn / Xing** → Entscheider (Geschäftsführer, Energie-/Facility-Manager).
- **Verbrauchs-Proxy** aus kWp + Branche + Mitarbeiterzahl → Speicher-Qualifizierung.

### D7 — Fertige Daten-Produkte / APIs & Trigger-Wettbewerber (Buy-vs-Build)
- **Sales-Intelligence / Trigger-Daten:** Dealfront (Echobot+Leadfeeder), Implisense, Schober, D&B. → Wer verkauft bereits „Signale"? Partner oder Wettbewerber?
- **Kommerzielle MaStR-/Open-Data-APIs** (gibt es fertige MaStR-Feeds/APIs?).

---

## Geplante Queries (DE; WebSearch primär, WebFetch auf die echten Quell-Seiten)
> Tool-Lage: Such-MCPs tot → WebSearch (US-only, DE-Queries ok) + WebFetch. Plan: **~12 WebSearch + ~10 WebFetch**.

| # | Engine | Query | Cluster | Was es klärt |
|---|---|---|---|---|
| 1 | WebSearch | `Marktstammdatenregister Post-EEG Ü20 Anlagen auslaufende Förderung Liste Direktvermarktung 2026` | D1 | Post-EEG-Pool + Käufer |
| 2 | WebSearch | `Batteriespeicher Marktstammdatenregister virtuelles Kraftwerk dynamischer Stromtarif Aggregator anbinden` | D1 | Speicher→VPP/Tarif-Käufer |
| 3 | WebSearch | `Bundesnetzagentur Ladesäulenregister öffentlich Download Ladepunkte Wallbox Meldepflicht Daten` | D2 | E-Mobility-Trigger Zugang |
| 4 | WebSearch | `EEG Bewegungsdaten netztransparenz Anlagenstammdaten anlagenscharf Download Übertragungsnetzbetreiber` | D2 | Zusatz-Energiedaten |
| 5 | WebSearch | `Bauanträge Baugenehmigungen Open Data Deutschland öffentlich abrufen Bundesland Portal` | D3 | Bau-Trigger Verfügbarkeit |
| 6 | WebSearch | `Gewerbeanmeldungen Daten kaufen Neugründungen Adressen B2B Anbieter Deutschland aktuell` | D4 | Gewerbe-Trigger + Wettbewerb |
| 7 | WebSearch | `Handelsregister Neugründungen Daten API Northdata Insolvenzbekanntmachungen Vertrieb nutzen` | D4 | Firmen-Trigger + Enrichment |
| 8 | WebSearch | `BAFA KfW Förderung Wärmepumpe Ladeinfrastruktur Empfänger Liste öffentlich Transparenz` | D5 | Förder-Trigger Zugang |
| 9 | WebSearch | `Wärmepumpe Meldepflicht §14a Netzbetreiber steuerbare Verbrauchseinrichtung Register Daten` | D1/D2 | WP/§14a-Trigger |
| 10 | WebSearch | `Sales Intelligence Trigger Event Datenanbieter Deutschland Dealfront Implisense Signale Neukunden` | D7 | Wettbewerb/Partner |
| 11 | WebSearch | `Firmendaten anreichern API Geschäftsführer Telefon North Data Unternehmensregister Lead Enrichment` | D6 | Anreicherungs-Stack |
| 12 | WebSearch | `kommerzielle Marktstammdatenregister API Datenfeed Anbieter Solaranlagen Vertrieb` | D7 | Fertige MaStR-Feeds? |
| F1–F10 | WebFetch | Echte Quell-/Anbieter-Seiten aus 1–12: BNetzA Ladesäulenregister · netztransparenz.de · govdata.de (Bau) · ein Gewerbeanmeldungs-Adressanbieter · northdata.de · MaStR-Gesamtdatenexport (BNetzA) · insolvenzbekanntmachungen.de · Dealfront/Implisense · BAFA/KfW-Transparenz | alle | Zugang/Frische/Felder/Preis je Quelle verifizieren |

## Stop-Condition
Ausgefülltes Bewertungsraster je Quelle + Ranking „stärkste Angebots-Erweiterung" (Trigger-Stärke × Zugänglichkeit × freigeschalteter Käuferwert × geringer Wettbewerb) + Lücken/Recht-Flags. → in `synthesis/findings-datenquellen.md`.

## Caps-Hinweis
WebSearch/WebFetch-Run-Caps sind bereits 2× mit Freigabe überschritten; diese Runde braucht **erneute Freigabe** (geplant ~12 WebSearch + ~10 WebFetch).
