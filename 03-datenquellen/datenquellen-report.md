# Findings (Layer 6) — Neue Datenquellen zur Angebots-Erweiterung

**Datum:** 2026-06-03 · **Run:** `runs/lead-akquise-dach/`
**Methode:** Multi-Agent-Workflow (`datenquellen-expansion`, run `wf_c4f7c173-dc2`): **34 Agenten · ~967k Token · 273 externe WebSearch/WebFetch-Calls**. Ablauf: 16 geplante Quellen je 1 Agent (recherchiert + bewertet) → adversarische Verifikation der vielversprechenden (Zugang/Frische/Wettbewerb) → Completeness-Kritiker (15 Vorschläge) → Extra-Runde (6 zusätzliche Quellen) → Synthese. **22 Quellen bewertet.**
**Roh-Bewertungen (Traceability):** `./datenquellen-katalog.json` (22 Evals inkl. Verifikation) · `./datenquellen-luecken-ideen.json` (übersehene Quellen). Alle Calls in `../05-recherche-provenance/cost-log.jsonl`.
**Konfidenz/Bias:** Werte sind **agent-berichtet**; wo die Verifikation den Erstwert gesenkt hat, steht „(Verif: …)" in der Tabelle. **Recht/DSGVO bewusst NICHT gelöst** (nur Flags, §5) — bleibt der separate Blocker.

---

# Lead-Business Datenquellen-Report — Neue Trigger & bessere Anreicherung (DACH, Fokus DE)

## 1) Executive-Ranking

Gewichtung: Trigger-Staerke x Zugaenglichkeit (offen/frisch) x Kaeuferwert (neuer Kaeufer/Produkt) x geringer Wettbewerb. Anreicherungs-Caveat (Kontakt/Telefon fehlt fast ueberall im Rohdatensatz) ist in der Bewertung beruecksichtigt.

1. **Batteriespeicher-Neuanmeldungen im MaStR** — Neue Speicher-Einheit als Trigger fuer NEUE Kaeufer: VPP/Direktvermarkter (sonnen VPP, Enpal/Flexa+Entrix, Next Kraftwerke) und Dynamik-Tarif-Anbieter (Tibber, Octopus, Ostrom, 1KOMMA5). ~526.000 neue Speicher 2025, taeglich (5:00 Uhr) offen. Bester Erst-Hebel: "PV-Bestandskunde meldet jetzt Speicher nach" (warmer Cross-Sell) und "frischer Speicher OHNE Installateur-Bindung". Stark, weil identische Mechanik wie heute, nur neuer Energietraeger-Filter, plus Cross-Sell auf eigenem Bestand.

2. **Post-EEG / Ue20 PV-Anlagen** (abgeleitet aus MaStR-IBN +20 Jahre) — Kalender-Trigger mit hartem wirtschaftlichem Schmerz: Anschlussverguetung faellt von 0,72 ct/kWh (2025) auf 0,23 ct/kWh (2026). ~40.000 betroffene Anlagen 2025, ~70.000 in 2026. NEUE Kaeufer: Direktvermarkter/PPA (Pflicht ab >25 kWp), Repowering-Installateure (Dach-Repowering jetzt erlaubt), Speicher-Nachruester. Stark, weil PROAKTIV vor der Frist verkaufbar und kein spezialisierter Lead-Verkaeufer gefunden. Empfehlung: auf Gewerbe-Ue20-Kohorte zuschneiden (Firmenname oeffentlich = anreicherbar).

3. **MaStR Erzeuger ausser PV: BHKW/KWK, Biogas/Biomasse, Wind** — Gleicher Datentopf, anderer Filter, minimaler Mehraufwand. KERN-VORTEIL: ueberwiegend GEWERBLICHE Betreiber (Stadtwerk, GmbH, Landwirte-GbR, Buergerwindpark) -> Firmenname + ab >30 kW Adresse/Koordinaten OEFFENTLICH = deutlich besser anreicherbar als PV-Privat. NEUE Kaeufer: O&M/Wartung, Repowering, Direktvermarkter, KWK-Contracting. Biogas-Foerderende ~2026/2027 als Datums-Trigger.

