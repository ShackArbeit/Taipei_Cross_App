# Taipei Crossroads — Produktanforderungsdokument (PRD)

- Version: v0.2 (Entwurf)　Datum: 2026-12-11
- Repo: `Taipei_Cross_App`; Produkt: Taipei Crossroads
- Diese Version berücksichtigt die am 2026-12-11 bestätigten technischen Entscheidungen. Abschnitt 10 listet offene Punkte.

## 1. Bestätigte Entscheidungen

| Punkt | Entscheidung |
| --- | --- |
| Nationalitäten & UI-Sprachen | Englisch, Französisch, Deutsch, Japanisch, Niederländisch |
| Echtzeit-Sprache | Gemini Live API |
| Sprach- & Tool-Architektur | Backend-WebSocket-Relay: Client ↔ Backend ↔ Gemini Live; Tool-Aufrufe laufen im Backend |
| Karte | Google Maps SDK (getrennte Implementierung für Web und nativ) |
| Bildquellen-Priorität | Eigene kuratierte Bibliothek (Cloudflare R2 + CDN) → Wikimedia Commons → Unsplash/Pexels → Google Places Photos, Brave (nur Fallback, nie in R2 gespeichert) |
| Historische Quellen | Nur chinesische und englische Quellen pflegen; Lizenz jeder Quelle einzeln erfassen |
| Deployment | GCP (Cloud Run, Scale-to-Zero) |
| Monatsbudget | NT$300 (KI, Karte und Bildsuche zusammen) |

## 2. Überblick

Taipei Crossroads ist eine Stadterkundungs-App, die mit KI die Geschichte und Kultur verschiedener
Länder verknüpft. Vor einer Sehenswürdigkeit im Großraum Taipeh fragt ein ausländischer Besucher die
KI per Sprache; die KI verbindet den Ort mit der Geschichte des Heimatlandes des Besuchers und zeigt
dabei Untertitel und passende Bilder. Beispiel: ein niederländischer Besucher an Fort San Domingo in
Tamsui — die KI verknüpft es mit der niederländischen VOC-Handelsgeschichte des 17. Jahrhunderts.

- Alleinstellungsmerkmal: Die Nationalität ist die Eingabe, die die interkulturelle Erzählung steuert.
- Charakter: ein persönliches Nebenprojekt, ein Portfolio-Stück für Bewerbungen als Backend- oder
  AI-Application-Engineer in Deutschland/Österreich.
- Designprinzip: klein, aber vollständig. Das Frontend ist ein dünner Client; der Aufwand fließt in
  Backend und KI-Architektur.

## 3. Problem & Chance

Bestehende taiwanische Kultur-Wander-Apps bestehen meist aus Kartenüberlagerungen, GPS-Check-ins und
Kartensammeln — reine Clients, ohne Backend und ohne KI. Ausländischen Besuchern fehlt ein
Anknüpfungspunkt zur eigenen Kultur, und sie haben niemanden, den sie im Moment nach dem „Warum"
fragen können. „KI-gestützte interkulturelle Verknüpfung" ist eine offene Nische, die von Natur aus
ein Backend erfordert.

## 4. Ziele & Erfolgskennzahlen (erste Fassung; Zahlen werden im NFR-Dokument kalibriert)

| Kategorie | Kennzahl | Ziel |
| --- | --- | --- |
| Portfolio | Öffentlich bereitgestellte, nutzbare Demo | 1, mit Architekturdokumenten und README |
| Portfolio | Testabdeckung des Backends (automatisiert) | ≥ 70 %, CI muss bestehen |
| KI-Qualität | Anteil der Antworten mit Quellenangabe | ≥ 90 % |
| KI-Qualität | Anteil der Ortsfragen, die zuerst retrieve_site_facts aufrufen | ≥ 95 % |
| Leistung | Latenz der ersten Sprachantwort p50 | Noch zu messen (Relay = ein zusätzlicher Sprung; Ziel < 2 s) |
| Leistung | Latenz der Retrieval-API p95 | < 300 ms |
| Kosten | Monatliche Ausgaben | ≤ NT$300, mit harten Obergrenzen |
| Kosten | Kosten pro 5-minütiger geführter Sitzung | Aus realen Messungen erfasst |

## 5. Zielnutzer

- Individualreisende in Taiwan: schätzen den Bezug zur eigenen Kultur, wollen keine langen Texte.
- Ausländische Einwohner in Taiwan: verstehen den Kontext alter Gassen in der eigenen Sprache.
- Interviewer (indirekt): erfassen Architektur, Tests, Deployment und Abwägungen schnell.

