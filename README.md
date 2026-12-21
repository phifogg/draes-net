# draes.net – Hugo-Quellen

Zweisprachige statische Visitenkarte (Deutsch und Englisch). Erstellt am 21.12.2026 als Phase-2-Entwurf. Projektdoku: `claude/draes-net-webseite.md` im Homelab-Projekt.

## Bauen
Hugo extended, getestet mit v0.170.1:

    hugo --minify --gc --destination public --cleanDestinationDir

Ergebnis liegt in `public/`. Diesen Ordner liefert der Server aus (siehe Deployment). `--cleanDestinationDir` entfernt alte Dateien, z. B. CSS mit veraltetem Hash.

## Aufbau
- `hugo.toml`: Sprachen, Menüs (Hauptmenü und Footer), Basis-URL `https://draes.net/`.
- `content/*.de.md` und `content/*.en.md`: Seiten je Sprache. Gleiche `translationKey` verbindet die Übersetzungen.
- `data/servicenow.yaml`: Videos (mit YouTube-ID und Anrisstext DE/EN) und Blogartikel. Neue Einträge hier eintragen.
- `assets/videos/<id>.jpg`: Vorschaubilder der Videos, lokal abgelegt (kein Abruf bei YouTube beim Seitenbesuch). Neues Bild: `curl -o assets/videos/<id>.jpg https://i.ytimg.com/vi/<id>/maxresdefault.jpg`. Hugo erzeugt daraus WebP in zwei Grössen.
- `data/projects.yaml`: nur öffentliche GitHub-Repos (Squire, iobroker.sainlogic).
- `i18n/*.yaml`: feste Texte je Sprache.
- `layouts/`: Templates, eigenes Layout ohne externes Theme.
- `assets/css/themes/editorial.css`: aktives Theme (Papier, Fraunces-Überschriften). Schrift unter `static/fonts/`.
- `assets/projects/`: Screenshots der Open-Source-Projekte (aus den öffentlichen Repos).
- `assets/css/style.css`: Styles mit hellem und dunklem Modus. Die ServiceNow-Seite nutzt Farben angelehnt an die ServiceNow-Markenfarben, ohne Logo.

## Offen vor Veröffentlichung
- Impressum: Name, Anschrift, Kontakt und Verantwortliche (`impressum.de.md`, `imprint.en.md`). Entwurf, muss geprüft werden.
- Datenschutz: Hosting-Angaben fehlen (`datenschutz.de.md`, `privacy.en.md`). Entwurf, muss geprüft werden.
- Kontakt: Kontaktweg ist nicht festgelegt. Kein Formular, keine Analytics (`kontakt.de.md`, `contact.en.md`).
- Blogartikel: Liste aus dem Profil ist unvollständig. Vollständige Liste prüfen.
- Labs: nur das Knowledge-25-Lab-Video ist benannt. Weitere Labs festlegen.
- Theme und Design: Variante „editorial“ (21.12.2026), gesetzt über `themeVariant` in `hugo.toml`.
- Zertifizierungen und Profil-Link: `data/servicenow.yaml` unter `certifications`.
- Anrisstexte der Videos: aus den YouTube-Beschreibungen gekürzt, deutsche Fassung übersetzt. Von Daniel prüfen.
- Team-Sol-Gründungsjahr (2001) und Angabe „mitgegründet“: als Angabe von Daniel übernommen, nicht unabhängig geprüft.

## Deployment (volantis, live seit 21.12.2026)

Der Ordner `public/` wird über den nginx-Container `draes-net-web` ausgeliefert. Der Klon liegt unter `/opt/docker/draes-net/repo`, eingebunden wird nur `public/`, damit `.git` und die Quellen nicht im Web erreichbar sind.

### Einrichtung (einmalig)

```sh
sudo mkdir -p /opt/docker/draes-net
sudo chown daniel: /opt/docker/draes-net
git clone https://github.com/phifogg/draes-net.git /opt/docker/draes-net/repo
```

Dann in Portainer (Umgebung volantis) einen Stack `draes-net` anlegen, Inhalt aus `deploy/docker-compose.yml`. Wichtig: Der Klon muss vor dem Start des Stacks existieren, sonst legt Docker einen leeren Ordner an und nginx antwortet mit 403.

Prüfen:

```sh
docker inspect draes-net-web --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
docker exec draes-net-web ls /usr/share/nginx/html
```

### Sync

Automatisch alle 10 Minuten per Crontab von `daniel` (`crontab -e`):

```
*/10 * * * * cd /opt/docker/draes-net/repo && git pull --ff-only -q >> /opt/docker/draes-net/sync.log 2>&1
```

nginx liest die Dateien direkt, ein Neustart des Containers ist nicht nötig. Ablauf für Änderungen: lokal bauen, `public/` mitcommitten, pushen.

Manuell: `cd /opt/docker/draes-net/repo && git pull --ff-only`

Hinweis: Den Ordner `public/` im Repo nie ganz löschen oder umbenennen, sonst zeigt der Bind-Mount ins Leere und der Container muss neu gestartet werden.