4. **BNetzA Ladesaeulenregister (oeffentliche Ladepunkte)** — Frischer, offener Trigger (Datei monatlich, API taeglich; Inbetriebnahmedatum als Feld; Meldepflicht max. 2 Wochen). NEUER Kaeufer-Cluster: E-Mobility-Service-Provider/Roaming, Lade-Backend/CPMS/Abrechnung, Wartung/Eichrecht, plus Bruecke zum bestehenden Speicher-Kaeufer (Lastmanagement). Betreiber = ueberwiegend Firmen -> B2B-tauglich. Gedaempft durch Abdeckungsluecken (nur zustimmende Betreiber).

5. **Kommunale Waermeplanung / WPG-Eignungsgebiete** — Kein Adress-Lead, sondern GEBIETS-Filter (Waermenetz-Ausbau vs. dezentral). NEUE Kaeufer: Stadtwerke/Fernwaerme (Anschluss-Akquise), WP/SHK in dezentral-Gebieten, Geothermie-Bohrfirmen, Waerme-Contracting. Feld weitgehend frei (KWW, KEA-BW, NRW sind Datenbereitsteller, keine Lead-Verkaeufer). Aufwand hoch (foederal fragmentiert) -> mit Grossstaedten (Deadline 30.06.2026) + NRW/BW starten.

6. **PRTR (thru.de) + UVP-Portal (4. BImSchV-Genehmigungen)** — Zwei Hebel in einer Quelle: thru.de als statischer Segmentierungs-Layer (energieintensive Industrie, Adresse+NACE+Energiedaten); UVP-Portal als echter FRUEH-Trigger (Genehmigungs-/Erweiterungsverfahren Monate vor Inbetriebnahme). NEUE Kaeufer: Anlagenbauer/EPC, Umwelt-/Genehmigungsberater, Industrie-PV/Contracting, Umwelthaftpflicht-Versicherer. Lead-Nische weitgehend frei.

7. **Baugenehmigungen Open-Data (Hamburg Transparenzportal)** — Sehr frueher Trigger (Genehmigung vor Baubeginn) fuer PV/SHK/Finanzierung/Versicherung. ABER: nur Hamburg substantiell, Einzelvorgang nur via PDF-Mining, Frische des relevanten Layers NICHT belegt, und Markt durch DBI/ibau/DTAD stark besetzt (frisches Einzel-Bauvorhaben + Entscheider). Nur Rest-Nische bei unbedienten Kaeufer-Segmenten.

## 2) Bewertungs-Tabelle