## 6. Umfang

**Im MVP**: Bezirke Tamsui und Wanhua; Detailseiten der Orte; Onboarding für Nationalität & Sprache;
Echtzeit-Sprachdialog mit Untertiteln; RAG; automatische Bildsuche mit 3D-Carousel; Hinweis im Ort
und Gedrückt-halten-Popup; Satellitenkarte mit GPS-Positionierung; Nutzungsobergrenzen und
Degradierung; Docker, CI/CD, GCP-Deployment, Observability.

**Außerhalb des MVP**:

| Punkt | Einplanung |
| --- | --- |
| GPS-Auto-Freischaltung in Ortsnähe | Phase 2 |
| Knowledge-Graph-Demo | Phase 2 |
| Aussprachebewertung & Transkript-Wiederholung | Phase 2 |
| Lasttest- & Skalierbarkeitsbericht | Phase 2 |
| Avatar, Gamification, soziale Kuratierung | Phase 3 |
| Monetarisierung | Phase 4 |

## 7. Kernszenario

1. Beim ersten Start wählt der Nutzer eine Nationalität (Englisch, Französisch, Deutsch, Japanisch,
   Niederländisch) und die UI-Sprache und erteilt die Standortberechtigung.
2. Die Satellitenkarte zeigt die Orte; die Position des Nutzers erscheint als Markierung.
3. Der Nutzer öffnet eine Detailseite; ein Hinweis sagt: „Mikrofon gedrückt halten, um die KI zu fragen."
4. Durch Gedrückthalten des Mikrofons öffnet sich ein Popup, das eine Sprachsitzung startet (über das
   Backend an Gemini Live weitergeleitet).
5. Die KI ruft selbstständig retrieve_site_facts und retrieve_cross_cultural auf, antwortet per Sprache
   in der Sprache des Nutzers, mit synchronen Untertiteln.
6. Die KI ruft search_site_images auf; ein 3D-Carousel erscheint, jedes Bild mit Quellen- und
   Lizenzangabe.
7. Bei Erreichen einer Obergrenze benachrichtigt das System den Nutzer und degradiert zu Text-Q&A oder
   zwischengespeicherten Inhalten.

## 8. Funktionale Anforderungen

| ID | Funktion | Abnahme (Zusammenfassung) | Priorität |
| --- | --- | --- | --- |
| F1 | Onboarding für Nationalität & Sprache | Auswahl wird in den Nutzereinstellungen gespeichert; spätere KI-Antworten passen sich an | P0 |
| F2 | Bezirksübersicht & Ortsdetails | Orte in Tamsui und Wanhua vollständig; Detailseite listet Quellenzusammenfassungen und Zitate | P0 |
| F3 | Echtzeit-Sprachdialog mit Untertiteln | Backend leitet WebSocket an Gemini Live weiter; API-Schlüssel bleibt im Backend; Untertitel synchron zur Sprache | P0 |
| F4 | RAG & Agent-Tool-Aufrufe | Tools laufen im Backend; Ortsfragen rufen zuerst ab; Antworten enthalten Zitate | P0 |
| F5 | Automatische Bildsuche & 3D-Carousel | Abruf nach Prioritätsreihenfolge; jedes Bild erfasst Quelle, Lizenz, Attribution; Attribution am Bild angezeigt | P0 |
| F6 | Hinweis im Ort & Gedrückt-halten-Popup | Erster Aufruf zeigt einen Hinweis; Gedrückthalten öffnet das Sprachdialogfenster | P0 |
| F7 | Satellitenkarte & GPS-Positionierung | Nutzerposition stimmt mit der Karte überein; getrennte Web- und native Implementierung | P0 |
| F8 | Nutzungsobergrenzen & Degradierung | Sprache, Bildsuche und Karte haben je Tages- und Monatsgrenzen; Degradierung bei Überschreitung | P1 |
| F9 | Observability | Strukturierte Logs, Tracing, Nutzungs-Dashboard; jeder Tool-Aufruf nachvollziehbar | P1 |

## 9. Nicht-funktionale Anforderungen & Risiko-Zusammenfassung

