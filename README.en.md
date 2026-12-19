# Drehsel

[Deutsch](README.md) · **English**

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#requirements)
[![Licence: AGPLv3](https://img.shields.io/badge/Licence-AGPLv3-blue)](#licence)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

## 🎡 [Try it now: drehsel.burnersen.de](https://drehsel.burnersen.de)

**Spinning wheel, lucky draw and dice for games with seniors and children.** Free, no sign-up, no ads. Just open it in the browser and, if you like it, add it as an app to your phone, tablet or computer. Everything you create stays on your own device.

**[⬇️ Download the latest release](../../releases/latest)** · **[🌐 tech.burnersen.de](https://tech.burnersen.de/en/)** · **[☕ Buy me a coffee](https://ko-fi.com/burnersen)**

Made for everyone who keeps groups busy: care homes, nurseries, schools, families. The result fills the whole screen, big enough to read from the back of the room, in easy-to-read fonts and colours, and can be read aloud. On a tablet, a TV or a projector.

<p align="center">
  <img src="docs/en/game.png" alt="Name, Place, Animal: two wheels for letter and category on the left, the letter S and the category River huge on the right" width="720">
</p>

> 💜 Do you like Drehsel? A ⭐ on GitHub is the easiest way to tell me.

## Requirements

- PHP 7.4 or newer (8.x recommended). No database.
- **HTTPS.** Without HTTPS the app cannot be installed and does not work offline.
- For automatic updates: `curl` or `allow_url_fopen`, and the web space must allow outgoing connections.
- Apache and LiteSpeed protect the internal folders by themselves via `.htaccess`. **nginx** needs two lines, see below.

## Installation

1. Download `drehsel-install.php` from the [latest release](../../releases/latest) and copy it into a folder on your web server, for example `/drehsel/`.
2. PHP must be allowed to write to this folder (it creates `index.php`, the folder `app/` and later `data/`).
3. Open `drehsel-install.php` in the browser and click “Install now”. The file unpacks the program, deletes itself and takes you to Drehsel.
4. **Check that the internal folders are protected:** `https://your-address/drehsel/data/config.php` and `https://your-address/drehsel/app/lib/core.php` must show “403 Forbidden” or “404 Not Found”.

**Prefer doing it by hand?** The release also contains `drehsel-<version>.zip`. Unpack it and upload the contents of the folder `drehsel/`, i.e. `index.php`, `LICENSE` **and** the folder `app/`.

**nginx:** add these two lines to the `server` block, after backing up the configuration:

```sh
# Back up the configuration (path depends on your system)
sudo cp -a /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak

# Add (Drehsel lives in the folder /drehsel/ here):
#   location ^~ /drehsel/data/ { deny all; }
#   location ^~ /drehsel/app/  { deny all; }
sudo nano /etc/nginx/sites-available/default

# Test and reload
sudo nginx -t && sudo systemctl reload nginx

# If something goes wrong: restore and reload
sudo cp -a /etc/nginx/sites-available/default.bak /etc/nginx/sites-available/default && sudo systemctl reload nginx
```

## Updates

**Automatic:** Drehsel checks the latest GitHub release at most every 15 minutes, and only after a page has been delivered. If there is a new version, the installer is downloaded, verified by checksum and applied. The running version is saved in `data/update-prev.txt` first, `data/` is never touched. Devices pick up the new version the next time they open Drehsel.

To switch it off, in `data/config.php`:

```php
return array (
  'auto_update' => false,
);
```

**By hand:** upload the new `drehsel-install.php` and open it.

## 📖 More

**[Full guide](MANUAL.md):** all pictures, the games, how it works, your own lists, printing, TV and projector, where your data lives, structure and extending lists and languages.

## ☕ Support and disclaimer

If you enjoy Drehsel, you can [buy me a coffee on Ko-fi](https://ko-fi.com/burnersen). ☕

Drehsel is free hobby software provided as is, without any warranty, at your own risk. As far as the law allows, the author is not liable for damages or data loss. See sections 15 and 16 of the [licence](LICENSE).

## Licence

GNU Affero General Public License v3.0, see [LICENSE](LICENSE). The fonts are licensed under the SIL Open Font License 1.1, see [app/licenses/](app/licenses/).
