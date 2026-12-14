# Eilwacht – Entwicklerdokumentation

Stand: 2026-10-20 (Projektstart). Vor größeren Arbeiten lesen.

## 1. Ziel und Umfang

Eilwacht bringt die Tagesschau in Home Assistant – als Auslöser für Automationen, nicht als Nachrichtenleser:

1. **Eilmeldungen** – Event-Entity, Binärsensor „Eilmeldung aktiv“, Sensor „letzte Eilmeldung“.
2. **Regionalnachrichten** je Bundesland und Ressort – Event je neue Meldung.
3. **Stichwortwächter** auf beiden Quellen (z. B. „Warnstreik“, „S-Bahn“, „Stuttgart“).
4. **Blueprint** für Push und Sprachausgabe mit Ruhezeiten.

**Bewusst nicht:** allgemeines RSS (kann `feedreader` im Kern), andere Sender (ZDF, Dlf, SWR, n-tv haben kein maschinenlesbares Eilmeldungs-Kennzeichen, geprüft 2026-10-03), offizielle Warnungen (NINA und DWD sind im Kern). Keine Volltexte. Bilder nur als Adresse eines kleinen Vorschaubilds mit Bildnachweis – kein Herunterladen, kein Symbolbild der Entität (entity_picture). (Gelockert am 2026-11-06 durch den Inhaber, vorher „keine Volltexte und Bilder“.)

## 2. Datenquellen – verifizierte Eigenheiten (geprüft 2026-10-20)

### `https://www.tagesschau.de/json/headerapp` (inoffiziell)

