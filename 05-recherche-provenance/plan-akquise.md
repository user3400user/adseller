# Discovery-Plan — Lead-Akquise DACH

**Datum:** 2026-06-01
**Ziel:** Breites Quellen-Inventar dazu, *wie* die potenziellen Lead-Käufer (Solar-/Speicher-Installateure & PV-Versicherer/-Makler) im DACH-Raum heute Leads/Neukunden gewinnen. Flach, nicht tief.
**Tool-Strategie:** Multi-Engine, **DE-priorisiert**. Brave (country=DE) + Tavily (country=Germany) + Exa (semantisch) + Firecrawl (DE) zuerst; WebSearch ist **US-only** → nur Backup für englischsprachige Markt-Coverage; WebFetch für die wertvollsten DACH-Seiten/Foren.
**Warnung aus Vorlauf:** Im h-005-AI-Run (2026-05-27) fielen Tavily/Exa/Brave/Firecrawl-MCP komplett aus (HTTP 400/404/unreachable). → Erste Runde = **Health-Check**: je 1 substanzielle Query pro Engine; fällt eine aus, Fallback auf die laufenden Engines.

## Logik
Höchste Signal-Dichte für "wie kommen die an Kunden + was nervt sie" liegt in: (a) **Lead-Portal-Seiten selbst** (Mechanik/Preise), (b) **Vergleichs-/Ratgeber-Artikeln** ("PV-Leads kaufen"), (c) **Handwerker-Foren** (photovoltaikforum.com, Beschwerden über Lead-Qualität), (d) **Branchen-/Digitalisierungs-Studien** (BSW-Solar, ZVEH, Bitkom, Handwerk). Deshalb Mix aus Keyword (Portale/Preise), semantisch (Foren-Klagen/Analysen) und News (Marktlage).

---

## Tavily (keyword, country=Germany) — geplant 6 / Cap 20
| # | Query | Cluster |
|---|---|---|
| TV1 | `Photovoltaik Leads kaufen Anbieter Preis exklusiv` | K1 |
| TV2 | `Solar Leads Portal mehrfach verkauft Qualität Erfahrungen Installateur` | K1/K2 |
| TV3 | `Marktstammdatenregister Adressen Photovoltaik Gewerbe Leads kaufen` | K5 |
| TV4 | `Gewerbespeicher Nachrüstung Anbieter Kundengewinnung 2025` | K3 |
| TV5 | `Photovoltaikversicherung Gewerbe Makler Vertrieb Neukunden` | K4 |
| TV6 | `Solarteur Neukundengewinnung Akquise Kanäle Empfehlung CRM` | K2 |

## Exa (semantisch, Ziel-Dokument) — geplant 4 / Cap 12
| # | Query | Cluster |
|---|---|---|
| EX1 | `Forum thread where German solar installers complain about expensive low-quality leads from portals resold to several competitors` | K1/K2 |
| EX2 | `Analysis of how German photovoltaic and electrical installers acquire customers and how digitalized their sales process is` | K2 |
| EX3 | `Guide explaining how the German solar lead generation market and lead portals work including price per lead and exclusivity` | K1 |
| EX4 | `Article about using Marktstammdatenregister open data for B2B sales lead generation in the German energy market` | K5 |

## Brave Web (country=DE) — geplant 3 / News — geplant 2 / Cap 12 gesamt
| # | Query | Cluster |
|---|---|---|
| BW1 | `PV Leads Vergleich Anbieter Kosten pro Lead Deutschland` | K1 |
| BW2 | `Photovoltaik Installateur Neukunden gewinnen Kanäle` | K2 |
| BW3 | `Gewerbespeicher Markt Deutschland 2026 Nachrüstung` | K3 |
| BN1 | `Solarbranche Auftragslage Nachfrage 2026` (News) | K6 |
| BN2 | `Photovoltaik Installateur Insolvenz Auftragsrückgang 2025 2026` (News) | K6 |

## Firecrawl Search (DE) — geplant 2 / Cap 4
| # | Query | Cluster |
|---|---|---|
| FC1 | `Photovoltaik Leads generieren Empfehlungsmarketing Google Ads Handwerk` | K2 |
| FC2 | `Adresshandel B2B Photovoltaik Anlagenbetreiber Gewerbe Adressen kaufen` | K5 |

## WebSearch (built-in, US-only → Backup) — geplant ≤4 / Cap 8
| # | Query | Cluster |
|---|---|---|
| WS1 | `German solar installer lead generation market portals price per lead` | K1 |
| WS2 | `Handwerk Digitalisierung CRM Vertrieb Studie Elektro SHK 2025` | K2 |
| WS3 | `commercial battery storage Germany market growth retrofit 2025 2026` | K3 |
| WS4 | `Aroundhome Käuferportal DAA wattfox Selfmade Energy lead model` | K1 |

## WebFetch Previews — bis 6 / Cap 10
Die höchstwertigen DACH-Seiten aus obigen Treffern, z. B.:
- Lead-Portal-Seiten (DAA / Aroundhome / wattfox / Selfmade Energy) → Mechanik & Preis & Exklusivität
- "PV-Leads kaufen"-Vergleichsartikel
- photovoltaikforum.com-Thread zu Leads/Akquise
- BSW-Solar / ZVEH / Bitkom-Studie zu Digitalisierung/Akquise
Ziel: 1–3 Sätze Preview + zusätzliche Kanal-/Preis-/Schmerz-Nennungen extrahieren.

**Caps-Check (geplant):** Tavily 6/20 · Exa 4/12 · Brave 5/12 · Firecrawl 2/4 · WebSearch 4/8 · WebFetch ≤6/10 — alle innerhalb Cap. Reserve bleibt für Layer 3 (Tief-Extraktion).
