# Recherche-Frage — Lead-Akquise DACH (Käufer-Perspektive)

**Datum:** 2026-06-01
**Status:** Layer 0+1 (Frage + Discovery in einem Run)
**Modus:** Discovery = breit + flach. Kein Tief-Lesen, kein finales Urteil. User triagiert danach.
**Kontext (out-of-context-Run):** Reuse des h-005-Recherche-Setups für eine NEUE Frage. Eigener Run-Ordner `runs/lead-akquise-dach/`, damit die bestehende AI-Usecases-Recherche nicht überschrieben wird.

---

## 0. Geschäfts-Idee (Hintergrund, nicht selbst Gegenstand der Recherche)
User plant ein **Lead-Geschäft**: aus Neu-Anmeldungen im **Marktstammdatenregister (MaStR)** werden frisch angemeldete **Gewerbe-PV-Anlagen ohne Speicher** gefiltert, mit Ansprechpartner/Telefon angereichert und **exklusiv pro Gebiet** an einen zahlenden Käufer geliefert. Verkauft wird nicht "Daten", sondern **Timing + Vorqualifizierung + Exklusivität**.
**Zwei Käufertypen** (aus der Idee abgeleitet):
- (A) **Batteriespeicher-Anbieter / -Installateure** (Speicher-Nachrüstung für PV-ohne-Speicher = Gewerbespeicher)
- (B) **PV-Versicherer / Versicherungsmakler** (Photovoltaik-/Allgefahren-Versicherung der neuen Anlage)
- (ggf. weitere: Wartung/O&M, Reinigung, Direktvermarktung, Energiemanagement/HEMS — als Wildcard mitbeobachten)

Aktuelle Phase = **Validierung per Telefon** (Call-Sheet, 30–50 Anrufe an mögliche Käufer). Die Maschine kommt erst NACH bestandenem "Gate".

## 1. Frage (1 Satz)
**Wie gewinnen die potenziellen Lead-Käufer im DACH-Raum (v. a. Solar-/Speicher-Installateure & PV-Versicherer/-Makler) heute ihre Leads bzw. Neukunden — über welche Kanäle, mit welchem System (oder ganz ohne System) — und wo liegen dabei die belegbaren Schmerzpunkte?**

> Zweck: Dieses Wissen ist der **Gesprächs-Hebel** für die Validierungs-Anrufe. Wer weiß, *wie* der Angerufene heute an Kunden kommt (und was ihn daran nervt), kann das Angebot exakt dagegen positionieren (frisch statt alt, exklusiv statt 6–8× verkauft, gefiltert statt Streuung).

## 2. Was zählt als Treffer (Relevanz-Kriterien)
Eine Quelle ist **[HIGH]-würdig**, wenn sie mindestens 2 davon belegt:
- **Kanal-Konkret:** benennt konkrete Akquise-Kanäle der Zielgruppe (Lead-Portal X, Empfehlung, Google/Meta Ads, Außendienst, Messe, Handwerker-Partnernetz, Adresshandel …) — idealerweise mit Anteil/Häufigkeit.
- **System-/Reifegrad:** sagt etwas über Digitalisierung/CRM/Prozess der Zielgruppe aus (haben sie ein System? eher reaktiv/Auftrags-getrieben?).
- **Schmerzpunkt belegt:** Beschwerde/Zahl zu Lead-Qualität, Preis pro Lead, Mehrfach-Verkauf, Conversion, Frische.
- **Preis-/Mechanik-Detail:** wie Lead-Portale funktionieren, Preis pro Lead, Exklusiv- vs. Mehrfach-Verkauf (validiert das "6–8×"-Argument).
- **Wettbewerbs-Signal:** belegt, ob jemand MaStR/Adressdaten bereits als Lead-Quelle vermarktet (existierende Konkurrenz).

## 3. Was NICHT (Anti-Scope)
- **Endkunden-Sicht** (wie ein Hausbesitzer den günstigsten Solarteur findet) — nur relevant, soweit es die Käufer-Akquise spiegelt.
- **Technik-Tiefe** zu PV/Speicher (Wirkungsgrade, Zellchemie) — nicht Gegenstand.
- **MaStR-Bedienungsanleitung / Datenfeld-Doku** — die Mechanik der Datengewinnung ist nicht die Frage (das ist die "Maschine später").
- **Generische "So machst du Vertrieb"-Ratgeber** ohne Bezug zu Solar/Speicher/PV-Versicherung DACH.
- **Reine US-/Nicht-DACH-Marktberichte**, außer als Kontrast/Analogie klar markiert.

## 4. Geo / Sprache
- **Primär:** Deutschland. **Sekundär:** Österreich, Schweiz. Sprache: **Deutsch** zuerst (deshalb Brave/Tavily mit country=DE/Germany; built-in WebSearch ist US-only → nur Backup).

## 5. Cut-Off
- Quellen idealerweise **2023-01 bis 2026-06**. Markt-Stimmung/Auftragslage möglichst frisch (2025–2026). Strukturelle Fakten (wie Portale funktionieren) auch älter ok.

## 6. Cluster-Hypothese (zur Strukturierung der Discovery)
Vorab-Buckets (werden in discovery-summary.md geprüft/ersetzt):
- **K1 Lead-Portale & Marktplätze DACH** — DAA, Aroundhome, wattfox, Selfmade Energy, etc.: Mechanik, Preise, Exklusiv vs. Mehrfach-Verkauf.
- **K2 Akquise-Realität & Digitalisierungsgrad** der Solar-/Elektro-/SHK-Betriebe — Kanäle, CRM/kein System, Empfehlung vs. Outbound.
- **K3 Gewerbespeicher-Markt & Kundengewinnung** (Käufertyp A) — Nachrüst-Opportunität, wie Anbieter Gewerbe-PV-Besitzer finden.
- **K4 PV-Versicherung: Vertrieb & Timing** (Käufertyp B) — wie Makler/Versicherer neue PV-Policen gewinnen, Rolle des Anmelde-Zeitpunkts.
- **K5 MaStR / Adresshandel als Lead-Quelle** (Wettbewerbs-Check) — gibt es das Angebot schon?
- **K6 Markt-Kontext 2025/26** — Auftragslage, Nachfrage, Förder-Änderungen (volle vs. leere Auftragsbücher = Hebel-Stimmung).
- **K7 Wildcards** — was nicht in K1–K6 passt (weitere Käufertypen, AT/CH-Spezifika).

## 7. Stop-Condition Layer 1
Discovery fertig, sobald: `discovery.jsonl` gefüllt + `discovery-summary.md` mit Clustern + Top-5 + Lücken. Dann **STOP → User triagiert** [HIGH]/[MED]/[SKIP].
