# Verhuizen van Hetzner (Docker) naar Plesk (Laravel Toolkit)

Stappenplan om PoetsPloeg van de Hetzner-server (`178.104.225.130`, Docker, zie
[uitrol.md](uitrol.md)) naar een Plesk-server met de **Laravel Toolkit** over te zetten.

**Werkwijze:** eerst alles opbouwen en testen op een **tijdelijk subdomein** (bijvoorbeeld
`nieuw.e-rp.nl`), terwijl Hetzner gewoon blijft draaien. Pas bij de overstap (stap 10) gaat
Hetzner in onderhoudsmodus, komt de laatste databasedump over en wordt de DNS omgezet.

> Gebruik **niet** *Een app of site importeren* (Site Import). Die verwacht WordPress, Joomla en
> dergelijke met een bereikbare MySQL-server, en kan niet bij de Docker-database.

Wat er op Hetzner draait en wat het op Plesk wordt:

| Hetzner (Docker) | Plesk |
|---|---|
| `app`: PHP 8.3-FPM | PHP 8.3 van Plesk |
| `web`: Caddy + Let's Encrypt | nginx/Apache van Plesk + Let's Encrypt-extensie |
| `scheduler`: `php artisan schedule:work` | Scheduler in de Laravel Toolkit (cron, elke minuut `schedule:run`) |
| `db`: MySQL 8.4, volume `poetsploeg_dbdata` | Plesk-database (MySQL of MariaDB) |
| volume `poetsploeg_bestanden` (`storage/app`) | `storage/app` in de app-map |
| `/opt/poetsploeg/.env` + `infra/productie.env` | één `.env` in de Laravel Toolkit |
| uitrol via GitHub Actions | *Deploy* in de Laravel Toolkit (Git-pull) |

---

## 1. Plesk voorbereiden

1. **PHP 8.3** (minimaal 8.2) met de extensies `pdo_mysql`, `intl`, `zip`, `gd`, `bcmath` en
   `opcache`. Controleer dit in Plesk via *Tools en instellingen → PHP-instellingen*.
2. **Node.js**: Plesk moet de assets kunnen bouwen (`npm run build`, Vite 8). Installeer de
   Node.js-extensie met een recente versie (22 of hoger). Lukt dat niet, zie *Assets zonder
   Node op de server* onderaan.
3. **Laravel Toolkit** en **Let's Encrypt** moeten als extensie aan staan. De Laravel-tegel in
   *Een nieuw domein toevoegen* betekent dat de Toolkit er is.
4. Controleer welke **databaseserver** Plesk gebruikt (*Tools en instellingen →
   Databaseservers*): MySQL 8 of MariaDB. Dat bepaalt of de dump bij stap 4 eerst nog een
   aanpassing nodig heeft.

## 2. Database aanmaken in Plesk

Ga op het (sub)domein naar *Databases → Database toevoegen*:

- Naam: `poetsploeg` (Plesk zet er soms een voorvoegsel voor; noteer de echte naam)
- Gebruiker: `poetsploeg` (of wat Plesk ervan maakt)
- Wachtwoord: een nieuw, lang wachtwoord (bijv. `openssl rand -hex 24`), en noteer het

Host is meestal `localhost`. Plesk laat de juiste host zien bij de database.

## 3. Gegevens ophalen van Hetzner

Op je pc:

```bash
ssh thomas@178.104.225.130
```

Op de server (`thomas` zit in de groep `docker`, dus `sudo` is alleen nodig voor `.env`):

**a. De geheimen bekijken.** Je hebt `APP_KEY` en de mailinstellingen nodig.
`APP_KEY` moet **precies hetzelfde** blijven. Anders werken de tweestapsverificatie-geheimen en
andere versleutelde gegevens in de database niet meer.

```bash
sudo cat /opt/poetsploeg/.env
```

**b. De databasedump maken** (voor de test; bij de overstap doe je dit opnieuw):

```bash
docker exec poetsploeg-db-1 sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --routines --triggers --no-tablespaces --default-character-set=utf8mb4 poetsploeg' | gzip > ~/poetsploeg.sql.gz
```

**c. Het volume met bestanden inpakken** (`storage/app`; waarschijnlijk klein of leeg):

```bash
docker run --rm -v poetsploeg_bestanden:/data:ro -v "$HOME":/backup alpine tar czf /backup/bestanden.tgz -C /data .
```

Daarna, op je **pc** (in een nieuw venster), de bestanden ophalen:

```bash
scp thomas@178.104.225.130:poetsploeg.sql.gz thomas@178.104.225.130:bestanden.tgz .
```

## 4. Database importeren in Plesk

**Gebruikt Plesk MariaDB?** MySQL 8.4 schrijft de collatie `utf8mb4_0900_ai_ci`, en de meeste
MariaDB-versies kennen die niet. De import mislukt dan met *Unknown collation*. Pas de dump
eerst aan (Linux/macOS of Git Bash):

