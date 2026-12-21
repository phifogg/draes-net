# CLAUDE.md – draes.net (Hugo-Webseite)

Arbeitsanweisungen und Kontext für Claude Code. Sprache der Seite und der Kommunikation: Deutsch, zusätzlich Englisch als zweite Sprache der Seite. Kommunikation mit Daniel auf Deutsch, Du-Form.

## Grundregeln (von Daniel vorgegeben)
- Nichts annehmen. Wenn etwas unbekannt ist, das sagen oder mit „ich bin nicht sicher, aber…“ formulieren.
- Keine Referenzen erfinden. Zitate und Quellen nur, wenn sie belegbar sind.
- Angaben, die Daniel gemacht hat, als seine Angaben kennzeichnen, wenn sie nicht unabhängig geprüft sind.

## Was die Seite ist
- Digitale Visitenkarte von Daniel Dräs (Schreibweise mit Umlaut; Domain bleibt draes.net), zweisprachig (DE und EN).
- Vorbild für Aufbau und Stil: wildgrube.com.
- Kein Blog-System, keine Kommentare, keine Analytics, kein Kontaktformular.
- Statisch, gebaut mit Hugo. Pflege selten, daher wenig Aufwand bevorzugen.

## Struktur
- `hugo.toml`: Sprachen (de, en), Menüs (main, footer), Basis-URL `https://draes.net/`. Hugo v0.170.1 getestet.
- `content/*.de.md` und `content/*.en.md`: Seiten je Sprache. Gleiche `translationKey` verbindet Übersetzungen. Dateien heißen mit Sprachsuffix, nicht in Unterordnern `de/` oder `en/`, sonst entsteht `/de/de/`.
  - `_index`: Startseite
  - `ueber-mich` / `about`: Über mich (CMA, Team Sol Germany, Ehrenamt)
  - `team-sol` / `team-sol` und `ehrenamt` / `volunteering`: eigene Seiten seit 21.12.2026. Team Sol ausgebaut (Text nach Daniels Vorgabe, Screenshot von eh6.de unter `assets/teamsol/eh6.png`, eingebunden über `screenshot`/`screenshot_url` im Front Matter, Layout `single`). Ehrenamt ausgebaut (21.12.2026): Layout `volunteering`, Daten in `data/volunteering.yaml` (Skiclub Gams, Sternenfahrt, Ride for Good, THW-Jugend Bühl), Screenshots der Startseiten unter `assets/volunteering/` (bei Sternenfahrt statt Screenshot Daniels Mustang-Foto, EXIF entfernt, Kennzeichen verpixelt), gleiche Optik wie Open Source. Im Hauptmenü und als Kacheln auf der Startseite.
  - `servicenow` / `servicenow`: Videos und Blogartikel (Layout `servicenow`)
  - `open-source` / `open-source`: Projekte (Layout `projects`)
  - `kontakt` / `contact`: E-Mail daniel@draes.net (von Daniel bestätigt, 21.12.2026) und optional LinkedIn (Layout `contact`). Daten in `hugo.toml` unter `[params.contact]`. Die Adresse steht im HTML nur Base64-codiert und wird per kleinem Inline-Skript zusammengesetzt (Schutz vor Adress-Sammlern); ohne JS erscheint „daniel [at] draes [punkt] net“. Das Inline-Skript ist das einzige JavaScript der Seite, kein externes Skript.
  - `impressum` / `imprint`: Entwurf
  - `datenschutz` / `privacy`: Entwurf