| Quelle | Kategorie | Zugang | Frische | Trigger | Erweiterung | schaltet Kaeufer frei | Wettbewerb | Recht-Flag |
|---|---|---|---|---|---|---|---|---|
| Batteriespeicher-Neuanmeldungen MaStR | D1 MaStR | offen-Download/API | taeglich (5:00; Verif. korrigiert von woechentl.) | 5 | 5 (Verif: realist. 4) | VPP/Direktvermarkter, Dynamik-Tarife, HEMS/EMS; Cross-Sell PV-Bestand | Kaeufermarkt stark; Lead-Lieferung dieser Art nicht besetzt | Heimspeicher = nat. Personen; Anreicherung+Kaltakquise DSGVO/UWG |
| Post-EEG / Ue20 PV (MaStR-IBN+20J) | D1 MaStR | offen-Download (nur Trigger; Kontakt fehlt) | taeglich Live + Quartals-Snapshots | 4 | 4 (Gewerbe), 3 (inkl. Privat) | Direktvermarkter/PPA, Repowering, Speicher, Ue20-Energieberater | Kein spez. Post-EEG-Lead-Verkaeufer; Marktluecke best. | Privat-Betreiberdaten geschwaerzt; Anreicherung DSGVO/UWG |
| MaStR Erzeuger ausser PV (BHKW/Biogas/Wind) | D1 MaStR | offen-Download + API | taeglich (Verif. korr. von woechentl.) | 4 | 4 | O&M/Wartung, Repowering, Direktvermarkter, KWK-Contracting | Frei; nur OSS-Parser, keine Lead-Produkte | Org-Daten oeffentl.; B2B-Ansprache UWG §7/DSGVO |
| BNetzA Ladesaeulenregister | D1 MaStR | offen-Download + offene API | Datei monatl., API taeglich; IBN-Feld vorhanden | 3 | 4 | EMP/MSP/Roaming, Backend/CPMS, Wartung/Eichrecht, Lastmgmt | Rohdaten breit genutzt, aber nicht als B2B-Lead-Pipeline | CC BY 4.0; Betreiber meist Firmen, Einzelfall pruefen |
| Kommunale Waermeplanung / WPG | D2 Register | Scrape (WMS/WFS je Kommune) | monatlich (Gebiets-Welle) | 4 | 4 | Fernwaerme/Stadtwerke, WP/SHK, Geothermie-Bohrer, Waerme-Contracting | Kein Lead-Reseller; Feld weitgehend frei | Geodaten ohne Personenbezug; DSGVO erst bei Anreicherung |
| PRTR (thru.de) + UVP-Portal | D1 MaStR | offen-Download (PRTR) + Scrape (UVP) | PRTR monatl./Jahres-Lag; UVP laufend | 3 | 4 | Industrie-PV/Contracting, Genehmigungsberater, Umweltversicherer, EPC | Keine spez. Lead-Verkaeufer; produktisierter Frisch-Feed frei | Amtliche Umweltdaten offen; Ansprechpartner DSGVO/UWG |
| MaStR Gesamtexport / Webdienst (Basis) | D1 MaStR | offen-Download (Bulk anonym) + API (key) | taeglich (~05:00) | 3 | 5 | Basis fuer ALLE Trigger; Gewerbe-PV-Nachruest, neue Anlagentypen | Roh-Quelle ohne Moat; Differenzierung nur Frische/Exkl./Anreicherung | DL-DE-BY 2.0; nat. Personen + <30 kWp nicht veroeffentl. |
| Solarkataster / Solarpotenzial (NRW/BY/BW) | D6 Anreicherung | offen-Download | statisch | 2 | 4 | Repowering/Aufdach (Bestand); Neukunden: grosse Gewerbedaecher ohne MaStR | landacquisition.com inbound-basiert; geodaten-getrieben frei | DL-DE-Zero/INSPIRE frei; Eigentuemer-Join DSGVO |
| Baugenehmigungen Open-Data (HH) | D3 Bau | offen/API nur HH; sonst Scrape/PDF | HH-Einzellayer NICHT belegt (Verif. korr.) | 4 | 4 (Verif: 2-3) | PV/SHK, Bautraeger, Bauversicherung, Baufinanzierung | DBI/ibau/DTAD besetzen Bauvorhaben-Trigger; "weisser Fleck"=nein | Bauherr-Name personenbez.; Weiterverkauf DSGVO/UWG |
| Immobilienportal-Effizienzklasse (GEG §87) | D2 Register | Scrape | realtime | 3 | 4 | SHK/WP, Daemmung, Energieberater, Sanierungs-Finanzierung | Consumer-Sanierungs-Leads besetzt; Gewerbe-Scrape-Play frei | Portal-AGB + §87b UrhG + DSGVO; riskanteste Quelle |
| netztransparenz.de (UENB EEG-Daten) | D6 Anreicherung | offen-Download | statisch (jaehrl., 9-21 Mon. Verzug) | 2 | 2 | Anreicherung (Verguetungsregime, Einspeisemenge); Repowering-Filter | Praktisch frei als Lead-Trigger; energymap.info eingestellt | Adressen <=30 kW redigiert; Re-Use bei Personen-Join pruefen |
| DEHSt/ETS-Anlagenliste + EUTL | D5 Foerder | offen-Download | statisch (1x/Jahr) | 2 | 4 | Industrie-PV/PPA, Energieberatung, Dekarb-Contracting, Carbon-Software, Lastmgmt | Daten akadem. aufbereitet; keine Lead-Maschine mit ETS-Verknuepfung | Behoerdendaten offen; UrhG/DB-Recht + DSGVO |
| HR/Unternehmensregister/Bundesanzeiger | D2 Register | public-download + API (mixed) | tagesaktuell (offiz.); Gratis-Bulk veraltet (2017-19) | 4 | 4 (Verif: eher 3) | Bank/Konto, Steuerberater, Versicherung, SaaS; Anreicherung Bestand | Stark besetzt: neugeschaeft/Biz Engine, Dealfront, North Data | Personennamen (GF) DSGVO; berechtigtes Interesse noetig |
| Gewerbeanmeldungen / Neugruendungen | D4 Unternehmen | kostenpflichtig | woechentlich | 4 | 3 | Versicherung, Bank/Leasing, Steuerberater, SaaS/Telco, Gewerbestrom | Reif: Address-Base, firmenadressenkaufen.de, LeadLetter, neugeschaeft | UWG §7 (B2B nur mutmassl. Einwill.); B2C-Tel verboten |
| Insolvenzbekanntmachungen.de | D2 Register | Scrape (offentl.) / API (gated) | near-realtime (tagesaktuell) | 5 | 4 (Verif: eher 3) | Sanierungsberater, Inkasso, Distressed-M&A, Outplacement, Verwerter | Stark: Insolvenz-Radar (API+Webhook), Bonitaetsanbieter | LDI NRW/RLP warnen vor priv. Sammlungen; Profilbildung sensibel |
| Firmen-Anreicherung (North Data/Creditreform/D&B) | D6 Anreicherung | API + statischer Bulk (OffeneReg.) | North Data: HR ~monatl., Kontakte quartalsw. (Verif. korr.) | 2 | 4 (Verif: eher 3) | Bonitaets-/CAPEX-Filter -> Premium-Lead; Finanzierung/Leasing | Etabliert; Kombi MaStR-Trigger+Bonitaet+Exkl. nicht sichtbar | DSGVO/UWG; Creditreform/D&B-Lizenz schraenkt Weiterverkauf ein |
| Kontakt-/Entscheider-Anreicherung (Cognism/Dealfront/wlw/Places) | D6 Anreicherung | API+Scrape+kostenpfl. | monatl. (Places/Branchenbuch fast taegl.) | 1 | 4 | "callable"-Premium-Lead (Direktdurchwahl/Mobil) als Upsell | Stark: Dealfront, Cognism, Apollo, Schober; viele DIY-Scraper | LinkedIn/Xing-Scrape ToS-Verstoss; UWG §7; Branchenbuch-AGB |
| Sales-Intel Trigger-Anbieter (Dealfront/Implisense/Schober) | D7 fertige-Daten | kostenpflichtig | woechentlich | 2 | 3 | Buy-vs-build; Implisense/Schober als Anreicherungs-Lieferant | Inkumbenten, aber KEIN gebiets-exkl. Energie-Trigger | DSGVO-Konformitaet gilt bei Weiterverkauf nicht automatisch |
| Vergabe/Ausschreibung (TED + oeffentlichevergabe.de + ibau/DTAD) | D3 Bau | offen-Download/API | realtime | 5 | 3 | PV/EPC, Speicher, Lade, WP fuer oeffentl. Auftraege; Wettbewerbs-Intel | STARK besetzt (ibau, greenprofi, DTAD); Open Data -> kein Exkl.-USP | Open Data frei; Kontaktperson dienstlich; UWG bei Werbung |
| Kommerz./AT-CH-MaStR-Analoga (E-Control, Pronovo) | D1 MaStR | offen-Download/API | DE taegl.; AT unklar; CH monatl./statisch | 4 | 3 | Geo-Expansion AT/CH fuer Speicher/PV-Versicherer; Sourcing-Abkuerzung | DE-Rohdaten Kern; AT/CH-Lead-Anbieter nicht sichtbar | DE Kontakt vertraulich; AT/CH Open-Data-Lizenz + Personenbezug |
| BAFA/KfW Foerderlisten + EU-Beihilfen (TAM) | D5 Foerder | offen-Download | unklar | 2 | 2 | Rand: Energieberater/Contracting (Gewerbe >100k EUR) | Keine taugliche Empfaengerliste -> niemand monetarisiert | EU-Transparenz offen (Firmen); Privat-Empfaenger nicht verfuegbar |
| Waermepumpen / §14a steuerbare VbE | D1 MaStR | nicht-oeffentlich | unklar | 4 | 1 | Praktisch keiner (kein oeffentl. Einzeldatensatz) | Trigger-Modell macht niemand; INTENT-Lead-Markt gesaettigt | Anmeldedaten personenbez. + nicht oeffentlich; kein legaler Zugang |

