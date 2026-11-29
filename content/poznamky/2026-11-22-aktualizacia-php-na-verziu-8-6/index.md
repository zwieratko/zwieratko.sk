---
title: "Aktualizácia PHP na verziu 8.6"
date: 2026-11-22T17:15:05+01:00
draft: false
description: "Ako aktualizovať PHP na najnovšiu dostupnú verziu 8.6 v prostredí operačného systému Debian / Ubuntu."
type: posts
tags:
  - PHP
  - Linux
  - Debian
  - Caddy
categories:
  - Poznámky
toc: true
---

## Cieľ

Chcem aktualizovať PHP na najnovšiu dostupnú verziu v prostredí operačného systému z rodiny Debian.

PHP je populárny, obľúbený a výkonný serverový programovací jazyk. [Aktívna podpora](https://www.php.net/supported-versions.php) pre PHP verziu 8.4 potrvá ešte do konca roka 2026, potom už bude dostávať len bezpečnostné opravy.

Debian 12 má predvolenú verziu 8.2 (už len bezpečnostné záplaty do 31.12.2026), Debian 13 má predvolenú verziu 8.4, Ubuntu 24.04 LTS má PHP vo verzii 8.3 (už len bezpečnostné záplaty do 31.12.2027) a Ubuntu 26.04 LTS vo verzii 8.5.

Ja by som však chcel nainštalovať alebo aktualizovať systém na čerstvo vydanú verziu [PHP 8.6](https://www.php.net/releases/8.6/en.php).

---

## Upozornenie

Novšie verzie PHP prinášajú zlepšenia, opravy a zrýchlenie, no môžu tiež odstrániť niektoré vlastnosti alebo priniesť nové chyby. Prechod na novú verziu PHP môže narušiť funkčnosť systému! Na toto nesmiem zabudnúť. Pred prechodom je potrebné vyskúšať novšiu verziu na neprodukčných serveroch.

---

## Riešenie

Najskôr nainštalujem potrebné pomocné programy, ďalej podpisový kľúč k repozitáru, potom pridám [Ondrejov](https://deb.sury.org/) repozitár medzi zdroje (ak ho ešte nemám) a nakoniec zdroje aktualizujem. Ak som už mal nainštalovanú nejakú verziu PHP, s veľkou pravdepodobnosťou bude k dispozícii množstvo aktualizácií.

```sh
sudo apt install apt-transport-https lsb-release curl

# OpenPGP kľúč k repozitáru
curl -fsSL https://packages.sury.org/php/apt.gpg | sudo gpg --dearmor -o /usr/share/keyrings/deb.sury.org-php.gpg

# Pridanie repozitára
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list'

sudo apt update
```

---

### Audit a inventarizácia (len čítanie)

```bash
# 1. Prehľad nainštalovaných PHP balíkov a verzií
dpkg -l | awk '/^ii  php/ {print $2, $3}' | sort

# 2. Ktoré PHP-FPM služby sú aktívne a povolené v systemd
systemctl list-units --type=service --all | grep -E 'php.*fpm'

# 3. Na ktorých socketoch
ss -x -a | grep fpm

# 4. Bežiace PHP procesy (FPM, CLI, worker procesy)
ps aux | grep -E '[p]hp'

# 5. Aktuálne nastavená predvolená CLI verzia a alternatívy
php -v
update-alternatives --display php

# 6. Zoznam načítaných modulov v aktívnej verzii 8.5 (CLI aj FPM)
php8.5 -m
php-fpm8.5 -m 2>/dev/null || /usr/sbin/php-fpm8.5 -m

# 7. Kontrola cron úloh, ktoré môžu volať konkrétne binárky (napr. /usr/bin/php8.3)
grep -rn "php" /etc/cron* /var/spool/cron/ 2>/dev/null

# 8. Kontrola konfigu webového servera Caddy
grep -i 'php' /etc/caddy/Caddyfile
```

---

### Záloha, kontrola dostupnosti 8.6 a detekcia úprav v /etc/php/8.5

```bash
# 1. Lokálna záloha konfigurácie PHP, Caddyfile a zoznamu balíkov
sudo mkdir -p /root/backup-php-migration
sudo cp -va /etc/php /root/backup-php-migration/etc-php
sudo cp -va /etc/caddy/Caddyfile /root/backup-php-migration/Caddyfile.bak
dpkg --get-selections | grep php | sudo tee /root/backup-php-migration/php-packages.list > /dev/null

# 2. Overenie dostupnosti balíkov PHP 8.6 v Suryho repozitári
apt-cache policy php8.6 php8.6-fpm php8.6-cli php8.6-curl php8.6-sqlite3

# 3. Kontrola vlastných (nepredvolených) úprav v PHP 8.5 konfigurácii
grep -rnE '^[^;#[:space:]]' /etc/php/8.5/fpm/pool.d/
diff -u /usr/lib/php/8.5/php.ini-production /etc/php/8.5/fpm/php.ini || true
diff -u /usr/lib/php/8.5/php.ini-production /etc/php/8.5/cli/php.ini || true
```

---

### Inštalácia PHP 8.6 a porovnanie verzii

```bash
# 1. Inštalácia PHP 8.6 s identickou sadou rozšírení ako 8.5
sudo apt install -y php8.6 php8.6-cli php8.6-common php8.6-curl php8.6-fpm php8.6-readline php8.6-sqlite3

# 2. Validácia syntaxe konfigurácie PHP-FPM 8.6
sudo php-fpm8.6 -t

# 3. Overenie, že bežia obe FPM inštancie na vlastných socketoch
systemctl status php8.6-fpm --no-pager
ss -x -a | grep fpm

# 4. Kontrola verzie CLI a načítaných modulov (porovnanie s 8.5)
php -v
diff -u <(php8.5 -m) <(php8.6 -m) || true
```

---

### Prepnutie Caddy na PHP 8.6 a verifikácia

```bash
# 1. Prepnutie socketu v /etc/caddy/Caddyfile z 8.5 na 8.6 a kontrola diffu
sudo sed -i 's|php8\.5-fpm\.sock|php8.6-fpm.sock|g' /etc/caddy/Caddyfile
sudo diff -u /root/backup-php-migration/Caddyfile.bak /etc/caddy/Caddyfile || true

# 2. Validácia syntaxe Caddyfile a graceful reload Caddy
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy

# 3. Zastavenie a zakázanie automatického štartu php8.5-fpm (ostáva ako rezerva)
sudo systemctl disable --now php8.5-fpm

# 4. Overenie aktívneho socketu, stavu služieb a FPM logu 8.6
ss -x -a | grep fpm
systemctl status caddy php8.6-fpm --no-pager
sudo tail -n 20 /var/log/php8.6-fpm.log
```

---

### Čisté odstránenie starých verzií (PHP 8.3 a 8.4)

```bash
# 1. Dry-run (simulácia) – overenie, že apt siahne len na php8.3* a php8.4*
sudo apt purge --simulate 'php8.3*' 'php8.4*'

# 2. Ak v simulácii nie je nič neočakávané, vykonáme ostré odstránenie a autoremove
sudo apt purge -y 'php8.3*' 'php8.4*'
sudo apt autoremove --purge

# 3. Kontrola, či v /etc/php/ neostali prázdne zvyšky po 8.3 / 8.4
ls -la /etc/php/
```

---

### Finálna kontrola stavu systému

```bash
# 1. Prehľad nainštalovaných PHP balíkov a verzií
dpkg -l | awk '/^ii  php/ {print $2, $3}' | sort

# 2. Ktoré PHP-FPM služby sú aktívne a povolené v systemd
systemctl list-units --type=service --all | grep -E 'php.*fpm'

# 3. Aktuálne nastavená predvolená CLI verzia a alternatívy
php -v
update-alternatives --display php

# 4. Zlyhané systemd služby
systemctl --failed

df -h /
free -hv
```

---

## Zdroj

- [php 8.6](https://www.php.net/releases/8.6/en.php)
- [DEB.SURY.ORG](https://deb.sury.org/#supported-releases)