- Interner Endpunkt der Website, nicht dokumentiert. Antwort ≈ 6 KB, `Cache-Control: max-age=30`.
- Ohne laufende Eilmeldung nur der Schlüssel `liveStream`. **`breakingNews` fehlt dann ganz** – kein leeres Array.
- Während einer Eilmeldung (**verifiziert 2026-10-21**, echte Aufnahme in `tests/fixtures/headerapp_breaking.json`): Die Antwort enthält dann **nur** `breakingNews` (kein `liveStream`), eine Liste mit `id` (UUID), `headline`, `text`, `url`, `date` und zusätzlich `linkText` ("Eilmeldung"). `url` ist relativ und zeigt auf eine eigene Seite (`/eilmeldung/eilmeldung-9580.html`), nicht auf den Artikel. `date` ist Anzeigetext „Stand: 21.10.2026 11:25 Uhr“, kein ISO-Zeitstempel. `text` endete mit ` 
` (wird getrimmt). Damit bestätigt sich, was der Telegram-Eilbot ([Brawl345/tagesschau-eilbot](https://github.com/Brawl345/tagesschau-eilbot), `handler/check.go`) annimmt; laut Eilbot steht die neueste Eilmeldung zuerst und `text` kann leer sein.
- Ein fester Abfrageabstand ist nirgends dokumentiert; der Eilbot nutzt 60 s.

### `https://www.tagesschau.de/api2u/…` (dokumentiert von [bundesAPI](https://github.com/bundesAPI/tagesschau-api))

- `/api2u/homepage/` antwortet mit **308** auf `/api2u/homepage` (ohne Schrägstrich) → direkt ohne Schrägstrich abfragen.
- `homepage`: Schlüssel `news` (10 Meldungen), `regional`, `newStoriesCountLink`, `type`. Antwort ≈ 0,5 MB.
- `news`: zusätzlich `nextPage`; ≈ 300 Meldungen, ≈ 1,2 MB. `news?regions=1` ≈ 0,2 MB, `Cache-Control: max-age≈250`.
- Jede Meldung hat `breakingNews` (bool; in `news` teils `null`), `sophoraId`, `externalId`, `title`, `topline`, `firstSentence`, `date` (mit Offset), `detailsweb`, `shareURL`, `ressort`, `regionId`, `regionIds`, `tags`, `updateCheckUrl`, `type`. `teaserImage` (in allen Fixtures vorhanden) mit `copyright`, `alttext`, `title`, `type` und `imageVariants` (Adressen auf `images.tagesschau.de`, Schlüssel `1x1-144`, `1x1-256`, `1x1-432`, `1x1-640`, `1x1-840`, `16x9-256` … `16x9-1920`). headerapp-Eilmeldungen haben kein Bild.
- `regions`: 1–16 alphabetisch (1 BW, 2 BY, 3 BE, 4 BB, 5 HB, 6 HH, 7 HE, 8 MV, 9 NI, 10 NW, 11 RP, 12 SL, 13 SN, 14 ST, 15 SH, 16 TH), kommagetrennt kombinierbar. Bundesweite Meldungen haben `regionId` 0 bzw. `null`.
- `shareURL` regionaler Meldungen zeigt oft auf den Landessender (z. B. sr.de), `detailsweb` auf tagesschau.de.
- **Bedingungen:** „Die Nutzung der Inhalte für den privaten, nicht-kommerziellen Gebrauch ist gestattet, die Veröffentlichung hingegen nicht“ (ausgenommen CC-Inhalte). „Es ist unzulässig, mehr als 60 Abrufe pro Stunde zu tätigen.“
- Der ioBroker-Adapter ([ticaki/ioBroker.tagesschau](https://github.com/ticaki/ioBroker.tagesschau), 127 Installationen) liest Eilmeldungen seit 0.6.0 aus `homepage` (`news` + `regional`, `breakingNews === true`).

### Übertragung

Kein ETag, kein `Last-Modified` – bedingte Abfragen wie bei Streckenwacht gehen nicht. Alle drei Endpunkte komprimieren (Brotli, gzip; aiohttp fragt gzip von selbst an). Mit gzip: `headerapp` ≈ 2,5 KB, `homepage` ≈ 100 KB, `news?regions=1` ≈ 33 KB. Beim Abfrageplan unten sind das zusammen ≈ 7 MB am Tag.

### Abfrageplan (Entwurf)

| Quelle | Abstand | Zweck | api2u-Abrufe/h |
| --- | --- | --- | --- |
| `headerapp` | 1 min | Eilmeldungen, schnell | – |
| `homepage` | nur bei Ausfall von `headerapp`, dann 2 min | Ausweichquelle für Eilmeldungen | 0 (30) |
| `news?regions=…` | 15 min | Regionalnachrichten, Stichworte | 4 |

Ein Coordinator je Endpunkt für alle Config-Entries – sonst vervielfacht jeder weitere Eintrag die Abrufe.

## 3. Entscheidungen

### Aufbau in Home Assistant

- **Ein Eintrag** „Eilwacht“ (`single_config_entry`), ohne Einstellungen. Gerät „Eilwacht“: `event` Eilmeldung (`breaking_news`), `binary_sensor` Eilmeldung aktiv, `sensor` Letzte Eilmeldung (bleibt nach dem Ende und über Neustarts erhalten), `button` Bericht für Fehlermeldung (Diagnose).
- **Unter-Einträge** „Nachrichtenwächter“ (`watch`): Name, Bundesländer (`0` = bundesweit, nur Meldungen ohne Bundesland), Stichworte. Gerät je Wächter: `event` Neue Meldung (`news`), `sensor` Letzte Meldung, `sensor` Meldungen (24 h).
- **Übersicht im Formular „Nachrichtenwächter ändern“** (seit 2026-11-08, Leitlinie des Inhabers: jedes Zahnrad zeigt oben kurz, was eingerichtet ist): Platzhalter `{summary}` aus `watch.settings_summary` (rein Python) – Bundesländer und ob bundesweit dabei ist, Stichworte, Ausschlüsse, aus den **gespeicherten** Einstellungen (auch nach einem Eingabefehler). Die Textbausteine stehen als Übersetzungen unter `selector.watch_summary` (wie bei Einspeisewacht der einzige Ort, an dem ein Flow übersetzte Texte für Platzhalter findet), in der Sprache von `hass.config.language`. Stichworte werden für Markdown maskiert (`*streik`). Feste Zeilen (Ereignis, Sensoren, Blueprint, Eilmeldungen am Gerät „Eilwacht“, still Neulernen nach dem Ändern) stehen direkt in der Beschreibung. Der Haupteintrag hat kein Zahnrad (keine Einstellungen), das Hinzufügen-Formular keine Übersicht.
- **Coordinators:** `BreakingCoordinator` (headerapp jede Minute, homepage nur solange headerapp ausfällt, dann alle 2 Minuten – nie beide zugleich, weil eine headerapp-Eilmeldung auf `/eilmeldung/…` statt auf den Artikel verweist und sonst doppelt gemeldet würde) und `NewsCoordinator` (eine Abfrage für alle Bundesländer aller Wächter, eine bundesweite nur bei Bedarf). Nur ein `NewsCoordinator`, wenn es Wächter gibt.
- **Nichts doppelt, nichts verpasst:** Die gesehenen Meldungen jedes Trackers stehen im Store `eilwacht.seen` (`seen.py`). Nach einem Neustart wird nachgemeldet, was seitdem erschien (veröffentlicht ab Speicherzeit minus 1 Stunde, weil „Stand“-Zeiten vor dem Erscheinen liegen). Lag der letzte Stand mehr als 6 Stunden zurück, oder wurden Bundesländer/Stichworte eines Wächters geändert (Fingerprint), wird still gelernt. Nachgeholte Events feuern erst nach dem ersten geschriebenen Zustand der Entität (`_after_first_state`), sonst fielen sie unter den Neustart-Filter der Blueprints („von nichts“).
- **Repairs:** headerapp nach 30 Fehlversuchen in Folge, news nach 2.
- **SD-Karten schonen** (viele HA-Instanzen laufen auf einem Raspberry Pi): Eigene Dateien schreibt Eilwacht nur in `.storage/eilwacht.seen` – binnen 10 Minuten nach neuen Meldungen, sonst höchstens alle 3 Stunden (nur der Zeitstempel für die Rückkehr nach einem Absturz) und beim Beenden – und in `.storage/eilwacht.breaking_sample` nur bei einer Eilmeldung. `Store.async_delay_save` verschiebt einen anstehenden Schreibvorgang bei jedem Aufruf, deshalb ruft `SeenStore` ihn nur auf, wenn früher geschrieben werden muss. In der Datenbank landen nur echte Zustandsänderungen (Coordinator `always_update=False` für Eilmeldungen; unveränderte Zustände speichert HA nicht). „Meldungen (24 h)“ hat bewusst keine `state_class` – Langzeitstatistik legte alle 5 Minuten und stündlich Zeilen an, für einen Wert, der selten wechselt.
- **Einheiten übersetzen:** `unit_of_measurement` in `strings.json` übersetzt die Oberfläche („0 Meldungen“); im State und in der API steht dagegen die englische Standardsprache („items“). Nicht nach dem State beurteilen (Irrtum in 0.1.0).
- **Liste der letzten Meldungen** (seit 2026-11-06, Wunsch des Inhabers fürs Dashboard): „Letzte Eilmeldung“ und „Letzte Meldung“ je Wächter tragen das Attribut `recent` (`recent.py`, rein Python): höchstens `RECENT_LIMIT` = 5 Einträge, neueste zuerst, je `title`, `url`, `published` (ISO), `image`, `image_copyright`, `image_alt` (siehe Vorschaubild), bei Wächtern `keywords` (leer ohne Stichworte) – bei beiden gleich gebaut, damit eine Dashboard-Vorlage für beide passt. **Jeder Eintrag hat immer alle Schlüssel** (`ENTRY_KEYS`, fehlende als `None`, auch beim Wiederherstellen und beim Start aus einem 0.2.x-Zustand): Die Markdown-Karte von HA wertet Vorlagen streng aus, ein fehlender Schlüssel leert die ganze Karte (Fehler in 0.3.0, behoben in 0.3.1). `tests/test_readme.py` rendert die README-Karte deshalb mit `StrictUndefined`. Gleich ist ein Eintrag über den Artikelpfad wie `NewsItem.key` (ohne URL über den Titel). Eilmeldungen: jede vom Sensor gezeigte Eilmeldung kommt nach oben (`add_recent`, Reihenfolge des Erscheinens); eine geänderte Schlagzeile einer laufenden Eilmeldung ändert nichts, wie beim Zustand (der Tracker meldet jede Eilmeldung einmal). Wächter: nach jedem Abruf die 5 neuesten Treffer mit der bisherigen Liste zusammengeführt (`merge_recent`, nach `published`); der aktuelle Eintrag ersetzt den gespeicherten (geänderte Schlagzeile), Treffer außerhalb des Abruffensters bleiben, bis neuere sie verdrängen. **Nicht im Recorder** (`_unrecorded_attributes`; die neueste Meldung steht dort schon). **Über Neustarts** mit dem Zustand der Entität (`RestoreEntity`, `core.restore_state`, das HA ohnehin alle 15 Minuten und beim Beenden schreibt – keine eigene Datei, kein zusätzlicher Schreibvorgang; nach einem Absturz fehlen höchstens Einträge der letzten 15 Minuten). Der Wächter-Sensor speichert dazu seinen Fingerprint (`extra_restore_state_data`); nach dem Ändern des Wächters beginnt die Liste neu. Zustände aus 0.2.x ohne Liste: Die Eilmeldungsliste beginnt mit der wiederhergestellten Eilmeldung. Nebenbei behoben: Nachgeholte Eilmeldungen eines Neustarts erschienen im Sensor nicht, wenn er schon eine ältere wiederherstellte.
- **Vorschaubild** (seit 2026-11-06, Entscheidung des Inhabers): aus api2u `teaserImage` nur die **Adresse** einer kleinen Variante (`IMAGE_VARIANTS`: `1x1-144`, sonst `1x1-256`, sonst `16x9-256`, nur `https://`; sonst keine) samt `copyright` und `alttext` (`parse_teaser_image`, fehlende oder kaputte Felder ergeben `None`). Als `image`, `image_copyright`, `image_alt` in `item_attributes` (Events, Sensoren, Diagnose) und in jedem Eintrag von `recent`. Eilwacht lädt nie ein Bild herunter und setzt kein `entity_picture` (das ersetzte überall in der Oberfläche das Symbol, ohne Bildnachweis). Erst der Browser lädt das Bild von `images.tagesschau.de`, wenn eine Karte es zeigt; die README verlangt dabei den Bildnachweis. Eilmeldungen aus headerapp haben kein Bild, nur die Ersatzquelle homepage.
- **Echte Eilmeldung festhalten:** `sample.py` speichert die letzte headerapp-Antwort mit Eilmeldung (Store `eilwacht.breaking_sample`); sie steht im Diagnose-Download.
- **Bericht für Fehlermeldung** (seit 2026-11-05, in allen Wachten gleich, Entscheidung des Inhabers: Schaltfläche statt Aktion; Vorlage Wärmewacht `229ffdf`): Schaltfläche `issue_report` (Kategorie Diagnose, Gerät „Eilwacht“, bewusst keine Coordinator-Entität, damit sie verfügbar bleibt, wenn tagesschau.de ausfällt) zeigt `issue_report.build` als Benachrichtigung zum Kopieren. Der generische Teil (`issue_report.py`) ist der von Wärmewacht mit drei rückwärtsverträglichen Ergänzungen: `endpoints` (Zustand je Abruf statt Quell-Entitäten; Eilwacht hat keine), `settings_lines` (Positivliste statt aller Optionen) und Reparaturhinweise der ganzen Domain bei nur einem Eintrag (die IDs hier tragen keine Eintrags-ID). Inhalt hier (`button.py`): Zahl der Wächter, laufenden Eilmeldungen, abgerufenen Meldungen, Datum der aufgezeichneten Eilmeldung; headerapp/homepage/news mit Fehlversuchen in Folge und letztem Fehler (`_FailureTracking.error`, gekürzt auf 160 Zeichen); je Wächter Bundesländer und **Anzahl** Stichworte/Ausschlüsse – nie Name oder Stichworte (Freitext, oft Orte), nie Schlagzeilen. Anlass: Nutzer wollen die Diagnose-Datei nicht posten, weil HA ihr u. a. die Liste aller Custom Integrations voranstellt. Die Diagnose-Datei bleibt für Fälle, in denen der Bericht nicht reicht (vor allem `recorded_sample`); README erklärt unter „Fehler melden“, was darin steht. Die Demo zeigt keine Diagnose-Entitäten und baut den Bericht nicht nach.

- Gleiche Grundarchitektur wie Streckenwacht: UI-Config-Flow, `DataUpdateCoordinator`, async, `async_get_clientsession(hass)`, reine Logik ohne HA-Importe, Fehler pro Quelle über Repairs.
- **Kein gemeinsames Python-Paket mit Streckenwacht.** Ein PyPI-Paket als `requirements` wäre eine weitere Veröffentlichung mit eigener Versionierung; die Überschneidung (Coordinator-Gerüst, Event-Muster) ist dafür zu klein. Muster werden übernommen, nicht geteilt.
- README nur auf Deutsch (Zielgruppe ist deutschsprachig; Streckenwacht pflegt zwei vollständige READMEs à ≈ 29 KB). Ein kurzer englischer Absatz für das HACS-Verzeichnis genügt.
- Projektstand und Versionsgeschichte stehen in `CHANGELOG.md`, nicht in `CLAUDE.md`.
- **Manifest-Kategorien** (seit 2026-11-05, Commit `f7f38f2`, Version 0.2.2): `["news_social_media"]` für die Integrationsübersicht von HA 2026.11 (Werte laut <https://contributors.home-assistant.io/core/integrations/categories/>). Entschieden am 2026-10-27 nach dem Vorbild der Core-Integration `feedreader`; `weather_alerts.public_warnings` passt nicht, weil Eilmeldungen keine amtlichen Warnungen sind. hassfest kennt den Schlüssel erst ab 2026.11.0.

## 4. Risiken, Lizenzen, Recht (keine Rechtsberatung)

- **Fixtures:** Das Repo ist öffentlich, Tagesschau-Inhalte dürfen nicht veröffentlicht werden. Ins Repo kommen nur Antworten, die `tools/fetch_fixtures.py` bereinigt hat (Fließtext → „Text n“, Listen gekürzt); `tests/test_fixtures.py` prüft das. Rohdaten nur in `raw/` (ignoriert).
- **Inoffizieller Endpunkt:** `headerapp` kann jederzeit wegfallen → `homepage` als Ausweichquelle, Ausfall über Repairs melden.
- **Kein zentraler Dienst:** Jede HA-Instanz fragt selbst ab (privater Gebrauch). Kein Proxy, kein Bot, keine Weiterverteilung.
- **Quellenangabe** „Quelle: tagesschau.de“ als `attribution` an allen Entities.
- **Name:** DPMAregister-Basisrecherche am 2026-10-20 ohne Treffer für `eil?wacht` und `eil?watch` (nationale, Unions- und internationale Marken). GitHub-Organisation `eilwacht` gehört dem Projekt.
- **Marke:** Nichts, was nach Tagesschau oder ARD aussieht – kein Tagesschau-Blau, kein nachgebauter „Eilmeldung“-Balken.
- **Demo** (`docs/demo/`, GitHub Pages, seit 2026-11-03): nur **erfundene** Meldungen (Musterstadt, Beispielhausen, schrullige Ereignisse; echte Orte wie Stuttgart nur mit offensichtlich erfundenen Ereignissen), Links auf `example.invalid`, keine echten oder nachempfundenen Schlagzeilen, keine Tagesschau-Optik, Hinweis „kein Angebot der ARD oder der Tagesschau“ auf der Seite. Die Ansage beginnt dort mit „Eilmeldung:“ statt mit dem Blueprint-Standard „Eilmeldung der Tagesschau:“ (keine erfundene Schlagzeile unter fremdem Namen).

## 5. Arbeitsweise

- Fixtures: `uv run tools/fetch_fixtures.py`; eine einzelne Rohdatei (z. B. aus dem Webarchiv): `uv run tools/fetch_fixtures.py --from DATEI NAME`.
- **Quellen-Check:** `uv run tools/source_check.py` prüft alle drei Endpunkte (Bericht nur mit Zahlen, keine Inhalte) mit dem echten Code; läuft montags per `.github/workflows/source-check.yml`, öffnet bei Problemen ein Issue (Label `quellen-check`), kommentiert ein offenes und schließt es, sobald alles wieder geht. Zeitgesteuerte Workflows laufen nur von `main` und schlafen nach 60 Tagen ohne Repo-Aktivität ein.
- Tests: `uv run pytest`; Lint: `uv run ruff check .` und `uv run ruff format .`.
- **Demo** (Vorbild Streckenwacht/Tarifwacht): `https://eilwacht.github.io/integration/`, Quelle „GitHub Actions“, Workflow `.github/workflows/pages.yml` bei Änderungen auf `main` (legt die Seite an die Wurzel, schreibt `../../custom_components/eilwacht/` auf `./` um). `tools/make_demo.py` schickt die erfundenen Meldungen als Rohdaten im Format der Schnittstelle durch den Code der Integration (`parse_api2u`/`parse_headerapp`, `Watch`, `KeywordFilter`, `NewItemTracker`, `count_since`, `item_attributes`) und schreibt `docs/demo/data/demo.json` sowie Beispiele für den Selbsttest (`selftest.json`). **Der Stichwort-Tester ist ein JS-Nachbau von `KeywordFilter` und `Watch.match`** in `docs/demo/index.html` – bei jeder Änderung an `keywords.py`/`watch.py` mitziehen, `uv run tools/make_demo.py` laufen lassen und `…/docs/demo/?selftest=1` öffnen (Seitentitel „selftest ok (N)“). Ebenfalls nachgebaut: die Texte der drei Blueprints samt Ruhezeiten (Titel der Push-Nachrichten deutsch und englisch als `title`/`title_en`, die Seite zeigt den der gewählten Sprache; Wächter-Titel „Eilwacht · <Wächter>: <Dachzeile>“ wie `neue_meldung_push.yaml` bei mehreren Wächtern – die Demo hat zwei –, sonst „Eilwacht: <Dachzeile>“, `watch_push_title` in `make_demo.py`). Das Attribut `recent` rechnet `make_demo.py` mit `add_recent`/`merge_recent` wie die Sensoren; die Seite zeigt es in der Attributansicht der Geräte (`yaml()` kann Listen von Objekten) und in der Karte „Nachrichten“, einem JS-Nachbau der README-Karte „Die letzten Meldungen als Liste“ (`recentCard`: Makros `vor` und `liste`, Tabelle mit Bild links, `colspan="2"` ohne Bild; bei Änderungen an der README-Karte mitziehen). **Vorschaubilder nur als Platzhalter:** `make_demo.py` gibt jeder zweiten erfundenen Meldung `image: "placeholder:<id>"`, `image_copyright: "Beispiel"`, `image_alt: "Beispielbild"` (nach dem Parser, weil der nur `https://` annimmt); die Seite zeichnet daraus ein Kästchen „Beispielbild“ und lädt nie eine Bildadresse. Eilmeldungen haben dort wie in headerapp kein Bild. Symbole eingebettet (`docs/demo/icons.js`), zur Laufzeit keine Anfrage an Dritte.
- Branches wie bei Streckenwacht: entwickelt wird auf `dev`, `main` nur für Releases.
- Release: Version in `manifest.json`, `const.py`, `pyproject.toml` anheben, `uv lock`, auf `dev` pushen, CI abwarten, `main` vorspulen, Release-Notes in `docs/release-notes/vX.md`, Tag `vX` pushen (Checkliste in `CLAUDE.md`, Abschnitt „Release“). Der Workflow „Release“ (`.github/workflows/release-asset.yml`) prüft Tag, `main` und Notes, baut `eilwacht.zip` und legt das Release mit `GITHUB_TOKEN` an, immer regulär, nie als Vorabversion. Verfasser ist so `github-actions[bot]`: Als GitHub das Konto des Inhabers im November 2026 sperrte, verschwanden alle Releases, die dieses Konto angelegt hatte, und HACS bot keine Updates mehr an.

### GitHub-Einstellungen (Stand 2026-10-21)

Nicht aus dem Code ablesbar, deshalb hier festgehalten:

- **Repo:** Secret Scanning mit Push-Schutz, Dependabot-Warnungen und -Sicherheitsupdates, CodeQL (Standard-Setup: Python, JavaScript, Actions), vertrauliche Meldung von Sicherheitslücken (`SECURITY.md`). Branches nach dem Mergen löschen.
- **Rulesets:** „main schützen“ (kein Löschen, kein Force-Push, Pflicht-Checks `test`, `hassfest`, `compat`, keine Ausnahmen) und „Release-Tags schützen“ (`v*`: nicht löschen, nicht verschieben).
- **Actions:** nur GitHub-eigene Actions plus `astral-sh/setup-uv`, `home-assistant/actions/*`, `hacs/action`; Workflow-Token standardmäßig nur lesend; CI-Läufe aus fremden Pull Requests brauchen immer eine Freigabe. Eine neue Action im Workflow muss dort erst erlaubt werden (*Settings → Actions → General*).
- **Bewusst aus:** „Unveränderliche Releases“ – der Workflow „Release“ muss die ZIP eines bestehenden Release ersetzen können (Reparatur, Nachreichen).
- **Organisation:** Drittanbieter-Apps eingeschränkt, feingranulare Tokens nur mit Freigabe und Ablaufdatum.

## 6. Offene Fragen

- **Kennzeichnet `homepage` Eilmeldungen überhaupt mit `breakingNews`?** Bei der ersten echten Eilmeldung (2026-10-21, 11:25 Uhr) wurde `homepage` noch alle 10 Minuten abgefragt, ein zweites Event gab es nicht. Seit 0.1.0 dient `homepage` nur noch als Ersatz bei Ausfall von `headerapp` (Abschnitt 3), deshalb ist die Frage nur noch für diesen Fall wichtig.
- **Gibt es regionale Eilmeldungen** (`breakingNews` in `regional` bzw. `news?regions=`)? Bisher keine gesehen.
- **Wie oft gibt es Eilmeldungen?** Im Webarchiv (Juli–Oktober 2026, etwa zwei Aufnahmen pro Tag) keine; in Eilwacht die erste am 2026-10-21, rund 31 Minuten in `headerapp` sichtbar.

## 7. Erledigte Fragen

- **HA-Mindestversion:** 2026.3 (Brand-Bilder im Integrationsordner), in der CI mit dem Job `compat` geprüft.
- **Format laufender Eilmeldungen:** am 2026-10-21 an einer echten Eilmeldung verifiziert (Abschnitt 2, Fixture `headerapp_breaking.json`).
- **Bekanntmachen:** simon42 Community (Showroom, 2026-10-22); HACS-Standardliste beantragt am 2026-10-26, aufgenommen am 2026-11-02 ([hacs/default#12711](https://github.com/hacs/default/pull/12711)); README seitdem mit Installation über die HACS-Suche. Home-Assistant-Forum (englisch) später – die Inhalte sind rein deutsch.