## 3) Gruppierung nach Hebel

### (A) Neue Trigger = neue Produkte/Kaeufer
Diese oeffnen einen NEUEN Kaeufertyp oder ein neues Produkt — der wertvollste Erweiterungs-Hebel.

- **Batteriespeicher-Neuanmeldungen (MaStR)** — neue Kaeufer: VPP/Direktvermarkter, Dynamik-Tarife, HEMS/EMS. ~526.000/Jahr, taeglich frisch.
- **Post-EEG / Ue20 PV (MaStR-Kalender)** — neue Kaeufer: Direktvermarkter/PPA, Dach-Repowering, Ue20-Speicher. Proaktiv vor Frist; ~70.000 Faelle 2026.
- **MaStR Erzeuger ausser PV (BHKW/Biogas/Wind)** — neue Kaeufer: O&M/Wartung, Repowering, KWK-Contracting. Bester Anreicherungs-Vorteil (gewerbliche Betreiber oeffentlich).
- **Ladesaeulenregister** — neuer Kaeufer-Cluster: EMP/Roaming/Backend/Wartung.
- **Kommunale Waermeplanung (WPG)** — neue Kaeufer: Fernwaerme/Stadtwerke, WP/SHK, Geothermie-Bohrer. Gebiets-Filter statt Adress-Lead.
- **UVP-Portal (4. BImSchV)** — neue Kaeufer: Anlagenbauer/EPC, Genehmigungs-/Umweltberater. Frueh-Trigger Monate vor Inbetriebnahme.
- **Immobilien-Effizienzklasse (GEG §87)** — neue Kaeufer: SHK/WP, Daemmung, Sanierungs-Finanzierung. Rechtlich riskanteste Quelle (Scrape/AGB/UrhG).

