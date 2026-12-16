# scans-benennen

Ein kleiner Docker-Dienst, der neue Rohscans automatisch sinnvoll benennt:

`20261007_185514_Report_0001.pdf` → `2026-10-07 Stadtwerke Musterstadt Jahresabrechnung Strom 2025.pdf`

Gedacht für einen Scanner, der PDFs in einen Netzwerkordner legt (z. B. auf einem NAS). Der Dienst liest die
ersten Seiten per Texterkennung, lässt ein Sprachmodell Datum, Absender und Betreff bestimmen und benennt die
Datei um. Als Sprachmodell dient die Claude-API oder jede OpenAI-kompatible API, z. B. die Hetzner Inference API
(Deutschland) oder ein lokales Modell mit Ollama (siehe [Anbieter](#anbieter)). Ist er sich nicht sicher, bleibt die Datei liegen und er sagt Bescheid.

Läuft seit November 2026 auf einer QNAP TS-464 (Container Station), seit Dezember 2026 mit der Hetzner Inference
API (`zai-org/GLM-5.3-Flash`, Nachfrage bei „unsicher“ mit `zai-org/GLM-5.3`). Sollte auf jedem Linux-Rechner mit
Docker laufen. Regeln und Beispiele sind auf deutsche Briefe und Belege zugeschnitten.

## Ablauf

| Schritt | Was passiert |
| --- | --- |
| 1. Suchen | alle 15 s: Rohscans (`*_Report_NNNN.pdf`) und, mit `DOKUMENTE=1`, alle anderen PDFs, die noch nicht `JJJJ-MM-TT …pdf` heißen (z. B. von Hand hineingeschobene Dokumente, nur direkt im Scan-Ordner, nicht in Unterordnern), im Scan-Ordner und seinen direkten Unterordnern (z. B. ein Ordner je Person; nicht `_…`, `.…`, `@…`, `#…`). Die Datei muss 15 s und zwei Durchläufe lang unverändert sein, damit der Scanner sicher fertig ist. Ein Scan ist meist nach 30–60 s umbenannt |
| 2. Lesen | `pdftotext`, bei Scans ohne Textebene lokale OCR (OCRmyPDF/Tesseract, Deutsch), erste 2 Seiten (`SEITEN`). Kopfüber oder quer eingelegte Seiten werden gedreht, schiefe gerade gerichtet. Das Original bleibt unverändert |
| 3. Benennen | nur der erkannte Text geht an das Sprachmodell (strukturierte JSON-Antwort): Dokumentdatum, Absender, Betreff, sicher ja/nein |
| 4. Umbenennen | wenn sicher: umbenennen, nie überschreiben (bei gleichem Namen ` (2)`), Zeile ins Protokoll `daten/umbenennungen.csv` (für `undo`) |
| Unklar | Datei bleibt liegen, daneben eine `.txt` mit dem Grund, optional eine ntfy-Meldung. Kein erneuter Versuch, solange die Datei unverändert ist |
| Fehler | API nicht erreichbar, Rate-Limit oder überlastet: der nächste Durchlauf versucht es erneut. Andere Fehler betreffen nur diese eine Datei |

**Dateiname:** `JJJJ-MM-TT Absender Betreff.pdf`

- **Datum:** Brief-, Bescheid- oder Rechnungsdatum aus dem Text. Fehlt es oder liegt es nach dem Scan-Datum, gilt das Scan-Datum.
- **Absender:** kurz und wiedererkennbar. Firmen, Versicherungen und Praxen nur mit dem prägenden Namen, ohne Rechtsform und Branchenwort („Procar Automobile GmbH & Co. KG“ → „Procar“), Ärzte mit Titel („Dr. Müller“), Behörden, Kassen, Banken und Kliniken mit Ort („Finanzamt Musterstadt“). Gängige Abkürzungen werden genutzt (TK, AOK, Kfz, AGB …).
- **Betreff:** Dokumentart und wichtigstes Merkmal, 2 bis 6 Wörter, ohne Nummern, Beträge oder Namen.

Die Regeln stehen als Anweisung an das Modell in [dienst.py](dienst.py) (`ANWEISUNG`) und lassen sich dort anpassen.

## Voraussetzungen

- Linux-Rechner oder NAS mit Docker und `docker compose`
- ein Schlüssel für die [Claude-API](https://console.anthropic.com) oder einen OpenAI-kompatiblen Anbieter (eigener Schlüssel nur für diesen Dienst, mit monatlichem Ausgabelimit); für ein lokales Modell kein Schlüssel
- ein Scanner, der Dateien wie `20261007_185514_Report_0001.pdf` ablegt. Andere Namensmuster: `ROHSCAN_MUSTER` setzen (regulärer Ausdruck, die ersten drei Gruppen sind Jahr, Monat, Tag)
- optional ein [ntfy](https://ntfy.sh)-Kanal für Meldungen aufs Handy

## Einrichtung

1. Repo in einen Ordner auf dem Docker-Rechner holen (`git clone` oder als ZIP).
2. **Benutzer:** am besten ein eigener Benutzer, der nur auf den Scan-Ordner schreiben darf. Seine Nummern mit `id -u <name>` und `id -g <name>`.
3. **`.env`** aus [.env.example](.env.example) anlegen: Pfad zum Scan-Ordner und die Benutzernummern.
4. **Geheimnisse** in den Unterordner `geheim/` (bleibt lokal, steht in `.gitignore`):
   - `geheim/anthropic.key`: der Claude-API-Schlüssel als einzige Zeile, oder
   - `geheim/api.key`: der Schlüssel des OpenAI-kompatiblen Anbieters (z. B. Hetzner Inference Token)
   - `geheim/ntfy.url` (optional): die ntfy-Adresse `https://…`

   Rechte so setzen, dass nur der Dienst-Benutzer (und Admins) sie lesen können, z. B. `chown -R <name> geheim && chmod 700 geheim && chmod 600 geheim/*`.
5. Bauen, testen, starten:
   ```bash
   mkdir -p daten && chown <name> daten
   docker compose build
   docker compose run --rm scans-benennen probe       # zeigt Vorschläge, benennt nichts um
   docker compose run --rm scans-benennen ntfy-test   # optional: Testmeldung
   docker compose up -d
   docker logs --tail 20 scans-benennen               # "Scan-Dienst gestartet …"
   ```

**QNAP (Container Station):** Ordner unter `/share/Container/scans-benennen` anlegen, per SSH als Admin mit `sudo` arbeiten. Rechte auf Unterordner einer Freigabe gibt es in QTS nur mit „Erweiterte Ordnerberechtigungen“; ohne sie sieht der Container trotzdem nur den eingebundenen Scan-Ordner.

## Betrieb

| Aufgabe | Wie |
| --- | --- |
| Läuft er? | `docker logs --tail 40 scans-benennen`; Zeilen `OK …` bzw. `UNKLAR …` |
| Ein Durchlauf von Hand | `docker compose run --rm scans-benennen einmal` (oder `probe`, ohne Umbenennen) |
| Rückgängig | `docker exec scans-benennen /app/venv/bin/python /app/dienst.py undo 2026-11-14T16:00` dreht alle Umbenennungen ab diesem Zeitpunkt zurück; ohne Zeitpunkt alle |
| Unklaren Scan neu versuchen | Eintrag aus `daten/zustand.json` löschen oder die Datei einmal öffnen und speichern |
| Einstellungen ändern | `docker-compose.yml` anpassen, `docker compose up -d` |
| Neue Version | `git pull`, dann `docker compose up -d --build` |
| Update | Das Image wird lokal gebaut, Watchtower & Co. finden dafür nichts. Ist es älter als 90 Tage (`UPDATE_TAGE`), meldet der Dienst per ntfy „Update fällig“, danach alle 30 Tage. Dann: `docker compose build --pull && docker compose up -d` |

## Anbieter

| `ANBIETER` | `API_BASE` | `MODELL` (Beispiel) | Schlüssel | Daten |
| --- | --- | --- | --- | --- |
| `anthropic` (Standard) | – | `claude-opus-5-5` | `geheim/anthropic.key` | Anthropic, USA |
| `openai` | `https://inference.hetzner.com/v1` | `zai-org/GLM-5.3-Flash` | `geheim/api.key` | Hetzner, Rechenzentren in der EU, keine Speicherung von Anfragen |
| `openai` | `http://172.17.0.1:11434/v1` (Ollama auf dem Docker-Rechner) | `qwen3:4b` | keiner | bleiben im Haus |
| `openai` | jede andere OpenAI-kompatible Adresse (STACKIT, OVH, Mistral, IONOS, LM Studio, llama.cpp) | je Anbieter | `geheim/api.key` | je Anbieter |

- Umstellen: in `docker-compose.yml` die vorbereiteten Zeilen einschalten, dann `docker compose up -d --build`.
- Verfügbare Modelle zeigt `docker compose run --rm scans-benennen modelle`.
- Vergleich mit den bisherigen Namen: `docker compose run --rm scans-benennen vergleich 20` lässt die letzten 20 Umbenennungen neu vorschlagen und zeigt Abweichungen (benennt nichts um). Schon wegsortierte Scans findet er nach Dateinamen, wenn ihr Ablageordner schreibgeschützt unter `/suche` eingehängt ist.
- Bewährt (Vergleich 12/2026 gegen Opus): `MODELL: zai-org/GLM-5.3-Flash` mit `ZWEITES_MODELL: zai-org/GLM-5.3`. Datum und Absender stimmten immer, Betreffe sind etwas anders formuliert. Kolibri 1 (seit 12/2026 umbenannt in Bienenelfe, Alias Kolibri bis 16.02.2027) klang sicher, lag aber öfter falsch.
- Vorher mit `probe` prüfen, ob die Vorschläge taugen: kleine Modelle halten sich schlechter an die Regeln (Abkürzungen, Absender ohne Rechtsform) und lassen sich leichter vom Scan-Text beeinflussen.
- Die API muss Chat Completions mit `response_format` vom Typ `json_schema` verstehen. `EFFORT` geht als `reasoning_effort` mit; versteht ein Server das nicht, `EFFORT: ""` setzen.
- Hetzner: Inference Token in der [Hetzner Console](https://console.hetzner.com) in einem eigenen Projekt anlegen, Verbrauchslimit niedrig (z. B. 2 €).

### Einstellungen (in `docker-compose.yml`)

| Variable | Standard | Bedeutung |
| --- | --- | --- |
| `ANBIETER` | `anthropic` | `anthropic` oder `openai` (OpenAI-kompatible API) |
| `API_BASE` | – | Adresse der OpenAI-kompatiblen API, nur bei `openai` |
| `MODELL` | `claude-opus-5-5` | günstiger: `claude-haiku-5-5`; bei `openai` Pflicht |
| `EFFORT` | `low` | Denkaufwand des Modells; leer = nicht senden |
| `ZWEITES_MODELL` | – | meldet `MODELL` „unsicher“, wird dieses Modell noch einmal gefragt (z. B. `zai-org/GLM-5.3` nach `zai-org/GLM-5.3-Flash`); bleibt es unsicher, bleibt die Datei liegen |
| `ZWEITER_EFFORT` | `medium` | Denkaufwand beim zweiten Versuch |
| `INTERVALL` | 15 | Sekunden zwischen zwei Durchläufen |
| `RUHEZEIT` | 15 | so lange muss eine Datei unverändert sein |
| `SEITEN` | 2 | so viele Seiten werden gelesen |
| `MAX_MB` | 200 | größere PDFs werden nicht gelesen |
| `MAX_ZEICHEN` | 30000 | höchstens so viel Text geht an die API |
| `NTFY_ERFOLG` | 0 | 1 = auch erfolgreiche Umbenennungen melden |
| `UPDATE_TAGE` | 90 | ab diesem Image-Alter „Update fällig“ |
| `ROHSCAN_MUSTER` | `^(\d{4})(\d{2})(\d{2})_(\d{6})_Report_(\d{4})\.pdf$` | Dateinamen des Scanners |
| `DOKUMENTE` | 1 | 1 = auch andere PDFs direkt im Scan-Ordner benennen, Unterordner nur Rohscans (nicht: schon `JJJJ-MM-TT …pdf`, Namen mit `.`, `~`, `_`, `@`, `#` am Anfang). Ohne Datum im Inhalt gilt das Änderungsdatum der Datei. 0 = nur Rohscans |

## Sicherheit

| Bereich | Maßnahme |
| --- | --- |
| Container | läuft nie als root; Dateisystem nur lesbar, beschreibbar nur `/tmp` (tmpfs) und die Mounts; keine Capabilities, `no-new-privileges`, Grenzen für Prozesse, Speicher und CPU; keine offenen Ports |
| Eingaben | nur Rohscan-Namen bzw. noch nicht benannte PDFs, keine Symlinks; leere, Nicht-PDF- und zu große Dateien werden nicht gelesen, sondern als unklar gemeldet |
| Prompt-Injection | der Scan-Text gilt laut Anweisung nur als Material; versucht er Vorgaben zu machen, ist das Ergebnis „unsicher“. Die Antwort wird auf Form und Typen geprüft |
| Dateiname | Längen begrenzt; Pfadzeichen, Steuer- und unsichtbare Unicode-Zeichen werden entfernt; der neue Name bleibt im selben Ordner und überschreibt nie |
| `undo` | dreht nur Zeilen zurück, deren Ordner im Scan-Ordner liegt und deren alter Name auf `.pdf` endet |

## Kosten und Datenschutz

- Pro Scan etwa 3.000 Eingabe- und wenige hundert Ausgabe-Token: mit `claude-opus-5-5` rund 1–2 Cent, mit `claude-haiku-5-5` deutlich weniger. Bei der Hetzner Inference API (`GLM-5.3-Flash`: 0,10 € je Mio. Eingabe-, 0,40 € je Mio. Ausgabe-Token, Stand 12/2026) unter 0,1 Cent.
- Das PDF verlässt den Rechner nicht, nur der erkannte Text der ersten Seiten. Der enthält Namen, Adressen und bei Arztunterlagen Gesundheitsdaten. Laut Anthropic werden API-Daten standardmäßig nicht zum Training verwendet. Hetzner speichert laut eigener Aussage weder Anfragen noch Antworten und trainiert nicht damit. Mit einem lokalen Modell verlässt gar nichts das Haus.
- ntfy-Meldungen enthalten nur den Rohdateinamen und den Grund, keine Dokumentinhalte.

## Lizenz

[MIT](LICENSE)
