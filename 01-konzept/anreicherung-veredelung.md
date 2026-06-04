# Anreicherung / Veredelung — von der Registerzeile zum anrufbaren Kontakt

> **Kernsatz:** Die fehlende Kontaktperson im MaStR ist **kein Blocker, sondern genau die Arbeit, für die der Käufer zahlt.** Du holst sie nicht *aus* dem MaStR, sondern **leitest sie ab** — für Gewerbe sauber und automatisierbar.

## Der entscheidende Split: Gewerbe vs. Privat
- **Juristische Personen** (GmbH, UG, AG, eG, GmbH & Co. KG): **Firmenname + Anschrift sind im MaStR öffentlich.** → Du hast den Betrieb; es fehlt nur *Person + Telefon*, und die sind anderswo öffentlich.
- **Natürliche Personen** (Wohn-Dach): alles geschwärzt (nur PLZ + Ort, nie Straße/Name). → **nicht einzeln kontaktierbar** (Lösung unten).

Deshalb zeigt das Modell konsequent Richtung **Gewerbe** — dort ist Veredelung lösbar.

## Die Anreicherungs-Kaskade (Firma → anrufbarer Kontakt)
Anker = öffentlicher Firmenname + Adresse aus MaStR. Jede Stufe füllt auf, was die vorige nicht hatte:

| Stufe | Quelle | Liefert | Sauberkeit / Kosten |
|---|---|---|---|
| **1. Geschäftsführer** | Handelsregister / Unternehmensregister / North Data / OffeneRegister | **GF-Name(n)** (öffentlich für jur. Personen), HRB, Rechtsform, Größe | legal sauber, API günstig |
| **2. Telefon + E-Mail** | **Firmen-Website-Impressum (§5 TMG-Pflicht!)** + „Kontakt"/„Team" | **Telefon, E-Mail**, oft Ansprechpartner/Durchwahl | öffentlich, Scrape; quasi gratis |
| **3. Telefon-Fallback** | Google Places/Maps API, 11880, Das Örtliche, wlw, Google Business | Zentral-Rufnummer, wenn keine Website | ~Cent pro Lookup |
| **4. Entscheider-Feinschliff (Premium)** | LinkedIn/Xing (wen fragen), Cognism/Dealfront/Apollo | konkrete Person + ggf. Durchwahl/Mobil | LinkedIn-Scrape = ToS-Risiko → über Compliance-Anbieter |
| **5. Bonität (Premium-Tier)** | Creditreform / D&B | „CAPEX-fähig?" → öffnet Finanzierung/Leasing als Zusatzkäufer | Lizenz prüfen |

## Reframe: Was „Kontaktperson" für B2B wirklich heißt
Für einen B2B-Anruf brauchst du **nicht** das Handy eines bestimmten Managers. Du brauchst:
- **(a) die Firma** — öffentlich im MaStR (jur. Personen),
- **(b) einen Namen zum Verlangen** — der **Geschäftsführer**, öffentlich im Handelsregister,
- **(c) eine funktionierende Nummer** — Impressum / Google.

Alle drei sind für juristische Personen öffentlich + legal beschaffbar. Stufen 1–3 reichen für ein verkaufsfähiges Lead; 4–5 sind der **Premium-Upsell**. Etablierte Gewerbebetriebe mit Dach-PV haben fast alle Website + Impressum → **hohe Trefferquote bei 1–3**, weitgehend automatisierbar (Scraper + 1–2 APIs). **Trefferquote × Frische × Exklusivität = deine Marge.**

## Privat-Segment (nicht direkt kontaktierbar) — 3 Optionen
1. **Cross-Sell auf Eigenbestand** (= Produkt-Prio 1, Speicher): Kontakt vorhanden → Schwärzung egal.
2. **Geo-/PLZ-Kohorten-Produkt** statt Einzeladresse („X frische Privat-Speicher in PLZ-Gebiet Y diese Woche") an Tarif-/VPP-Anbieter für PLZ-Targeting — weniger wert, aber verkaufbar.
3. **Weglassen** — sauberster Fokus: nur juristische Personen.

## Bau-Implikationen (für die spätere Maschine)
- **Filter auf klare jur. Personen** (GmbH/UG/AG/eG) + ggf. kWp-Schwelle → maximiert die Kaskaden-Trefferquote.
- **Matching-Key:** Firmenname + PLZ/Ort → Firmen-DB/Suche → Domain → Impressum.
- **Frische schlägt Vollständigkeit:** lieber diese-Woche-Anmeldung mit Telefon aus Impressum als alte vollständige Liste.

## ⚠️ Offene Punkte
- **Einzelunternehmer / GbR** könnten als *natürliche* Personen geschwärzt sein → beim Bau verifizieren (beeinflusst den Filter).
- **Recht:** Impressum-Nummer ≠ Freibrief für Werbeanruf (UWG §7); Verarbeitung/Verkauf personenbezogener Kontaktdaten ist DSGVO-relevant. → `../04-recht/rechts-flags-OFFEN.md`.