### (B) Bessere Anreicherung = wertvollerer Lead (gleiche Kaeufer, hoeherer Preis)
Kein neuer Trigger, aber hebt den Stueckpreis und senkt Reklamationen.

- **Firmen-Anreicherung (North Data/Creditreform/D&B)** — Bonitaets-/CAPEX-Filter macht aus MaStR-Lead einen "investitionsfaehigen" Premium-Lead fuer Speicher; oeffnet Finanzierung/Leasing. CAVEAT: North-Data-Frische realistisch HR ~monatlich, Kontakte quartalsweise (nicht "tagesaktuell").
- **Kontakt-/Entscheider-Stack (Cognism/Dealfront/wlw/Google Places)** — macht jeden Lead "callable" (Direktdurchwahl/Mobil) -> Premium-Tier. Places ~3 USD/1000 Calls fuer Adresse+Rufnummer; Mobil nur ueber Kauf-Provider.
- **Solarkataster/Solarpotenzial (NRW/BY/BW)** — "Potenzial vs. Bestand"-Delta = Aufdach-Erweiterungs-/Repowering-Argument; plus Neukunden-Trigger (grosse Gewerbedaecher ohne MaStR-Eintrag).
- **netztransparenz.de** — reale Einspeisemenge + Verguetungsregime als Ertrags-/Direktvermarktungs-Score (nur als Join-Layer auf MaStR-IDs, kein Trigger).
- **DEHSt/ETS + PRTR (thru.de)** — Census energieintensiver Industrie mit Emissions-/Energie-Proxy als statische Ziel-/Prioritaetsliste (Trigger ueber andere Quelle draufsetzen).

