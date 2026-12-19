# Drehsel

**Deutsch** · [English](README.en.md)

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#voraussetzungen)
[![Lizenz: AGPLv3](https://img.shields.io/badge/Lizenz-AGPLv3-blue)](#lizenz)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Unterst%C3%BCtze%20mich-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

## 🎡 [Jetzt ausprobieren: drehsel.burnersen.de](https://drehsel.burnersen.de)

**Glücksrad, Losbox und Würfel für Spiele mit Senioren und Kindern.** Kostenlos, ohne Anmeldung und ohne Werbung. Einfach im Browser öffnen und bei Gefallen als App auf Handy, Tablet oder Rechner legen. Alles Eigene bleibt auf dem eigenen Gerät.

**[⬇️ Neuestes Release herunterladen](../../releases/latest)** · **[🌐 tech.burnersen.de](https://tech.burnersen.de/)** · **[☕ Spendier mir einen Kaffee](https://ko-fi.com/burnersen)**

Gemacht für alle, die Gruppen beschäftigen: Betreuung im Seniorenheim, Kita, Schule, Familie. Das Ergebnis steht bildschirmfüllend da, so groß, dass man es auch von hinten im Raum liest, in gut lesbaren Schriften und Farben, auf Wunsch auch vorgelesen. Am Tablet, am Fernseher oder mit dem Beamer.

<p align="center">
  <img src="docs/de/spiel.png" alt="Stadt-Land-Fluss: links zwei Räder für Buchstabe und Kategorie, rechts riesengroß der Buchstabe S und die Kategorie Fluss" width="720">
</p>

> 💜 Gefällt dir Drehsel? Ein ⭐ auf GitHub ist die einfachste Art, mir das zu sagen.

## Voraussetzungen

- PHP 7.4 oder neuer (empfohlen 8.x). Keine Datenbank.
- **HTTPS.** Ohne HTTPS lässt sich die App nicht installieren und läuft nicht offline.
- Für Updates von selbst: `curl` oder `allow_url_fopen`, und der Webspace muss ausgehende Verbindungen erlauben.
- Apache und LiteSpeed sperren die internen Ordner von selbst über `.htaccess`. **nginx** braucht zwei Zeilen, siehe unten.

## Installation

1. Aus dem [neuesten Release](../../releases/latest) die Datei `drehsel-install.php` herunterladen und in ein Verzeichnis auf dem Webserver kopieren, zum Beispiel `/drehsel/`.
2. PHP muss in dieses Verzeichnis schreiben dürfen (es legt dort `index.php`, den Ordner `app/` und später `data/` an).
3. `drehsel-install.php` im Browser aufrufen und auf „Jetzt installieren“ klicken. Die Datei packt das Programm aus, löscht sich selbst und leitet zu Drehsel weiter.
4. **Prüfen, dass die internen Ordner gesperrt sind:** `https://deine-adresse/drehsel/data/config.php` und `https://deine-adresse/drehsel/app/lib/core.php` müssen „403 Forbidden“ oder „404 Not Found“ zeigen.

**Lieber von Hand?** Im Release liegt auch `drehsel-<Version>.zip`. Entpacken und den Inhalt des Ordners `drehsel/` hochladen, also `index.php`, `LICENSE` **und** den Ordner `app/`.

**nginx:** diese zwei Zeilen in den `server`-Block, vorher die Konfiguration sichern:

```sh
# Sicherung der Konfiguration (Pfad je nach System)
sudo cp -a /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak

# Eintragen (Drehsel liegt hier im Ordner /drehsel/):
#   location ^~ /drehsel/data/ { deny all; }
#   location ^~ /drehsel/app/  { deny all; }
sudo nano /etc/nginx/sites-available/default

# Prüfen und neu laden
sudo nginx -t && sudo systemctl reload nginx

# Falls etwas schiefgeht: zurückholen und neu laden
sudo cp -a /etc/nginx/sites-available/default.bak /etc/nginx/sites-available/default && sudo systemctl reload nginx
```

## Updates

**Von selbst:** Drehsel schaut höchstens alle 15 Minuten beim neuesten Release auf GitHub nach, und zwar erst, nachdem eine Seite ausgeliefert ist. Gibt es eine neue Version, wird der Installer heruntergeladen, per Prüfsumme kontrolliert und eingespielt. Die laufende Version wird vorher in `data/update-prev.txt` gesichert, `data/` bleibt unangetastet. Die Geräte holen sich die neue Version beim nächsten Öffnen.

Abschalten in `data/config.php`:

```php
return array (
  'auto_update' => false,
);
```

**Von Hand:** den neuen `drehsel-install.php` hochladen und aufrufen.

## 📖 Mehr

**[Ausführliche Anleitung](ANLEITUNG.md):** alle Bilder, die Spiele, So geht's, eigene Listen, Drucken, Fernseher und Beamer, wo die Daten liegen, Aufbau und Listen und Sprachen erweitern.

## ☕ Unterstützen und Haftung

Wenn dir Drehsel Freude macht, kannst du mir [auf Ko-fi einen Kaffee spendieren](https://ko-fi.com/burnersen). ☕

Drehsel ist kostenlose Hobby-Software ohne jede Gewähr, Nutzung auf eigene Gefahr. Soweit gesetzlich zulässig, haftet der Autor nicht für Schäden oder Datenverlust. Siehe Abschnitte 15 und 16 der [Lizenz](LICENSE).

## Lizenz

GNU Affero General Public License v3.0, siehe [LICENSE](LICENSE). Die Schriften stehen unter der SIL Open Font License 1.1, siehe [app/licenses/](app/licenses/).
