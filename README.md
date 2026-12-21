# draes.net – Build-Ausgabe

Dieses Repo enthält die fertig gebaute statische Webseite von draes.net (Ordner `public/`).

Deployment auf volantis: Der Ordner `public/` wird über den nginx-Container `draes-net-web` ausgeliefert. Der Klon liegt unter `/opt/docker/draes-net/repo`, eingebunden wird nur `public/`, damit `.git` nicht im Web erreichbar ist.

## Einrichtung auf volantis (einmalig)

```sh
sudo mkdir -p /opt/docker/draes-net
sudo chown daniel: /opt/docker/draes-net
git clone https://github.com/phifogg/draes-net.git /opt/docker/draes-net/repo
```

Dann in Portainer (Umgebung volantis) einen Stack `draes-net` anlegen, Inhalt aus `deploy/docker-compose.yml`.

Prüfen:

```sh
docker ps --filter name=draes-net-web
docker exec nginx-proxy-manager curl -s http://draes-net-web/ | head -c 200
```

## Sync

Automatisch alle 10 Minuten per Crontab von `daniel` (`crontab -e`):

```
*/10 * * * * cd /opt/docker/draes-net/repo && git pull --ff-only -q >> /opt/docker/draes-net/sync.log 2>&1
```

nginx liest die Dateien direkt, ein Neustart des Containers ist nicht nötig.

Manuell: `cd /opt/docker/draes-net/repo && git pull --ff-only`

Hinweis: Den Ordner `public/` im Repo nie ganz löschen oder umbenennen, sonst zeigt der Bind-Mount ins Leere und der Container muss neu gestartet werden.