### (C) Fertige Daten & Wettbewerb (Buy-vs-Build)
Markt bereits besetzt — entweder einkaufen statt selbst schuerfen, oder bewusst meiden.

- **HR/Unternehmensregister/Bundesanzeiger** — Neugruendungs-/GF-Wechsel-Trigger ist KEIN USP mehr (neugeschaeft/Biz Engine, Dealfront decken es ab). Wert nur in Exklusivitaet + garantierter Frische + Anreicherung. Gratis-Bulk (OffeneRegister) ist veraltet (2017-19).
- **Gewerbeanmeldungen/Neugruendungen** — reifer Markt ab 0,06 EUR/Adresse (Address-Base, firmenadressenkaufen.de, LeadLetter). Nicht selbst schuerfen; ggf. zukaufen und mit Exklusivitaet/Telefon veredeln.
- **Insolvenzbekanntmachungen** — heisser Trigger, aber Commodity (Insolvenz-Radar mit API+Webhook). Differenzierung nur ueber Nischen-Filter + Nicht-Bonitaets-Kaeufer (Distressed-M&A, Outplacement).
- **Vergabe/Ausschreibung (TED, ibau, DTAD)** — stark besetzt, Open Data -> kein Exklusiv-USP, PV/Speicher-Volumen im oeffentlichen Bereich klein. Eher komplementaeres Markt-Intel.
- **Sales-Intel-Anbieter (Dealfront/Implisense/Schober)** — generische Trigger-Plattformen existieren, decken aber MaStR-Energie-Granularitaet NICHT ab -> bestaetigt eigene Nische. Implisense/Schober als Anreicherungs-Lieferant evaluieren.
- **Baugenehmigungen** — Bauvorhaben-Trigger durch DBI/ibau/DTAD besetzt; "weisser Fleck"-These widerlegt.

## 4) Konkrete naechste Schritte (ZUERST umsetzen)

**Prio 1 — Batteriespeicher-Neuanmeldungen (MaStR).** Schnell umsetzbar (identische Pipeline wie heute, nur Einheitenart-Filter + Frische-Diff), hoechster Kaeuferwert (VPP + Dynamik-Tarife sind aktiv und zahlungsbereit), Lead-Lieferung dieser Art unbesetzt. Sofort-Produkt mit minimalem Anreicherungs-Risiko: **"PV-Bestandskunde meldet jetzt Speicher nach"** als warmer Cross-Sell auf dem EIGENEN PV-Bestand (Kontakt schon vorhanden) — umgeht das Privat-Personen-Anreicherungsproblem komplett.

**Prio 2 — MaStR Erzeuger ausser PV: BHKW/Biogas/Wind (Gewerbe-Fokus).** Minimaler Mehraufwand (gleicher Datentopf), und der entscheidende Engpass des ganzen Modells — Anreicherung — ist hier am kleinsten, weil Betreiber ueberwiegend juristische Personen sind (Firmenname + Adresse oeffentlich ab >30 kW). Datums-Trigger "Biogas-Foerderende in X Monaten" exklusiv an Direktvermarkter/Repowering. Beweist die Anreicherbarkeit, bevor in schwierigere Privat-Kohorten investiert wird.

**Prio 3 — Post-EEG / Ue20 PV (Gewerbe-Kohorte).** Deterministisch heute schon vorausberechenbar (IBN +20J), hoher wirtschaftlicher Schmerz (0,72 -> 0,23 ct/kWh), grosses Volumen (~70.000 in 2026), kein Wettbewerb. PROAKTIV vor der Frist verkaufbar = Zeitvorsprung gegenueber jedem reaktiven Anbieter. Auf Gewerbe zuschneiden (anreicherbar); Privat nur als Volumen-Add-on.

Begruendung der Auswahl: Alle drei nutzen die BESTEHENDE MaStR-Pipeline (offen, taeglich 05:00, kein neuer Datenzugang noetig), oeffnen je einen NEUEN Kaeufertyp und sind unbesetzt. Sie umgehen oder minimieren den gemeinsamen Engpass (fehlender Kontakt im Rohdatensatz) durch Gewerbe-Fokus bzw. Cross-Sell auf Eigenbestand. Quer-Investition fuer alle drei: ein **Firmen-Anreicherungs-Layer (North Data)** fuer GF-Name/Bonitaet/Groesse — hebt jeden Lead zum Premium-Tier und oeffnet Finanzierung/Leasing als Zusatz-Kaeufer.