```bash
gunzip -c poetsploeg.sql.gz | sed 's/utf8mb4_0900_ai_ci/utf8mb4_unicode_ci/g' | gzip > poetsploeg-mariadb.sql.gz
```

Gebruikt Plesk MySQL 8, dan kan de dump zoals hij is.

Importeren: *Databases → poetsploeg → Dump importeren* en upload het `.sql.gz`-bestand.

## 5. Domein aanmaken met de Laravel Toolkit

1. **Deploy-sleutel voor GitHub.** De repository is privé, dus Plesk heeft leestoegang nodig.
   In de Laravel-wizard (bron: Git-repository) laat Plesk een **publieke SSH-sleutel** zien.
   Zet die in GitHub bij *th0547/PoetsPloeg → Settings → Deploy keys → Add deploy key*, en laat
   *Allow write access* **uit**.
2. *Een nieuw domein toevoegen → Laravel*:
   - Domein: eerst het tijdelijke subdomein, bijvoorbeeld `nieuw.e-rp.nl`. Zet bij je
     domeinregistrar een A-record (en AAAA als Plesk IPv6 heeft) voor dat subdomein naar de
     Plesk-server.
   - Repository: `git@github.com:th0547/PoetsPloeg.git`, branch `main`
   - PHP-versie: 8.3
3. Controleer dat de **document root** naar `public/` wijst (de Toolkit doet dat normaal zelf).
   Alleen `public/` mag van buitenaf bereikbaar zijn.

## 6. `.env` invullen (Laravel Toolkit → *.env*-tabblad)

Op Hetzner is de configuratie verdeeld over drie plekken: `/opt/poetsploeg/.env` (geheimen),
`infra/productie.env` (instellingen) en vaste waarden in `infra/compose.yaml`. Op Plesk komt
alles in één `.env`:

```dotenv
APP_NAME=PoetsPloeg
APP_ENV=production
APP_DEBUG=false
# Overnemen van Hetzner, precies zoals hij daar staat (begint met base64:)
APP_KEY=
# Eerst het testdomein; bij de overstap naar https://e-rp.nl
APP_URL=https://nieuw.e-rp.nl
APP_LOCALE=nl
APP_FALLBACK_LOCALE=nl

LOG_CHANNEL=daily
LOG_LEVEL=info

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=poetsploeg
DB_USERNAME=poetsploeg
# Het nieuwe wachtwoord uit stap 2
DB_PASSWORD=

SESSION_DRIVER=database
SESSION_SECURE_COOKIE=true
CACHE_STORE=database
QUEUE_CONNECTION=sync

# Overnemen van Hetzner (Brevo); MAIL_MAILER=log als Brevo nog niet is ingesteld
MAIL_MAILER=smtp
MAIL_HOST=smtp-relay.brevo.com
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_FROM_ADDRESS=planning@e-rp.nl
MAIL_FROM_NAME=PoetsPloeg

POETSPLOEG_SECURITY_CONTACT=mailto:security@e-rp.nl
POETSPLOEG_GENERATE_WEEKS_AHEAD=12
```

Niet meer nodig: `POETSPLOEG_DOMEIN` (was voor Caddy) en `DB_ROOT_PASSWORD`.

Pas de namen bij `DB_*` aan als Plesk een voorvoegsel heeft toegevoegd.

## 7. Deploy-opdrachten en eerste deploy

Zet in de Laravel Toolkit bij de deploy-instellingen deze opdrachten (Composer, npm en
artisan staan daar elk als eigen stap of in een deploy-script):

```bash
composer install --no-dev --optimize-autoloader --no-interaction
npm ci
npm run build
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache
```

`migrate --force` hoort ná de database-import (stap 4). Dan voert hij alleen migraties uit die
nieuwer zijn dan de dump. Gebruik **nooit** `--seed` of `migrate:fresh`.

Start daarna de eerste deploy.

**Bestanden terugzetten** (alleen als `bestanden.tgz` iets bevat): pak hem in Plesk via
*Bestanden* uit in `storage/app/` van de app. Controleer dat de bestanden van de
abonnementsgebruiker zijn.

## 8. Plesk-instellingen

**Scheduler.** Zet in de Laravel Toolkit de **Scheduler** aan. Die draait elke minuut
`php artisan schedule:run`, en `routes/console.php` regelt de rest (planning aanvullen om
02:15, pandkennis elk uur, beschikbaarheidsherinneringen, logboek opruimen). Zonder scheduler
loopt de planning na verloop van tijd leeg.

Heeft de Toolkit geen Scheduler-knop, maak dan een *Geplande taak* (cron) die elke minuut
draait:

```bash
cd /var/www/vhosts/<domein>/<app-map> && /opt/plesk/php/8.3/bin/php artisan schedule:run
```

