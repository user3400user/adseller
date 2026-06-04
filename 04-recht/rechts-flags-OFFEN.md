# 🚩 Rechts-Flags — OFFEN (der zentrale Blocker)

> **Status: NICHT geprüft.** Dies ist eine **Sammlung von Warnflags** aus der Recherche, **keine Rechtsberatung** und keine Bewertung. Vor dem Bau der „Maschine" und vor Verarbeitung *echter* Personendaten von einer/einem Fachanwält:in für IT-/Datenschutzrecht prüfen lassen. Die Recherche hat dieses Thema **bewusst ausgeklammert** (auf Wunsch).

## Warum das der Blocker ist
Das gesamte Modell hängt daran, **personenbezogene Kontaktdaten anzureichern und weiterzuverkaufen** sowie deren Nutzung für **B2B-Kaltakquise** zu ermöglichen. Genau hier liegen die rechtlichen Risiken (DSGVO + UWG). Wenn das nicht tragfähig lösbar ist, kippt das Geschäftsmodell — daher zuerst klären.

## Gesammelte Flags
1. **DSGVO — Anreicherung & Verkauf personenbezogener Daten.** MaStR-Anlagendaten sind offen lizenziert (Datenlizenz Deutschland 2.0), **aber** Betreiber-Kontaktdaten **natürlicher Personen** sind im öffentlichen Export bewusst geschwärzt. Externe Anreicherung + Weiterverkauf von Kontaktdaten = der DSGVO-kritische Schritt (Rechtsgrundlage? berechtigtes Interesse? Informationspflichten?).
2. **UWG §7 — Kaltakquise.** B2B-Telefonwerbung nur bei **mutmaßlicher Einwilligung**; **B2C-Telefonwerbung ohne Einwilligung verboten.** Betrifft die Nutzung durch den Käufer — und damit die Verkäuflichkeit/Haftung des Leads.
3. **Gekaufte Leads — Double-Opt-in.** Für klassisch generierte Leads wird Double-Opt-in-Nachweis verlangt (Bußgeldrisiko). Bei register-abgeleiteten Leads ist die Rechtsgrundlage anders gelagert → klären.
4. **MaStR-Schwärzung.** Natürliche Personen: nur PLZ+Ort, nie Straße/Name; volle Standortgeheimhaltung < 30 kW. Re-Identifikation/Join erzeugt Personenbezug.
5. **§14a / Wärmepumpen-Anmeldedaten** beim Netzbetreiber: personenbezogen **und nicht öffentlich** → kein legaler Zugang/Weiterverkauf ohne Vertragsbeziehung.
6. **Scraping-Restriktionen:** LinkedIn/Xing-Scraping = ToS-Verstoß (Account-Risiko); Branchenbuch-Scrape (wlw/11880) gegen AGB.
7. **Immobilienportal-Scraping** (Effizienzklasse): Portal-AGB + **Datenbankherstellerrecht §87b UrhG** + DSGVO — die rechtlich riskanteste Quelle des Sets.
8. **Insolvenzdaten:** Datenschutzaufsichten (LDI NRW, datenschutz.rlp.de) warnen ausdrücklich vor privaten Sammlungen/Profilbildung.
9. **Lizenzdaten:** Creditreform/D&B-Lizenzbedingungen schränken **Weiterverkauf/Speicherung** ein → Vertrag prüfen.
10. **Baugenehmigungen:** privater Bauherr-Name personenbezogen → kommerzieller Weiterverkauf prüfpflichtig.
11. **„DSGVO-konform aus öffentlichen Quellen"** beworbene Anbieterdaten: diese Konformität gilt beim **Weiterverkauf deiner eigenen angereicherten Leads NICHT automatisch.**
12. **Unkritisch (zur Einordnung):** reine Geodaten (Solarkataster, Wärmeplanung) sind DSGVO-unkritisch (DL-DE-Zero/INSPIRE) — Personenbezug entsteht erst beim Eigentümer-/Adress-Join.

## Konkrete Fragen für die Rechtsprüfung
- Auf welche **Rechtsgrundlage** (Art. 6 DSGVO) lässt sich Anreicherung + Verkauf von B2B-Kontaktdaten stützen (berechtigtes Interesse vs. Einwilligung)?
- Reicht der **Gewerbe-/jur.-Personen-Fokus**, um den Personenbezug zu minimieren (GF-Daten sind personenbezogen, aber öffentlich)?
- Welche **Informations-/Auskunfts-/Löschpflichten** treffen uns als Daten-Verkäufer?
- Wie ist die **Haftungsverteilung** zwischen uns (Datenlieferant) und Käufer (Anrufer) bei UWG-Verstößen?
- Vertragsklauseln Dritter (Creditreform/D&B/Portale): was ist **weiterverkaufbar**?