## 5) Luecken & Recht-Flags

**Operative Luecken**
- **Kontakt/Telefon fehlt in JEDER Rohquelle.** MaStR, Ladesaeulenregister, PRTR, DEHSt, netztransparenz, HR liefern keine Direkt-Telefonnummer/Ansprechpartner. Anreicherung ist der eigentliche Moat UND der Hauptkostentreiber.
- **Privatpersonen-Schwaerzung im MaStR.** Bei nat. Personen nur PLZ+Ort (nie Strasse/Hausnummer), kein Name. Heimspeicher/PV-Privatdaecher sind nur grobgranular/PLZ-Ebene -> nicht direkt kontaktierbar. Belastbar v.a. fuer GEWERBLICHE/groessere Anlagen.
- **Gratis-Bulk-Daten veraltet.** OffeneRegister HR-Dump (2017-19) und North-Data-Kontakte (quartalsweise) sind fuer "frisch"-Versprechen ungeeignet. Frische kostet (offizielles Portal-Scrape oder Paid-API).
- **§14a Waermepumpen unbrauchbar.** Kein oeffentlicher Einzeldatensatz (verstreut bei ~870 VNB, residenzielle WP nicht MaStR-pflichtig) -> nicht weiterverfolgen.
- **BAFA/KfW-Empfaengerlisten existieren nicht** (nur Geraetelisten); EU-Beihilfen (TAM) nur >100k EUR, 6 Mon. Verzug, kein Kontakt.
- **Foederale Fragmentierung** bei Waermeplanung (~11.000 Kommunen) und Baugenehmigungen (nur HH substantiell) -> hoher GIS-/Scrape-Aufwand, regionaler Rollout noetig.
- **Exklusivitaet schwer bei halb-oeffentlichen Quellen** (Vergabe, Immobilieninserate): Daten ohnehin am Markt -> "exklusiv pro Gebiet" kaum garantierbar.

**Recht-Flags (nur Flag, NICHT vertieft — separate Pruefung noetig)**
- MaStR-Anlagendaten offen lizenziert (DL-DE-BY 2.0); Anreicherung/Verkauf personenbezogener Betreiber-Kontaktdaten beruehrt DSGVO + UWG §7 (B2B-Kaltakquise nur bei mutmasslicher Einwilligung; B2C-Telefonwerbung verboten).
- §14a-Anmeldedaten beim Netzbetreiber: personenbezogen + nicht oeffentlich -> kein legaler Zugang/Weiterverkauf ohne Vertragsbeziehung.
- LinkedIn/Xing-Scraping = ToS-Verstoss (Account-Risiko); Branchenbuch-Scrape (wlw/11880) gegen AGB.
- Immobilienportal-Scraping: Portal-AGB + Datenbankherstellerrecht §87b UrhG + DSGVO (riskanteste Quelle des Sets).
- Insolvenzdaten: LDI NRW + datenschutz.rlp.de warnen ausdruecklich vor privaten Sammlungen/Profilbildung.
- Creditreform/D&B-Lizenzbedingungen schraenken Weiterverkauf/Storage ein -> Vertrag pruefen.
- Baugenehmigungen: privater Bauherr-Name personenbezogen -> kommerzieller Weiterverkauf von Entscheider-Kontakten DSGVO/UWG-pruefpflichtig.
- Geodaten (Solarkataster, Waermeplanung) selbst DSGVO-unkritisch (DL-DE-Zero/INSPIRE); Personenbezug entsteht erst beim Eigentuemer-/Adress-Join.
- Bei "DSGVO-konform aus oeffentlichen Quellen" beworbenen Anbieterdaten gilt diese Konformitaet beim Weiterverkauf eigener angereicherter Leads NICHT automatisch.
