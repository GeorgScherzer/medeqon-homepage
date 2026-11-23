# medeqon Website — Projekt- & Arbeitsanleitung

**Diese Datei ist zweierlei:**
1. Eine **Anleitung für Georg**, wie er später mit Claude Änderungen an der Website macht (Teil A).
2. Eine **vollständige technische Referenz**, damit sich eine neue Claude-Sitzung sofort auskennt (Teil B).

> **Für eine neue Claude-Sitzung:** Bitte zuerst diese Datei komplett lesen, danach `build.py`.
> Alle Änderungen laufen über die Quellen (`build.py`, die `*.json`-Dateien, `styles.css`,
> `content/*.html`) — **niemals** direkt in den fertigen HTML-Dateien. Danach `python3 build.py`
> ausführen und die geänderten Dateien ins Repo schreiben. Georg committet + pusht.

---

## TEIL A — So arbeitest du (Georg) mit Claude

### 1. Neue Sitzung starten
> **Ordner seit 23.11.2026:** Unterlagen in `C:\Users\georg\OneDrive - medeqon GmbH\medeqon\`,
> Repo in `C:\Users\georg\Documents\GitHub\medeqon-homepage\`. Den alten Pfad
> `C:\Users\georg\OneDrive\Dokumente\medeqon\` nicht mehr verbinden.

1. In der **Claude-Desktop-App** eine neue **Cowork-Aufgabe** starten und die Desktop-App
   verbunden lassen (damit Claude über die Datei-Brücke auf dein Repo zugreifen kann).
2. Diese Datei (`CLAUDE.md`) in den Chat laden **oder** Claude bitten:
   *„Öffne mein Repo `medeqon-homepage` und lies zuerst `CLAUDE.md`, dann `build.py`."*
3. Kurz warten, bis Claude bestätigt, dass es sich eingelesen hat.

### 2. Der Ablauf (immer gleich)
1. Du beschreibst die Änderung in normalen Worten.
2. Claude ändert die **Quelldateien** (nicht die fertigen HTML-Seiten), baut mit `python3 build.py`
   neu und schreibt **nur die geänderten Dateien** in dein Repo.
3. Du öffnest **GitHub Desktop**, siehst die Änderungen, klickst **„Commit to main"** und **„Push"**.
4. **IONOS Deploy Now** veröffentlicht automatisch (dauert meist 1–3 Minuten).
5. Danach am besten die Live-Seite prüfen — bei Übersetzungen ruhig in mehreren Sprachen.

### 3. Wichtig, damit es reibungslos läuft
- **Sag immer, welche Seite** gemeint ist (Startseite, Leistungen, Produkte, Referenzen,
  Management, Karriere, Kontakt, AGB/Datenschutz/Impressum).
- **Sag, ob es alle Sprachen betrifft** (DE/EN/PL/RO) oder nur eine. In der Regel: alle.
- **Neue Dateien (PDFs, Bilder):** gib Claude den **genauen Ordnerpfad** auf deinem Rechner.
  Claude holt sie sich dann selbst über die Datei-Brücke. Beispiel-Ordner, die wir schon genutzt haben:
  `…\9. EINRICHTUNGSKATALOG\0_Firmen Unterlagen\ROTHBAND - Firmen Unterlagen\…`
- **Screenshots helfen enorm.** Wenn dir etwas optisch nicht gefällt, mach einen Screenshot und
  markiere die Stelle (z. B. rot einkringeln) — so trifft Claude die richtige Stelle sofort.
- **Speicherplatz:** Das IONOS-Projekt ist Typ **„Static" = 1 GB** pro Deployment. Die Website ist
  aktuell ~170 MB, du hast also viel Reserve. Größe ist normalerweise kein Thema.

### 4. Beispiel-Sätze für typische Änderungen
- *„Auf der Produkte-Seite beim Modell ENID die Beschreibung ändern auf …"*
- *„Füge auf der Referenzen-Seite ein neues Projekt in der Kategorie Österreich hinzu: Name …, Umfang …, Kosten …"*
- *„Ich habe neue Projektbilder in den Ordner … gelegt — bitte im medeqon-Stil mit Logo hochladen."*
- *„Ändere die Telefonnummer im Footer auf …"*
- *„Neues Datenblatt für Produkt X — liegt im Ordner …, bitte in den Download-Bereich einbauen."*
- *„Übersetze den neuen Text auch ins Englische, Polnische und Rumänische."*

---

## TEIL B — Technische Referenz (für Claude)

### Design-System: der medeqon-Punkt (verbindlich seit 05.10.2026)
**Regel:** Überall dort, wo die Website einen Akzent-Punkt setzt — am Ende von Überschriften
(„Ingenieurbüro für Medizintechnik.", „Arbeiten Sie mit uns.", „Gemeinsam mit starken Partnern."),
hinter der Wortmarke „medeqon." in Kopf- und Fußzeile, im „m."-Quadrat und in Slogans — steht
**derselbe runde Punkt wie im medeqon-Logo**. **Nie** das eckige Satzzeichen der Schrift
(Hanken Grotesk zeichnet den Punkt als Viereck). Gilt auf allen Seiten und in allen vier Sprachen.
Vorbild ist eqon, das auf denselben runden Punkt umgestellt wurde.

- **Farbe:** immer `--signal` (#004AAD, das Logo-Blau) — auch auf dunklem Navy und auf Fotos
  (`--sky` gibt es nicht mehr, siehe Farben). **Einzige Ausnahme:** auf **blauem** Grund (Slogan-Band
  `.m-slogan`, Logo-Quadrat „m.") ist der Punkt **weiß**, genau wie im blauen Logo-Quadrat.
- **Markup:** `<span class="end-dot">.</span>` direkt an das letzte Wort (bzw. `<span class="em">.</span>`
  in Slogans). Der Punkt bleibt als Text erhalten (Kopieren, Screenreader); CSS blendet ihn aus und
  zeichnet stattdessen einen Kreis. **Für neue Überschriften einfach dieses Markup verwenden** —
  keine eigenen Farb- oder Größenregeln je Bereich anlegen.
- **CSS:** zentraler Block „medeqon-Punkt" am Ende von `styles.css`: Kreis **0.15em** Ø,
  **0.06em** Abstand (mindestens 5 px bzw. 2 px, damit er in kleinen Titeln rund wirkt), auf der Grundlinie (abgeleitet aus `medeqon-logo-white.png`:
  Punkt-Ø ≈ 0.28 × x-Höhe). Wortmarken-Punkte als `::after` mit `content:""` + Kreis;
  im Quadrat („m.") als Flex-Element mit `transform:translateY(.27em)` auf die Grundlinie gesetzt.
- **Fragezeichen** bleiben Zeichen: `<span class="end-q">?</span>` (blau, nicht rund) —
  **nicht** `end-dot` verwenden, sonst wird das „?" zum Kreis.
- **eqon-Logo** auf `eqon.html`: offizielle Dateien aus
  `…\7. RAUMBUCH\EQON\08_Logos\` (`eqon-icon-blue.svg`, `eqon-wordmark-light.svg`), kopiert nach
  `assets/eqon/`. Bei neuen Logo-Versionen dort einfach die beiden Dateien ersetzen
  (alte Versionen liegen im Logo-Ordner unter `_ueberholt_bis_<Datum>`).
- **Prüfung:** `grep 'content:"\."' styles.css` muss leer sein, und kein `.end-dot`-Selektor darf
  eine eigene `color:` setzen.


### Design-System: Farben — nur noch vier Blautöne (verbindlich seit 05.10.2026)
`--sky` (#5B9BD5) und `--tint-line` (#D5E1F2) wurden **abgeschafft** und aus `styles.css` gelöscht.
Es gibt nur noch diese vier Blautöne:

| Token | Wert | Verwendung |
|---|---|---|
| `--signal` | #004AAD | Logo-Blau: Punkt, Akzent-Linien (auch auf dunklem Grund / Foto), Links, Buttons, Icon-Akzente, Hover-Rahmen |
| `--brand-700` | #003278 | dunkles Marken-Blau: Überschriften, Icons, Button-Hover |
| `--mist-blue` | #E8EEF7 | helle Blau-Fläche (Hintergründe, `.m-section.alt2`) |
| `--deep-800` | #0A1228 | dunkles Navy für dunkle Sektionen |

Dazu die Neutralen (`--ink`, `--ink-hover`, `--steel`, `--mist`, `--paper`) — unverändert.
- **Icon-Akzente auf dunklem Grund** (Punkt/Haken in den runden Navy-Icons: Startseite `.m-hg-ring`, Fußzeile `.m-foot-ico`, Leistungen/Veterinär/eqon `.m-svc2-ico`) in **`--icon-accent` (#5B9BD5)** — eigener Token nur dafür (Georgs Entscheidung 05.10.2026, nach Test mit Logo-Blau = zu dunkel und mist-blue). Icons auf hellem Grund behalten `--signal`.
- **Linien und Unterstreichungen** (kurzer Strich über CTA-Überschriften, Link-Unterstreichungen,
  Akkordeon-/Karten-Hover-Rahmen) sind immer `--signal`. Ausnahme blaues Slogan-Band: weiß.
- **Feine Rahmen/Haarlinien** (früher `--tint-line`) sind jetzt `--mist` (neutrales Hellgrau).
- **Kleine Schrift auf dunklem Grund** nie in Blau (zu wenig Kontrast): Fußzeilen-Spaltentitel
  `--icon-accent`, Claim-Zweitzeile im Seitenkopf (`.m-vt-claim`, Veterinär + eqon)
  `rgba(255,255,255,.72)`.
- **Diagramm „Kosteneffizienz durch frühe Planung"** (Startseite): Kurve „ohne Planung" in `--steel`
  (Grau), „mit Planung" in `--signal`; Balken PLANUNG weiß, BETRIEB `--mist`.
- **Keine neuen Blauwerte einführen.** Bewusste Ausnahmen bleiben: Planungsmodell-Ring (4 Stufen),
  Eisberg-Verlauf in der Startseiten-Grafik, Landesflaggen.
- Zweite Überschriftenzeilen (Claims) enden ebenfalls mit dem runden Punkt: in `build.py`
  über `_dot_end(text)` ausgeben.
- Prüfung: `grep -c -- '--sky\|--tint-line\|5B9BD5\|D5E1F2' styles.css build.py` muss 0 sein.
- Hinweis: der Styleguide `…\Homepage\Farben und Schrittypen\medeqon-Farben-und-Schrifttypen.pdf`
  (Stand 03.08.2026) zeigt noch sky und tint-line — gilt insoweit als überholt.

### 1. Was ist das?
Statische Website **www.medeqon.com** (medeqon GmbH, Ingenieurbüro für Medizintechnik in Wien).
**Alle** HTML-Seiten werden von **`build.py`** aus JSON-Datenquellen, `styles.css`,
`content/*.html` und den i18n-Daten erzeugt. Kein CMS, kein Framework — reines HTML/CSS + etwas
Vanilla-JS, generiert durch ein Python-Skript.

- **Fonts:** Hanken Grotesk (Display) + IBM Plex Mono.
- **Farb-Tokens — vereinheitlichtes Blau-System** in `styles.css` (`:root`). Für Blau **nur** diese Tokens
  verwenden, keine neuen Direkt-Hex-Werte einführen:
  - `--signal #004AAD` — **Marken-/Logo-Blau** (Leitfarbe: Buttons, Links, Akzente). Entspricht exakt dem Logo.
  - `--brand-700 #003278` — dunkles Marken-Blau (Icons, Headings-Akzente).
  - `--sky #5B9BD5` — Hellblau-Akzent (sekundär, Verläufe).
  - `--ink #0F1B2C` — Text-Navy (Haupttextfarbe).
  - `--deep-800` / `--deep-900` = `#0A1228` — **ein** einheitliches dunkles Navy für dunkle Sektionen.
  - `--ink-hover #1B2A40` — Button-Hover.
  - `--mist-blue #E8EEF7` — heller Blau-Tint für Flächen/Hintergründe.
  - `--tint-line #D5E1F2` — heller Blau-Tint für Rahmen/Linien.
  - Neutral: `--steel #6B7785`, `--mist #D5DAE0`, `--paper #FFFFFF`.
  - **Bewusste Ausnahmen (nicht vereinheitlichen):** die Landesflaggen im Sprachumschalter (offizielle
    Farben, in `FLAGS`) und die 4 Blaustufen des Planungsmodell-Rings (`_design_model_svg` in `build.py`,
    müssen als Segmente unterscheidbar bleiben — sind aber aus dem Marken-Blau abgeleitet).
  - *Historie:* Früher gab es ~25 eng benachbarte Blautöne (u. a. `--deep-700`, `--brand-800` und ~10
    Pastell-Tints); diese wurden auf die obigen Kernwerte zusammengeführt.

### 2. Deployment
- **IONOS Deploy Now**, Projekt-Typ **Static (1 GB/Deployment)**. Ausgelöst durch **git push**
  (Georg via GitHub Desktop). IONOS baut/veröffentlicht automatisch.
- Repo-Ordner auf Georgs Rechner (der von GitHub Desktop verfolgte Ordner, Branch `main`):
  **`C:\Users\georg\Documents\GitHub\medeqon-homepage\`** — liegt **nicht** im OneDrive.
  Dateien dort haben **Windows-Zeilenenden (CRLF)**; beim Zurückschreiben CRLF beibehalten.
- **OneDrive-Umzug 23.11.2026:** Unterlagen-Stamm ist jetzt `C:\Users\georg\OneDrive - medeqon GmbH\medeqon\`.
  Der alte Pfad `C:\Users\georg\OneDrive\Dokumente\medeqon\` darf **nicht mehr** verwendet werden.
  Alle `…\`-Pfade zu Unterlagen (Kataloge, Bilder, Flyer, diese Anleitung) beziehen sich auf den
  neuen OneDrive-Stamm. Der Ordner `…\Homepage\GitHub Homepage\medeqon-homepage\` im OneDrive ist
  eine **veraltete Kopie** und wird von GitHub Desktop NICHT verfolgt — dort nie hineinschreiben.
  Claude fragt zu Beginn aktiv nach den Ordnerverbindungen (OneDrive-Stamm + Repo-Ordner).
- **Nur die tatsächlich geänderten Dateien** ins Repo schreiben (kein Voll-Snapshot), damit
  GitHub Desktop eine saubere Change-Liste zeigt.
- Claude läuft in der Cloud und schreibt über die **Datei-Brücke** (`mcp__remote-devices__…`,
  `SendUserFile` → `device_commit_files`) ins Repo. **Wichtig:** Bei mehreren Dateien die
  `fileUuid → devicePath`-Zuordnung sorgfältig prüfen (schon mal Quelle von Fehlern gewesen).

### 3. Der EINZIGE richtige Ablauf beim Bauen
1. Änderung an den **Quellen** machen: `build.py`, `*.json`, `styles.css`, `content/*.html`,
   `i18n/*.json`. **Niemals** die fertigen `*.html` direkt editieren.
2. `python3 build.py` ausführen → erzeugt alle HTML-Seiten (Root = Deutsch, `/en/ /pl/ /ro/`).
3. Auf **WARN**-Meldungen im Build achten (fehlende Übersetzungen etc.).
4. Nur die geänderten Dateien ins Repo schreiben. Georg committet + pusht.

### 4. Repo-Struktur
```
build.py                  # DER Generator (alles wird hier gesteuert)
styles.css                # globales CSS
index.html, leistungen.html, produkte.html, referenzen.html,
management.html, karriere.html, kontakt.html,
agb.html, datenschutz.html, impressum.html      # generiert (DE, Root)
en/  pl/  ro/             # generierte Übersetzungen (gleiche Dateinamen)
products.json             # Medizinische Einrichtung (COINFYCARE): 36 Produkte
kenex.json                # Montierter Strahlenschutz (KENEX)
strahlenschutz.json       # Persönlicher Strahlenschutz (ROTHBAND, PSA)
heilbehelfe.json          # Heilbehelfe & Hilfsmittel (MOBIAK)
referenzen.json           # Projektreferenzen (Gruppen + Projekte)
content/agb.html, datenschutz.html, impressum.html         # Rechtstexte DE
content/agb.<lang>.html, datenschutz.<lang>.html, …        # Rechtstexte EN/PL/RO
i18n/ref_<lang>.json                # Referenzen: Projektnamen/-umfang übersetzt
i18n/prod_<quelle>_<lang>.json      # Produktdaten übersetzt (key = slug)
assets/                   # Bilder, PDFs, Marken-Logos …
  assets/produkte/<slug>/…jpg       # Produktbilder
  assets/ref/<slug>/…jpg            # Projektbilder (Referenzen)
  assets/downloads/med/…pdf         # Datenblätter Medizinische Einrichtung
  assets/downloads/ss/…pdf          # ROTHBAND-Kataloge + OUTLAST (Strahlenschutz)
  assets/brands/  assets/optionen/  assets/farben/  …
```

### 5. `build.py` — Architektur in Kürze
- **Seiten-Gerüst:** `header(filename, lang)`, `footer(lang)`, `page(filename, title, desc, body, lang)`
  bauen Kopf/Fuß/Grundgerüst. Body-Strings (`BODY_INDEX`, `BODY_LEISTUNGEN`, `BODY_PRODUKTE`,
  `BODY_REFERENZEN`, …) enthalten den Seiteninhalt.
- **Seiten-Listen:** `PAGES` (Deutsch), `PAGES_EN`, `PAGES_PL`, `PAGES_RO`. Die Generierungs-Schleife
  am Ende schreibt alle Seiten.
- **`AVAILABLE`** (dict pro Sprache): welche Seite in welcher Sprache existiert. `_href(filename, lang)`
  verlinkt sprachspezifisch bzw. fällt auf Deutsch zurück.
- **Navigation/Fuß:** `NAV_LABELS`, `_FOOT_T` (Übersetzungen), `FLAGS` (Inline-SVG-Landesflaggen),
  `_lang_switcher(...)` (Sprachumschaltung durch Klick auf die Flagge).

### 6. Mehrsprachigkeit (DE / EN / PL / RO)
- Deutsch liegt im **Wurzelverzeichnis**, Übersetzungen unter `/en/ /pl/ /ro/`.
  Übersetzte Seiten nutzen **root-absolute Pfade** (`/assets/…`, `/styles.css`), damit sie am
  Domain-Root korrekt laden.
- **Übersetzungs-Mechanik:**
  - `_tr(html, pairs, label)` — Phrasen-Ersetzung (Startseite etc.).
  - `_uit` / `_puit` / `_reft` / `_prodt` — Nachschlage-Übersetzer für Referenzen bzw. Produkte.
  - **Statische UI-Texte** stehen als Wörterbücher direkt in `build.py`: `_REFUI` (Referenzen),
    `_PUI` (Produkte), `_FOOT_T`, `NAV_LABELS`.
  - **Daten-Übersetzungen** (Projekte, Produkte) liegen als JSON in `i18n/`.
- **Kontrolle:** Fehlende Übersetzungen sammeln sich beim Build in `_UIT_MISS` / `_PUIT_MISS`
  (Daten-Lücken zusätzlich als **WARN**). Bei neuen Texten immer die passenden Wörterbuch-/JSON-
  Einträge in **allen** Sprachen nachziehen.
- **WICHTIGE TERMINOLOGIE:** „Planung" wird im **Englischen immer** als **„Medical Technology
  Design"** übersetzt (Marken-/Klarheitsentscheidung des Kunden). PL „Projektowanie techniki
  medycznej", RO „Proiectarea tehnologiei medicale".

### 7. Diagramme (Inline-SVG, kein Pixelbild)
Auf der Startseite werden drei Grafiken als **Inline-SVG** in `build.py` erzeugt (scharf,
übersetzbar, verschwimmen mit dem hellblauen Hintergrund `#E8EEF7`):
- **Integriertes Planungsmodell / Integrated Design Model:** `_design_model_svg(lang)` — Ring mit
  4 Segmenten (Architektur/Medizintechnik/Gebäudetechnik/Betriebsorganisation), BIM-Kern,
  4 Außenlabels mit Knick-Linien. Wird per `_inject_model(...)` in alle Startseiten eingesetzt.
- **BIM-Koordinationsgrafik** (IFC/REVIT/BCF/Daten) — Inline-SVG im Startseiten-Body.
- **Kosten-Diagramm „Kosteneffizienz durch frühe Planung"** (`m-tco-chart`) — Inline-SVG; Achsen/
  Beschriftungen schwarz (`#0F1B2C`), dünner Rahmen, transparent (verschwimmt mit dem Hintergrund).

### 8. Download-Bereiche
Gegliedert nach Produktkatalog. Zwei aktive Bereiche mit echten Download-Buttons:
- **Medizinische Einrichtung** (`assets/downloads/med/`): pro Produkt **Datenblatt (DE)** + **DataSheet (EN)**.
  - Namensregel: `Datenblatt_<MODELL>.pdf` (DE), `DataSheet_<MODELL>.pdf` (EN); `<MODELL>` in
    Großbuchstaben, Leerzeichen → Unterstrich (z. B. `Datenblatt_KEND_PRO.pdf`).
  - Struktur in `DL_MED_CATS`, gerendert von `_downloads_datasheets(...)` (mit Unterüberschriften
    Fix/Hydraulisch/Elektrisch/Chiropraktisch etc.). Karten via `_ds_card(model, lang)`.
- **Strahlenschutz** (`assets/downloads/ss/`): **ROTHBAND-Kataloge** (Persönliche Schutzausrüstung,
  Schnittbildgebung, Strahlenschutzbrillen, Zubehör) je DE/EN/PL + **OUTLAST „Innenmaterial"** DE/EN/PL.
  - Struktur in `DL_STRAHLENSCHUTZ` (Helper `_cat3(base)` erzeugt die DE/EN/PL-Links),
    gerendert von `_downloads_category(..., lang)`; Karten via `_dl_card(item, lang)`.
  - Dateinamen: `Katalog_<Thema>_ROTHBAND_<DE|EN|PL>.pdf`, `OUTLAST_Innenmaterial_<DE|EN|PL>.pdf`.
- Heilbehelfe steht weiterhin auf **„auf Anfrage"** (kein Download; nur Hinweis + Kontakt-Button).
- **Große PDFs:** Die Datei-Brücke akzeptiert max. **20 MB/Datei**. Größere PDFs vor dem Commit mit
  Ghostscript verkleinern, z. B. auf ~200 dpi:
  `gs -sDEVICE=pdfwrite -dNOPAUSE -dQUIET -dBATCH -dColorImageResolution=200 -dGrayImageResolution=200 -sOutputFile=out.pdf in.pdf`

### 9. Referenzen — Filter-Kategorien
Die filterbaren „Realisierte Projekte" werden aus `referenzen.json` erzeugt. Die beiden AKH-Wien-
Gruppen (`akh-persoenlich`, `akh-leitung`) werden per **`_REF_GID_MAP`** zu **einer** Kategorie
**„Österreich"** zusammengefasst (EN/PL/RO: „Austria"). Labels in `_REF_FLABEL`, Übersetzungen in
`_REFUI`. Weitere Kategorien: Schweiz, Internationale Projekte. Zusätzlich: Wissenschaft & Forschung
und Consulting & Lehre als eigene Filter-Grids.

### 10. Häufige Fehlerquellen (bitte vermeiden)
- Dateien NIEMALS in `…\IONOS Deploy Now\GITHUB Uploads\…` ablegen — das ist NICHT das Git-Repo.
  Einziger richtiger Zielordner: `…\GitHub Homepage\medeqon-homepage\`.
- Beim Post-hoc-Ersetzen von Text (`_tr`/Chrome-Ersetzung) auf **kurze Schlüssel** achten
  (z. B. „Fix" traf früher „Fixed" → „Fixeded"). Kurze Wörter mit Tag-Kontext ersetzen.
- Sonderzeichen in Python-Strings: gerade Anführungszeichen `"` in `"..."`-Strings escapen (`\"`).
- Nach dem Build immer prüfen: keine WARN, `_UIT_MISS`/`_PUIT_MISS` nur erwartete Durchläufer
  (Eigennamen, englische Titel), keine deutschen Reste auf EN/PL/RO-Seiten.

### 11. Verifikation vor dem Ausliefern
- `python3 build.py` — auf WARN/Errors achten.
- Optional lokal rendern: `python3 -m http.server 8099` + Screenshots via Playwright
  (Chromium unter `/opt/pw-browsers/chromium`) über `http://localhost:8099/…`. `file://`
  funktioniert nicht, weil die übersetzten Seiten root-absolute Pfade nutzen.
- Übersetzte Seiten stichprobenartig in mehreren Sprachen ansehen.

---

*Stand: Website vollständig viersprachig (DE/EN/PL/RO). Alle Hauptseiten, Referenzen, Produkte,
Rechtstexte übersetzt. Download-Bereiche für Medizinische Einrichtung und Strahlenschutz aktiv.
Rechtstexte (AGB/Datenschutz) sind sinngemäß maschinell übersetzt — vor rechtsverbindlicher
Nutzung juristisch prüfen lassen.*

## Smartphone-Optimierung (seit 31.10.2026)
- Bis **900 px** Breite: Kopfzeile als schlanke Leiste mit **Hamburger-Menü** (`.m-burger`) und
  Menü-Blatt (`.m-nav-menu`, enthält Navigation + Flaggen). Ab 901 px ist `.m-nav-menu`
  `display:contents` → PC-Ansicht unverändert (pixelgenau geprüft).
- Code: `header()` + `_MNAV_T` / `_MNAV_JS` in `build.py`; CSS-Block „Smartphone-Optimierung“
  ganz am Ende von `styles.css` (`@media (max-width:900px)` und `(max-width:560px)`).
- Bis 560 px: **kein Blocksatz** (linksbündig), kleinere Überschriften, CTA-Banner nach Inhalt,
  Produktkarten-Datentabelle untereinander, Download-Karten einspaltig.
- DE-`agb.html` bei Änderungen an `header()`: Kopfzeile **inkl. Skript direkt nach `</header>`**
  per Textersetzung aus `impressum.html` übernehmen.
- **Prüfung bei jeder Änderung:** alle Seiten bei 390 und 360 px auf Überstand messen
  (`document.documentElement.scrollWidth` muss gleich der Fensterbreite sein).
- Doku: `…\Homepage\Smartphone Optimierung\Homepage_Smartphone_Optimierung.md`.

## Smartphone-Pflicht für neue Seiten und Inhalte (verbindlich seit 31.10.2026)
**Georgs Vorgabe:** Jede künftig erstellte Seite, jeder neue Bereich und jeder neue Inhalt wird
**gleich mit für das Smartphone optimiert** — nicht nachträglich. Eine Änderung gilt erst als fertig,
wenn sie am Handy genauso sauber aussieht wie am PC.

**Beim Bauen beachten:**
- Raster und Spalten mit `minmax(0,1fr)` bzw. Mindestbreiten ≤ 300 px — keine festen Breiten, die
  auf 360 px nicht passen (Ursache der abgeschnittenen Produktkarten im Oktober 2026).
- Kein `white-space:nowrap` bei Texten, die übersetzt werden — **PL/RO sind am längsten**.
- Zweispaltige Daten-/Spec-Zeilen am Handy (≤ 560 px) **untereinander** stellen.
- Neue Absätze mit Blocksatz: den Selektor auch in die **Linksbündig-Liste** im Block
  „Smartphone-Optimierung“ am Ende von `styles.css` aufnehmen.
- Tippflächen (Links, Knöpfe) mind. **44 px** hoch, Eingabefelder **16 px** Schrift.
- Überschriften ≥ 40 px brauchen eine kleinere Handy-Größe (~31 px ab ≤ 560 px).
- Mobile Regeln in denselben Block am Ende von `styles.css` bzw. in einen eigenen, kommentierten
  `@media (max-width:900px)`/`(max-width:560px)`-Block beim neuen Bereich schreiben.
- Achtung Vorrang: Regeln mit zwei Klassen (z. B. `.m-cx-node.n-top`) schlagen eine einfache
  Handy-Regel `.m-cx-node{…}` — am Handy dann den Selektor ebenso spezifisch schreiben.
- **PC-Ansicht nicht verändern** (Handy-Regeln nur innerhalb der Media-Queries).

**Prüfung vor dem Ausliefern (Pflicht, alle vier Sprachen):**
1. Alle betroffenen Seiten bei **390 px und 360 px** rendern (Playwright, `is_mobile=True`),
   Akkordeons aufklappen (`details.open=true`).
2. Überstand messen: `document.documentElement.scrollWidth` muss gleich der Fensterbreite sein,
   kein Element mit `getBoundingClientRect().right` > Fensterbreite.
3. Screenshot bei 390 px ansehen (Kopf, neuer Bereich, Menü geöffnet).
4. Bei Änderungen an gemeinsamem CSS: PC-Ansicht (1400/1000 px) vorher/nachher vergleichen.
