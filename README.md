# adseller — Lead-Engine (Projekt-Wissensbasis)

> **Repository:** `user3400user/adseller` · **Stand:** 2026-06-04 · **Inhalt:** Wissensbasis/Spezifikation, **noch kein Code.**

**Was das ist:** Konsolidierte, commit-fähige Wissensbasis für ein **Trigger-Event-Lead-Geschäft** im DACH-Raum. Aus öffentlichen Registern (Anker: **Marktstammdatenregister / MaStR**) werden frische, gefilterte, mit Ansprechpartner angereicherte Geschäfts-Leads erzeugt und **exklusiv pro Gebiet** an genau die Firmen verkauft, die solche Betriebe als Kunden wollen.

> **Status (2026-06-03):** Markt-, Käufer- und Datenquellen-Recherche abgeschlossen (Recherche-Layer 0–6). **Noch kein Code** (bewusst). **Offener Blocker:** Rechts-/DSGVO-/UWG-Prüfung → `04-recht/`. Nächster Schritt: Telefon-Validierung (Gate: ≥5 Käufer, zusammen ≥1.000 €/Monat).

## Die Idee in 3 Sätzen
1. **Veredelungskette:** öffentliches Trigger-Signal (z. B. neue Gewerbe-PV-Anlage ohne Speicher im MaStR) → filtern → mit Ansprechpartner/Telefon anreichern → exklusiv & frisch an einen Käufer liefern.
2. **Verkauft wird nicht „Daten"**, sondern **Timing + Vorqualifizierung + Exklusivität** — die Arbeit, die der Käufer sich spart.
3. **Käufer:** heute Batteriespeicher-Anbieter (Nachrüstung) & PV-Versicherer/Makler — **erweiterbar** auf viele weitere Trigger & Käufertypen (siehe `01-konzept/produkt-roadmap-prioritaeten.md`).

## Ordnerstruktur (empfohlene Lesereihenfolge)
| Pfad | Inhalt |
|---|---|
| `00-status-und-naechste-schritte.md` | Aktueller Stand, Entscheidungen, Gate, nächste Schritte |
| `01-konzept/geschaeftsidee.md` | Die Idee distilliert: Mechanik, USP, Käufertypen |
| `01-konzept/produkt-roadmap-prioritaeten.md` | Die 3 priorisierten Produkte + „nicht bauen"-Liste |
| `01-konzept/anreicherung-veredelung.md` | **Wie** aus einer Registerzeile ein anrufbarer Kontakt wird (Kern-Moat) |
| `02-markt-kunden/kaeufer-akquise-und-pitch.md` | Wie Käufer heute Leads gewinnen, Schmerzpunkte, Telefon-Hebel, 6-Fragen-Gate |
| `02-markt-kunden/markt-akquise-detailbelege/` | Evidenz-Faktenblätter K1–K5 + AT/CH/Datenbroker |
| `03-datenquellen/datenquellen-report.md` | Ranking & Bewertung von 22 Datenquellen zur Angebots-Erweiterung |
| `03-datenquellen/datenquellen-katalog.json` | Maschinenlesbarer Quellen-Katalog (22 Evals inkl. Verifikation) |
| `03-datenquellen/datenquellen-luecken-ideen.json` | Weitere Quellen-Ideen (Completeness-Kritiker) |
| `04-recht/rechts-flags-OFFEN.md` | **Gesammelte Rechts-/DSGVO-/UWG-Flags = der offene Blocker** |
| `05-recherche-provenance/` | Methodik, Quellen-Inventar, Pläne, Cost-Log (Nachvollziehbarkeit) |

## Schnell-Einstieg nach Rolle
- **Gründer / Vertrieb:** `01-konzept/geschaeftsidee.md` → `02-markt-kunden/kaeufer-akquise-und-pitch.md`
- **Produkt / Strategie:** `01-konzept/produkt-roadmap-prioritaeten.md` → `03-datenquellen/datenquellen-report.md`
- **Dev (später):** `01-konzept/anreicherung-veredelung.md` → `03-datenquellen/datenquellen-katalog.json`
- **Recht:** `04-recht/rechts-flags-OFFEN.md`

## Integration in die Dev-Umgebung
Dieser Ordner ist **self-contained**. Optionen: hier `git init` ausführen, oder den Ordner als `docs/` (bzw. `knowledge/`) ins bestehende Dev-Repo ziehen. Maschinenlesbare Artefakte für spätere Automatisierung: `03-datenquellen/*.json`, `05-recherche-provenance/quellen-inventar.jsonl`, `05-recherche-provenance/cost-log.jsonl`.
**Wichtig:** Bevor *echte* Lead-/Kontaktdaten verarbeitet/committet werden → erst `04-recht/` klären; echte Personendaten **nicht** ins Repo (siehe `.gitignore`).

## Herkunft & Konfidenz (Kurzfassung)
Multi-Engine-Web-Recherche + ein 34-Agenten-Workflow (Datenquellen). Such-MCPs waren in dieser Umgebung durchgehend tot → Basis = `WebSearch` (US-only, deutsche Queries liefern .de-Treffer) + `WebFetch`. Viele Markt-Zahlen stammen aus **Anbieter-/Agentur-Blogs (Bias)**; der Kern (Mehrfachverkauf, Marktrückgang, Retrofit-Pool) wurde gegen neutrale Quellen (Foren, Marktführer-Selbstaussage, Branchenstatistik) geprüft. Volldoku: `05-recherche-provenance/methodik.md`.

*Hinweis: Dieses Verzeichnis liegt aus historischen Gründen unter einem Recherche-Ordner (`h-005-…`), der ein anderes (AI-Usecases-)Projekt enthält — `lead-engine/` ist davon unabhängig und vollständig.*
