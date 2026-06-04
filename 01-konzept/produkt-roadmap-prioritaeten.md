# Produkt-Roadmap & Prioritäten

**Grundgedanke:** Das Geschäft ist eine **Trigger-Event-Maschine** (Signal → Filter → Anreicherung → exklusiver frischer Lead → passender Käufer). MaStR-PV-ohne-Speicher ist nur *ein* Trigger. Jede neue saubere Quelle = neues Lead-Produkt, neuer Käufertyp oder wertvollerer Lead.
*(Volle Bewertung von 22 Quellen: `../03-datenquellen/datenquellen-report.md`.)*

## Die 3 stärksten Erweiterungen (zuerst umsetzen)
Alle nutzen die **bestehende, offene MaStR-Pipeline** (täglich 05:00 aktualisiert, kein neuer Datenzugang nötig), öffnen je einen **neuen Käufertyp** und sind **unbesetzt**.

### Prio 1 — Batteriespeicher-Neuanmeldungen → VPP / dynamische Tarife
- **Trigger:** frisch angemeldeter Speicher im MaStR (~526.000/Jahr).
- **Neue Käufer:** VPP/Direktvermarkter (sonnen VPP, Next Kraftwerke, Enpal/Entrix), Dynamik-Tarife (Tibber, Octopus, Ostrom, 1Komma5°), HEMS/EMS.
- **Warum zuerst:** identische Pipeline wie heute (nur Einheitenart-Filter); Käufer aktiv & zahlungsbereit; Lead-Lieferung dieser Art unbesetzt.
- **Schnellster Move ohne Anreicherungs-Risiko:** „PV-Bestandskunde rüstet **jetzt** Speicher nach" als **Cross-Sell auf dem eigenen Bestand** — Kontakt bereits vorhanden, umgeht das Privatpersonen-Anreicherungsproblem.

### Prio 2 — MaStR-Erzeuger außer PV: BHKW/KWK, Biogas, Wind
- **Trigger:** Neuanmeldung / Förder-Datums-Event (z. B. Biogas-Förderende 2026/27).
- **Neue Käufer:** O&M/Wartung, Repowering, KWK-Contracting, Direktvermarkter.
- **Warum:** **Anreicherung am leichtesten** — Betreiber sind überwiegend juristische Personen → Firmenname + Adresse öffentlich (ab >30 kW). Bester „Beweis-Case", dass die Anreicherbarkeit funktioniert, bevor in schwierigere Kohorten investiert wird.

### Prio 3 — Post-EEG / Ü20-PV (Gewerbe-Kohorte)
- **Trigger:** Kalender-Event, heute exakt vorausberechenbar (Inbetriebnahme + 20 Jahre).
- **Schmerz:** Anschlussvergütung fällt 0,72 → 0,23 ct/kWh; ~40.000 Fälle 2025, ~70.000 in 2026.
- **Neue Käufer:** Direktvermarkter/PPA (Pflicht >25 kWp), Dach-Repowering, Speicher-Nachrüster, Ü20-Energieberater.
- **Warum:** **proaktiv vor der Frist** verkaufbar = Zeitvorsprung; kein spezialisierter Wettbewerber. Auf Gewerbe zuschneiden (anreicherbar), Privat nur als Volumen-Add-on.

## Quer-Layer (hebt jeden Lead): Firmen-Anreicherung
North Data (+ optional Creditreform/D&B) für **Geschäftsführer, Größe, Bonität** → macht aus jedem Lead einen **Premium-/„investitionsfähig"-Lead** und öffnet **Finanzierung/Leasing** als Zusatzkäufer. Caveat: North-Data-Frische realistisch HR ~monatlich, Kontakte quartalsweise.

## Übersehene, aber clevere Trigger (mittelfristig)
- **Kommunale Wärmeplanung / WPG-Eignungsgebiete** — Gebiets-Filter → Fernwärme/Stadtwerke, WP/SHK, Geothermie.
- **UVP-Portal (4. BImSchV-Genehmigungen)** — echter Früh-Trigger Monate vor Inbetriebnahme → EPC/Anlagenbauer, Genehmigungs-/Umweltberater.
- **BNetzA-Ladesäulenregister** — offen/täglich → E-Mobility/Roaming/Backend/Wartung.
- **Immobilien-Effizienzklasse (GEG §87)** — SHK/WP/Sanierung — **rechtlich riskanteste Quelle** (Scraping/AGB/UrhG).

## Bewusst NICHT bauen (Markt besetzt → kein Exklusiv-USP)
- **Gewerbeanmeldungen** (ab 0,06 €/Adresse: Address-Base, LeadLetter …) — ggf. zukaufen statt schürfen.
- **Insolvenzen** (Insolvenz-Radar mit API/Webhook).
- **Vergabe-/Ausschreibungsportale** (ibau, DTAD) — Open Data, kein Exklusiv-USP.
- **Handelsregister-Neugründungs-Trigger** (Dealfront, North Data) — als USP überholt; nur via Exklusivität+Frische+Anreicherung wertvoll.
- **Baugenehmigungen** als Bauvorhaben-Trigger (DBI/ibau/DTAD besetzen das).

## Geo
DE = Heimvorteil (MaStR öffentlich, frisch, downloadbar). AT (E-Control) / CH (Pronovo) sind netzbetreiber-gemeldet → der Frisch-Trigger ist dort nicht 1:1 reproduzierbar; Lead-*Markt* aber ähnlich.