- `data/servicenow.yaml`: Videos (11; Flow'24-Submission auf Daniels Wunsch entfernt, Felder `id`, `title`, `length`, `teaser_en`, `teaser_de`) und Blogartikel (4). Neue Einträge hier ergänzen, nicht in den Templates. Anrisstexte aus den YouTube-Beschreibungen gekürzt (Stand 21.12.2026), deutsche Fassung übersetzt; Prüfung durch Daniel offen.
- `assets/videos/<id>.jpg`: Vorschaubilder (eigene Videos von Daniel), lokal abgelegt, damit beim Seitenbesuch nichts von YouTube/Google geladen wird. Hugo erzeugt WebP 480/960 px.
- `data/projects.yaml`: nur öffentliche GitHub-Repos: Squire und ioBroker.sainlogic. Alle anderen Repos sind privat und gehören nicht auf die Seite.
- `i18n/de.yaml`, `i18n/en.yaml`: feste Texte.
- `layouts/`: eigene Templates, kein externes Theme.
- Design: Theme-Variante „editorial“ (`assets/css/themes/editorial.css`, gewählt von Daniel am 21.12.2026; Varianten „Raster“ und „Freundlich“ verworfen, „Freundlich“ zu kitschig). Auswahl über `themeVariant` in `hugo.toml`. Schrift Fraunces (OFL) selbst gehostet unter `static/fonts/`, keine externen Schriften. Keine Kapitelnummern (Daniels Wunsch). Oben links Monogramm „DD“ statt Name (Daniels Wahl 21.12.2026, gegen Dopplung auf der Startseite); Name bleibt als Text für Screenreader (`.brand-name`). Immer hell, kein Dunkelmodus (`colorScheme = 'light'` in hugo.toml; Daniel fand die dunkle Startseite komisch, 21.12.2026).
- `data/servicenow.yaml` → `certifications`: CMA und „Knowledge Attendee 8×“ (Anzahl laut Daniel, statt Jahreszahlen) im Header der ServiceNow-Seite. `profile_url`: Community-Profil (Angabe von Daniel, URL liefert ohne Login 403). Ob es zusätzlich ein Profil in der ServiceNow University gibt, ist offen.
- `data/career.yaml`: Werdegang und Ausbildung (aus LinkedIn-PDF, von Daniel freigegeben 21.12.2026), eingebunden per Shortcode `{{< career >}}` auf „Über mich“. `data/servicenow.yaml` → `certifications.more`: weitere Zertifizierungen (laut Daniel aktuell). Footer: Hinweis „persönliche Seite, nicht die Meinung von ServiceNow“ (Daniel hat zugestimmt, den Arbeitgeber zu nennen). Persönliches: geboren in Deutschland, seit über 20 Jahren in der Ostschweiz (Daniels Angabe); Wohnort nicht genauer nennen.
- Fotos von Daniel (von ihm geliefert, 21.12.2026): `assets/photos/portrait.png` (freigestellt mit rembg, Layout `about`) und `assets/photos/vibe-code-lounge.jpg` (Header der ServiceNow-Seite). **Originalfotos enthalten GPS-Daten**: nur bereinigte Kopien (`magick -strip` bzw. neu gespeichert) ins Repo, Originale und `Profile.pdf` liegen im Ordner `originale/` (per `.gitignore` ausgeschlossen, eingeführt 21.12.2026). Bei neuen Fotos immer EXIF/GPS entfernen und Kennzeichen verpixeln.
- Impressum: Kontakt per Shortcode `{{< email >}}` (gleicher Schutz wie Kontaktseite).
- Werdegang: ServiceNow-Stationen zu einem Eintrag zusammengefasst (Wunsch Daniel); Einzelstationen als Kommentar in `data/career.yaml`.
- `data/projects.yaml` → `image`: Screenshot aus dem öffentlichen Repo, abgelegt unter `assets/projects/`.
- `assets/css/style.css`: Styles mit hellem und dunklem Modus, per Hugo Pipes minifiziert und mit Hash versehen. ServiceNow-Seite in Farben angelehnt an die ServiceNow-Marke (#032d42, #62d84e; Werte nicht offiziell geprüft), ohne ServiceNow-Logo.
- `README.md`: Bauanleitung und Liste offener Punkte.

## Bauen
```
hugo --minify --gc --destination public --cleanDestinationDir
```
Hugo ist nicht global installiert. Hugo extended 0.170.1 wird bei Bedarf in den Scratchpad geladen (GitHub-Release `hugo_extended_0.170.1_linux-amd64.tar.gz`). Die Ausgabe in `public/` ist das, was ausgeliefert wird.

## Inhalte, die als Daniels Angaben gelten (nicht unabhängig geprüft)
- CMA: Daniel gehört zur ersten Gruppe des CMA-Programms und hat bei der Gestaltung der Inhalte mitgewirkt. Auf der Seite nur auf „Über mich“, nicht auf der Startseite. Eine ältere Quelle nennt 45 CMAs weltweit. Diese Zahl ist alt und darf nicht als aktueller Stand stehen.
- Team Sol Germany (eh6.de): 2001 von Daniel gegründet (seine Formulierung seit 21.12.2026, vorher „mitgegründet“), als er zum Studienabschluss seinen ersten Honda CRX Del Sol kaufte. Erst Plattform zum Austausch, dann Community mit mehreren Treffen pro Jahr; Höhepunkt ein Treffen in Hanau mit über 50 Autos; Del-Sol-Produktion 1998 eingestellt (von Daniel korrigiert, vorher 1997); heute wenig Aktivität, Saisonstart am 1. Mai in Überlingen hält sich. Alles Daniels Angaben. Modellname laut Daniel: DE „Honda CRX Del Sol“, EN „Honda Civic Del Sol“; Kurzform „Del Sol“ ist ok.
- Ehrenamt: Daniel fährt freiwillig mit seinem Mustang bei Sternenfahrt (V8 hilft Kindern, Muri AG) und Ride for Good mit. Skiclub Gams: seit 2018 Hauptverantwortlicher JO (Jugendorganisation). THW Bühl: Jugendarbeit ca. 1996–2003. Rollen und Zeiträume sind Daniels Angaben; Beschreibungen der Organisationen nach deren Startseiten (21.12.2026). Daniel hat Gams selbst genannt, obwohl der Wohnort sonst nicht genauer genannt wird.
- Die Seiten dieser beiden Organisationen sind geprüft (Startseite-Abruf 21.12.2026). Die Rolle als freiwilliger Fahrer ist Daniels Angabe.

## Quellen, die bereits geprüft sind
- ServiceNow-Videos: YouTube-Kanal „Daniel's ServiceNow Bytes“ (12 Videos, Stand 19.12.2026).
- Blogartikel: Community-Profil „Daniel Draes“, nur die neuesten Beiträge sichtbar. Vollständige Liste noch offen (Daniel vermutet mehr).
- Open Source: Squire (https://github.com/phifogg/squire-gear, MIT, Version 0.8.0) und ioBroker.sainlogic (https://github.com/phifogg/ioBroker.sainlogic, MIT, zuletzt 1.2.11).

## Offene Punkte vor Veröffentlichung
1. Impressum: schlanke Variante (Name, Ostschweiz/Schweiz, geschützte E-Mail; keine Wohnadresse), von Daniel gewählt am 21.12.2026. Grundlage: Recherche, wonach UWG Art. 3 Abs. 1 lit. s nur für Anbieter von Waren/Werken/Leistungen gilt; Geltung des deutschen § 18 MStV für Schweizer Anbieter ungeklärt. Keine Rechtsberatung, juristische Prüfung empfohlen.
2. Datenschutz: Entwurf nach revDSG (21.12.2026). Logs geprüft (21.12.2026): NPM rotiert Access-Logs wöchentlich, 4 Stände (ca. 5 Wochen), Error-Logs wöchentlich, 10 Stände (`notifempty`, daher bei wenig Fehlern auch älter). Container `draes-net-web` hatte json-file ohne Rotation, deshalb `logging: driver: none` in der Compose-Datei (im Portainer-Stack übernommen, laut Daniel 21.12.2026). Mailserver ist Teil des Homelabs (Daniels Angabe). Backrest sichert das NPM-Volume `npm_data` (im Backrest-Container `/data/npm_data`, geprüft 21.12.2026), damit auch die Logs. Ausschluss `/data/npm_data/logs` im Backrest-Plan eingetragen (laut Daniel 21.12.2026); ältere Snapshots enthalten die Logs, bis Backrest sie entfernt. Gebaute Seite geprüft: keine externen Ressourcen, keine Cookies.
3. Kontakt: E-Mail und LinkedIn erledigt (21.12.2026).
4. Blogartikel: vollständige Liste prüfen.
5. Labs: bisher nur Knowledge-25-Lab-Video. Weitere Labs festlegen.
6. Theme und Design: Editorial gewählt (21.12.2026). Offen: weitere Zertifizierungen.
7. Hugo-Version vor Umsetzung auf gohugo.io prüfen.

## Deployment (Homelab, live seit 21.12.2026)
- Ziel: Server volantis (Homelab, 192.168.5.3). Auslieferung über nginx-Container `draes-net-web` im Portainer-Stack `draes-net`, Netz `proxy-network`, kein veröffentlichter Port.
- Öffentlich über Nginx Proxy Manager (Container `nginx-proxy-manager`, Port 81 für die Oberfläche). Proxy-Host `draes.net` ist angelegt (Ziel `http://draes-net-web:80`) mit Let's Encrypt und Force SSL (Force SSL laut Daniel gesetzt, HTTPS von aussen geprüft 21.12.2026). Eintrag in der Homelab-Doku: `docs/homelab.md`, Abschnitt 2, 4 und Punkt 15.
- Das Repo `phifogg/draes-net` ist öffentlich. Dort liegt die Build-Ausgabe in `public/` plus README. Gepusht, auf volantis läuft alle 10 Minuten `git pull` per Cron.
- Auf volantis: `git clone https://github.com/phifogg/draes-net.git /opt/docker/draes-net/repo`. Im Compose-Volume wird nur `/opt/docker/draes-net/repo/public` eingebunden. Damit ist `.git` nicht im Web erreichbar.
- Update: `cd /opt/docker/draes-net/repo && git pull`.
- Ablage in `/opt/docker/draes-net/` liegt außerhalb des Backrest-Backups; soll später ins Backup (Backrest-Konfiguration auf volantis anpassen).
- Volantis hat eine alte CPU ohne x86-64-v2. Keine `:latest`-Images verwenden.
- Compose: `deploy/docker-compose.yml` in diesem Repo. Ablauf (Einrichtung, Sync per Cron alle 10 Minuten): `README.md`. Die früher genannte Datei `claude/draes-net-stack.md` gibt es im Homelab-Repo nicht (geprüft 21.12.2026).

## Sicherheits- und Stilregeln
- Keine privaten Angaben (Adresse, Telefon, Mailadresse) veröffentlichen, die Daniel nicht bestätigt hat.
- Keine Geheimnisse ins Repo (Zugangsdaten, Tokens, Keys).
- Keine Analytics oder externen Skripte einbinden, solange Daniel das nicht entscheidet.
- Commits nur, wenn Daniel es ausdrücklich verlangt.
- Bilder von Dritten nicht ohne Zustimmung verwenden.