- **Sicherheit**: API-Schlüssel nur im Backend; JWT und Rate-Limiting; Nutzerdaten minimieren.
- **Kosten**: Budget NT$300/Monat. Harte Nutzungsgrenzen und Tageskontingente; Cloud Run skaliert auf
  null; vorerst kein dauerhaft laufendes Cloud SQL, kein Memorystore (Datenbankanbieter nach Preis zu
  vergleichen).
- **Bildlizenzen**: Jedes Bild erfasst Quelle, Lizenz und Attribution; Unsplash und Pexels nach deren
  Bedingungen (Hotlink oder Attribution); Bilder von Google Places und Brave werden nie in R2
  geschrieben.
- **Quellenlizenzen**: ein Lizenzeintrag pro Quelle; Geschichts-Chunks tragen Quellen- und Lizenzfelder.
  Wikipedia-Inhalte sind meist CC BY-SA (Attribution und Share-alike erforderlich); Behördendaten nach
  deren eigenen Bedingungen.
- **Karte**: Google Maps Web und nativ brauchen getrennte Implementierungen, daher gilt „eine Codebasis"
  für die Karte nicht.
- **Sprachlatenz**: Das Relay fügt einen Sprung hinzu; Cloud Run muss langlebige Verbindungen und
  Timeouts verarbeiten; muss real gemessen werden.
- **Sprache**: Quellen nur auf Chinesisch und Englisch gepflegt; Deutsch, Französisch, Japanisch und
  Niederländisch erzeugt das Modell in der Sprache des Nutzers; UI-Texte sind eine separate i18n in fünf
  Sprachen.

| Risiko | Gegenmaßnahme |
| --- | --- |
| Nur 4–6 Stunden/Woche, Umfang überlastet | Feste Meilensteine und Stundenbudget, ~10 % Puffer, bei Überschreitung zuerst P1 streichen |
| Sprachkosten laufen aus dem Ruder | Zeitgrenze pro Sitzung, Tages- und Monatsgrenzen, bei Überschreitung Degradierung zu Text |
| Modell antwortet ohne Abruf | Systemanweisung, zuerst abzurufen; bei Bedarf tool_choice; Eval-Set aufbauen |
| Bildrechtsverletzung | Eigene kuratierte und kommerziell nutzbare Quellen bevorzugen; Lizenz pro Bild erfassen |
| Änderung oder Ausfall externer APIs | Anbieter-Schnittstellen abstrahieren; standardmäßig Caching und Degradierung |

## 10. Offene Punkte

- [ ] Datenbankanbieter (nach Preis vergleichen; dauerhaft laufendes Cloud SQL vermeiden)
- [ ] Embedding-Modell und mehrsprachige Chunking-Strategie
- [ ] Python-Toolchain (uv oder poetry); async oder nicht
- [ ] Ob das Frontend einen pnpm-Workspace verwendet
- [ ] Gemini-Live-Modellversion, Preise und WebSocket-Timeout-Grenzen (anhand offizieller Doku prüfen)
- [ ] Aktueller Stand und Preise der Bildsuch-APIs von Brave und Bing (prüfen)
- [ ] Lizenzbedingungen und Attributionsformate jeder historischen Quelle (Wikipedia, offene Behördendaten, Kulturministerium)

## 11. Meilensteine (15 Monate, 4–6 Stunden/Woche, ~365-Stunden-Budget)

| Phase | Monate | Budget (Stunden) | Hauptergebnis |
| --- | --- | --- | --- |
| Phase 0 Design & Umgebung | 1–2 | 35 | Technische Dokumente, Repo- und CI-Gerüst |
| Phase 1a Backend & RAG | 3–5 | 80 | FastAPI, Datenbank, Quellen-Pipeline, Retrieval-API |
| Phase 1b Sprache & Tools | 6–8 | 70 | Backend-Relay, Agent-Tools, search_site_images |
| Phase 1c Expo-Frontend | 9–11 | 80 | Carousel, Gedrückt-halten-Popup, Satellitenkarte & Positionierung |
| Phase 1d Integration & Deploy | 12 | 35 | GCP-Deployment, Observability, Nutzungsgrenzen |
| Phase 2 | 13–14 | 40 | Lasttest-Bericht, GPS-Auto-Freischaltung, KG-Demo (optional) |
| Portfolio-Abschluss | 15 | 25 | README, Demo-Video, Interview-Walk-through |

Streichreihenfolge bei Budgetüberschreitung: zuerst Knowledge-Graph-Demo, dann GPS-Auto-Freischaltung,
dann F9. Sprache, RAG und Deployment werden nicht gestrichen.