---
title: "Oracle 26 v kontajneri"
date: 2026-11-28T09:38:17+01:00
draft: false
description: "Ako v domácich podmienkach čo najjednoduchšie a legálne nainštalovať a používať databázový systém Oracle."
type: posts
tags:
  - Podman
  - Kontajnery
  - Oracle
  - DB
categories:
  - Poznámky
toc: true
---

## Cieľ

Chcem v domácich podmienkach čo najjednoduchšie a legálne nainštalovať a používať databázový systém Oracle.

Konkrétne je to voľne dostupná verzia: `Oracle AI Database 26ai Free`.

Oracle ponúka túto DB okrem iného aj ako obraz kontajnera v dvoch variantoch:

- *Full* -- kompletná verzia
- *Lite* -- odľahčená verzia vhodná pre CI/CD alebo aplikácie, ktoré nepotrebujú všetky vlastnosti

---

## Riešenie

Podobne ako [PostgreSQL 19](/poznamky/2026/11/ako-spravne-nainstalovat-podman-na-debian-13/#postgres-19-v-kontajneri) nasadím Oracle DB v kontajneri ako Podman Quadlet, teda kontajner spravovaný pomocou systemd, aby prežil aj reštarty hostiteľského OS.

### Príprava

Otvorím reláciu s dedikovaným užívateľom.

```sh
sudo machinectl shell svc-podman@
```

Skontrolujem dostupnosť obrazu kontajnera.

```sh
skopeo inspect --raw docker://container-registry.oracle.com/database/free:latest | \
  jq .
```

Ak by som nechcel použiť tag `latest`, viem zobraziť všetky dostupné verzie a vybrať si konkrétnu.

```sh
skopeo list-tags docker://container-registry.oracle.com/database/free
```

Obraz pre istotu sťahujem vopred, lebo má 4,5 giga a sťahovanie bude chvíľu trvať.

```sh
podman pull container-registry.oracle.com/database/free:latest
```

Po dokončení sťahovania môžem overiť prítomnosť obrazu v lokálnom úložisku.

```sh
podman image ls
```

---

### Konfigurácia

Potrebujem adresár na konfiguračné súbory, ak ho ešte nemám vytvorený.

```sh
mkdir -p ~/.config/containers/systemd
```

Ďalej potrebujem vytvoriť konfiguračné súbory pre:

- vyhradenú sieť,
- trvalé úložisko,
- samotný DB systém.

Najskôr môžem skontrolovať, aké siete už mám vytvorené, prípadne podrobnosti o vybranej sieti.

```sh
podman network ls

podman network inspect systemd-backend
```

Ak ešte vyhradená sieť pre spojenia s DB systémom neexistuje, vytvorím jednoduchý konfig pre takú sieť.

```sh
cat << 'EOF' > ~/.config/containers/systemd/backend.network
[Network]
Internal=false
EOF
```

Ďalej potrebujem konfig pre trvalé úložisko, keďže to bude DB systém.

```sh
cat << 'EOF' > ~/.config/containers/systemd/oracle26data.volume
[Volume]
EOF
```

A do tretice to bude konfig pre samotný Oracle DB kontajner.

```sh
cat << 'EOF' > ~/.config/containers/systemd/oracle26.container
[Unit]
Description=Oracle AI Database 26ai Free Container
After=network-online.target

[Container]
Image=container-registry.oracle.com/database/free:latest
ContainerName=oracle26
Network=backend.network
PublishPort=127.0.0.1:1521:1521
ShmSize=1g
PidsLimit=512

Volume=oracle26data.volume:/opt/oracle/oradata:rw

Environment=ORACLE_PWD=oracle
Environment=ORACLE_CHARACTERSET=AL32UTF8

HealthStartPeriod=30s
HealthInterval=15s
HealthTimeout=10s
HealthRetries=5
Notify=healthy

[Service]
Restart=always
RestartSec=15
TimeoutStartSec=300
TimeoutStopSec=60
MemoryMax=4G

[Install]
WantedBy=default.target
EOF
```

Pred nasadením môžem skontrolovať syntaktickú správnosť konfiguračných súborov.

```sh
/usr/libexec/podman/quadlet -user -dryrun
echo "Exit code: $?"
```

---

### Spustenie

Ak som s konfiguráciou spokojný a kontrola neobjavila v konfigoch žiadne nezrovnalosti, tak môžem Oracle 26 v kontajneri spustiť.

Najskôr nanovo načítam systemd konfiguráciu vrátane novo vytvorených alebo zmenených Quadlet súborov a spustím Oracle DB kontajner.

```sh
systemctl --user daemon-reload
systemctl --user start oracle26.service
```

Keďže prvotné spustenie takého kolosu, ako je Oracle DB, bude chvíľu trvať (jednotky minút), tak priebežne sledujem logy spúšťanej služby v ďalšom terminály.

```sh
journalctl --user -fu oracle26.service
```

Alebo podľa Oracle dokumentácie môžem čakať na hlásenie o pripravenosti v logoch.

```sh
until podman logs oracle26 | grep 'DATABASE IS READY TO USE!'; do sleep 1; done
```

---

### Kontrola stavu

Stav spustených kontajnerov viem skontrolovať štandardným spôsobom.

```sh
podman ps
```

Alebo aj s informáciami o využitých prostriedkoch.

```sh
podman stats --no-stream
```

A Podman Quadlet kontajner môžem skontrolovať aj ako systemd službu.

```sh
systemctl --user status oracle26.service --no-pager
```

Ďalej môžem skontrolovať:

- kde je vytvorené trvalé úložisko,
- akú IP dostal kontajner,
- alebo verziu Oracle DB

```sh
podman volume inspect systemd-oracle26data --format '{{.Mountpoint}}'

podman inspect oracle26 --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}: {{$v.IPAddress}}{{end}}'

podman exec -i oracle26 sqlplus -S 'sys/oracle@FREEPDB1 as sysdba' <<'SQL'
SELECT banner_full FROM v$version;
EXIT;
SQL
```

---

### Pripojenie k DB

Ešte stále ako dedikovaný užívateľ `svc-podman`, pod ktorým sa kontajnery aj spúšťajú, sa viem ku Oracle DB pripojiť priamo v bežiacom kontajneri.

```sh
podman exec -it oracle26 sqlplus sys/oracle@FREEPDB1 as sysdba
```

Ak sa chcem pripojiť ku DB ako bežný užívateľ, potrebujem na to klienta. Napríklad rovno od Oracle -- sqlcl, a opäť ako kontajner.

Pozriem, aké verzie sú dostupné.

```sh
skopeo list-tags docker://container-registry.oracle.com/database/sqlcl
```

Najskôr vybranú verziu skontrolujem a potom ju stiahnem.

```sh
skopeo inspect --raw docker://container-registry.oracle.com/database/sqlcl:26.3.2 | \
  jq .
```

```sh
podman pull container-registry.oracle.com/database/sqlcl:26.3.2
```

Nakoniec sa môžem s klientom spusteným v kontajneri pripojiť ku DB.

```sh
podman run --rm -it --network=host \
  container-registry.oracle.com/database/sqlcl:26.3.2 \
  sys/oracle@127.0.0.1:1521/FREEPDB1 as sysdba
```

---

## Zdroj

- [Oracle Database Free](https://container-registry.oracle.com/ords/f?p=113:4:15011130088794:::4:P4_REPOSITORY,AI_REPOSITORY,AI_REPOSITORY_NAME,P4_REPOSITORY_NAME,P4_EULA_ID,P4_BUSINESS_AREA_ID:1863,1863,Oracle%20Database%20Free,Oracle%20Database%20Free,1,0&cs=3QgD2XW5Sp3KzZPfXOcJp6H9nXjebFfXOMmwS-reNTkeZ14s-dpRSNDvMuoShARppgiyBVliknlL2fNavc5H2iA)
- [Oracle SQL Command Line (SQLcl)](https://container-registry.oracle.com/ords/f?p=113:4:15011130088794:::4:P4_REPOSITORY,AI_REPOSITORY,AI_REPOSITORY_NAME,P4_REPOSITORY_NAME,P4_EULA_ID,P4_BUSINESS_AREA_ID:1184,1184,Oracle%20SQL%20Command%20Line%20%28SQLcl%29,Oracle%20SQL%20Command%20Line%20%28SQLcl%29,1,0&cs=3CtOdIJtHWdylhXLC_j5L-x8hiRHpL91De6046qTFKXFr_4vCx6zizpcjdMwcgO4iU75Im1D8V165j9cn-UnEiA)
