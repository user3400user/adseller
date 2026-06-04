# Recherche-Methodik & Provenance

**Zweck:** Nachvollziehbarkeit aller Befunde in dieser Wissensbasis — wie recherchiert wurde, mit welchen Werkzeugen, welche Grenzen/Bias gelten.

## Pipeline (Layer-Modell)
Genutzt wurde ein 4-/6-Layer-Recherche-Setup (Frage → Discovery → Triage → Tiefe → Synthese), erweitert um zwei zusätzliche Layer:
- **Layer 0/1 — Frage + Discovery:** Scope + breites Quellen-Inventar (Käufer-Akquise DACH). → `frage-und-scope.md`, `plan-akquise.md`, `quellen-inventar.jsonl`, `discovery-summary.md`.
- **Layer 2 — Triage:** User priorisierte alle Cluster (Versicherung, Wettbewerb, Foren, Preise/Speicher).
- **Layer 3 — Tiefe:** Faktenblätter K1–K5. → `../02-markt-kunden/markt-akquise-detailbelege/`.
- **Layer 4 — Synthese:** Käufer-Akquise + Pitch. → `../02-markt-kunden/kaeufer-akquise-und-pitch.md`.
- **Layer 5 — Datenbroker/Vertrieb/AT-CH-Vertiefung.** → `.../atch-und-datenbroker.md`.
- **Layer 6 — Datenquellen-Expansion** (Multi-Agent-Workflow). → `../03-datenquellen/`, `plan-datenquellen.md`.

## Werkzeuge & eine wichtige Einschränkung
- **Such-MCPs (Tavily, Exa, Brave, Firecrawl) waren in dieser Umgebung durchgehend defekt** (HTTP 400/404/unreachable, bestätigt 2026-05-27 und 2026-06-03).
- Basis daher: **built-in `WebSearch`** (US-only — deutschsprachige Queries liefern dennoch gute .de-Treffer) + **`WebFetch`** (beliebige URLs, 15-min-Cache).
- **Layer 6** lief als **Multi-Agent-Workflow** „datenquellen-expansion" (Run `wf_c4f7c173-dc2`): **34 Agenten, ~967k Token, 273 externe WebSearch/WebFetch-Calls**. Ablauf: 16 Quellen je 1 Agent → adversarische Verifikation der vielversprechenden → Completeness-Kritiker → Extra-Runde → Synthese. **22 Quellen bewertet.**

## Konfidenz-Philosophie
- **Bias-Bewusstsein:** Viele Markt-/Preis-Zahlen stammen aus **Anbieter-/Agentur-Blogs mit Verkaufsinteresse** → als „plausibel, nicht hart" markiert.
- **Gegenprüfung des Kerns:** Mehrfachverkauf via **Marktführer-Selbstaussage (WattFox)** + **neutrale Forenstimmen** (photovoltaikforum.com); Marktrückgang via Branchenstatistik (geb-info/solarserver/photovoltaik.sh).
- **Adversarische Verifikation** in Layer 6: vielversprechende Quellen wurden auf Zugang/Frische/Wettbewerb gegengeprüft; Korrekturen stehen als „(Verif: …)" in `../03-datenquellen/datenquellen-report.md`.
- **Layer-6-Werte sind agent-berichtet** (Trefferquoten/Bewertungen 1–5) — als Orientierung, nicht als Messwerte zu lesen.

## Caps & Freigaben
Tool-Caps wurden mehrfach **mit ausdrücklicher User-Freigabe** erweitert (WebSearch/WebFetch); Layer 6 ohne Limit außer Token-Budget. Jeder externe Call ist in `cost-log.jsonl` protokolliert (Layer-6-Calls agent-berichtet).

## Geo / Cut-off
Primär **Deutschland**, sekundär AT/CH. Quellen v. a. 2024–2026 (Marktstimmung 2025/26), strukturelle Fakten auch älter.

## Bewusst NICHT bearbeitet
**Rechts-/DSGVO-/UWG-Prüfung** (auf User-Wunsch ausgeklammert) → nur Flags gesammelt in `../04-recht/rechts-flags-OFFEN.md`.

## Dateien in diesem Ordner
- `frage-und-scope.md` — Recherche-Frage, Relevanzkriterien, Anti-Scope
- `plan-akquise.md` / `plan-datenquellen.md` — Discovery-Pläne (Layer 1 / Layer 6)
- `quellen-inventar.jsonl` — Quellen-Inventar (Layer 1)
- `discovery-summary.md` — Cluster-Übersicht + Top-5 + Lücken (Layer 1)
- `cost-log.jsonl` — 1 Zeile pro externem Tool-Call (alle Layer)
