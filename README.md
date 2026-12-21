# draes.net – Build-Ausgabe

Dieses Repo enthält die fertig gebaute statische Webseite von draes.net (Ordner `public/`).

Deployment auf volantis: Der Ordner `public/` wird über den nginx-Container `draes-net-web` ausgeliefert. Der Klon liegt unter `/opt/docker/draes-net/repo`, eingebunden wird nur `public/`, damit `.git` nicht im Web erreichbar ist.

Update: `cd /opt/docker/draes-net/repo && git pull`