**PHP-instellingen** (domein → *PHP*), gelijk aan `docker/productie/php.ini`:

- `memory_limit` = 256M
- `upload_max_filesize` = 10M, `post_max_size` = 12M
- `date.timezone` = Europe/Amsterdam
- `display_errors` = Off, `expose_php` = Off
- opcache aan

**SSL.** Vraag via *SSL/TLS-certificaten → Let's Encrypt* een certificaat aan voor het
(sub)domein. Zet daarna *HTTP doorsturen naar HTTPS* en *HSTS* aan.

**Beveiligingsheaders.** Caddy zette die op Hetzner. Zet ze in Plesk bij *Apache- en
nginx-instellingen → Aanvullende nginx-instructies*:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

**Links met `http://` in plaats van `https://`?** Dan ziet Laravel de proxy van Plesk niet als
vertrouwd. Zet dan `TRUSTED_PROXIES=127.0.0.1` in `.env` en draai `php artisan config:cache`
opnieuw.

## 9. Testen op het tijdelijke subdomein

- `https://nieuw.e-rp.nl/gezond` geeft een gezond antwoord
- inloggen als planner werkt, inclusief tweestapsverificatie met je bestaande app (werkt dat
  niet, dan klopt `APP_KEY` niet)
- planning, medewerkers en panden zijn er (de data uit de dump)
- mail werkt (Laravel Toolkit → *Artisan*, of SSH in Plesk):
  `php artisan poetsploeg:test-mail jouw@adres.nl`
- de scheduler draait: `php artisan schedule:list` laat de taken zien. Kijk na een uur of de
  Toolkit/cron hem heeft uitgevoerd.

## 10. De echte overstap

Doe dit op een rustig moment. Reken op ongeveer een uur, plus de tijd die de DNS nodig heeft.

1. **Een dag van tevoren:** zet bij de registrar de TTL van de A- en AAAA-records van `e-rp.nl`
   laag (bijv. 300 seconden).
2. **Hetzner in onderhoudsmodus**, zodat er niets meer verandert:

   ```bash
   docker exec poetsploeg-app-1 php artisan down
   ```

3. Maak de **definitieve dump** (stap 3b, en 3c als er bestanden zijn) en haal hem op.
4. Leeg in Plesk de database (of maak hem opnieuw aan) en **importeer** de nieuwe dump
   (stap 4).
5. Voeg in Plesk het echte domein `e-rp.nl` toe aan dit abonnement (of hernoem het testdomein),
   en zet `APP_URL=https://e-rp.nl` in `.env`. Draai daarna opnieuw:

   ```bash
   php artisan migrate --force
   php artisan config:cache
   ```

6. **DNS omzetten:** de A- en AAAA-records van `e-rp.nl` naar het IP-adres van de Plesk-server.
   Laat de overige records staan: Brevo (Brevo-code, DKIM, DMARC) en eventuele mailrecords.
   Verhuis je ook de **nameservers** naar Plesk, zet die Brevo-records dan opnieuw in de
   DNS-zone van Plesk. Anders belandt de mail in spam of weigert Brevo hem.
7. Zodra de DNS naar Plesk wijst: **Let's Encrypt** voor `e-rp.nl` (en `www.`) aanvragen.
8. Test opnieuw zoals in stap 9, nu op `https://e-rp.nl`.

## 11. Na de overstap

- **GitHub-uitrol uitzetten.** Anders rolt elke merge naar `main` nog naar Hetzner uit. Zet in
  GitHub *Actions → Uitrol → ⋯ → Disable workflow* (en hetzelfde voor *Onderhoud*). Haal
  daarna de secrets `UITROL_*` weg uit de environment `productie`. Nieuwe versies komen
  voortaan via *Deploy* in de Laravel Toolkit; die kan ook automatisch deployen na een push.
- **Back-ups** instellen in Plesk (*Back-upbeheer*), inclusief de database, liefst naar externe
  opslag.
- **Hetzner een week laten staan** (in onderhoudsmodus) als terugvaloptie. Verwijder daarna de
  server in de Hetzner Console, en ook de Hetzner-snapshots en -back-ups als je die had.
- `docs/uitrol.md`, `infra/` en `scripts/server/` beschrijven daarna niet meer de echte situatie.
  Werk ze bij of verwijder ze in een aparte PR.

---

### Assets zonder Node op de server

Heeft Plesk geen Node 22+, bouw de assets dan op je pc en zet ze erop:

```bash
npm ci
```

```bash
npm run build
```

Upload daarna de map `public/build` naar `public/build` van de app (via *Bestanden* of SFTP).
Haal `npm ci` en `npm run build` uit de deploy-opdrachten. Let op: na elke wijziging aan CSS of
JavaScript moet je dit opnieuw doen, want `public/build` staat niet in git.
