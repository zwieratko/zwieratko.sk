---
title: "Aktualizácia Alpine Linuxu na verziu 3.25"
date: 2026-12-04T20:03:37+01:00
draft: false
description: "Ako viem klasicky nainštalovaný Alpine Linux aktualizovať na najnovšiu dostupnú verziu 3.25.0."
type: posts
tags:
  - Alpine Linux
  - Linux
categories:
  - Poznámky
toc: true
---

## Cieľ

Chcem klasicky nainštalovaný Alpine Linux aktualizovať na najnovšiu dostupnú verziu 3.25.0.

---

## Riešenie

Alpine Linux nie je typická linuxová distribúcia, ktorú by si človek inštaloval na disk, ale vylúčené to nie je. 😉

A preto, ak už ju mám z akéhokoľvek dôvodu nainštalovanú a chcem ju udržiavať aktuálnu, musím z času na čas vykonať aj prechod na novšie vydanie.

### Kontrola stavu

Overím si verziu vydania, jadra aj verziu v repozitároch.

```sh
cat /etc/alpine-release

uname -a

cat /etc/apk/repositories
```

---

### Príprava

Tak ako pred každým upgradom, všetky nainštalované balíky najskôr aktualizujem na najnovšiu dostupnú verziu v aktuálnom vydaní.

```sh
doas apk update

doas apk upgrade
```

---

### Aktualizácia

Upravím číslo verzie v nastavení repozitárov.

```sh
doas sed -i 's/v3\.24/v3.25/g' /etc/apk/repositories
```

Pre istotu môžem overiť upravený konfig.

```sh
cat /etc/apk/repositories
```

Aktualizujem informácie o balíkoch.

```sh
doas apk update
```

Aktualizujem balíčkovací systém a jeho závislosti.

```sh
doas apk add --upgrade apk-tools
```

A nakoniec aktualizujem všetky nainštalované balíky na najnovšiu verziu v novom vydaní.

```sh
doas apk upgrade --available
```

Na záver zapíšem všetky dáta z vyrovnávacej pamäte na disk a systém korektne reštartujem.

```sh
doas sync

doas reboot
```

---

### Kontrola stavu

Overím si verziu vydania, jadra aj verziu v repozitároch po aktualizácii.

```sh
cat /etc/alpine-release

uname -a

cat /etc/apk/repositories
```

---

### Súbory `.apk-new`

Pri aktualizácii balíkov apk neprepisuje konfiguračné súbory, ktoré som upravil. Namiesto toho vedľa nich uloží novú verziu s príponou `.apk-new` (v reálnom priebehu nižšie napríklad `etc/passwd.apk-new` alebo `etc/fstab.apk-new`). Po reštarte preto vyhľadám všetky takéto súbory.

```sh
find /etc -name '*.apk-new'
```

Každý nájdený súbor porovnám s aktuálnym konfiguračným súborom a podľa potreby do neho prenesiem zmeny. Potom súbor `.apk-new` zmažem.

---

### Reálny priebeh

{{< collapse "Zobraziť podrobnosti." >}}

```
alpine1:~$
alpine1:~$ doas apk update
v3.25.0-33-gdc765d00108 [https://dl-cdn.alpinelinux.org/alpine/v3.25/main]
v3.25.0-32-gb4457bdea9f [https://dl-cdn.alpinelinux.org/alpine/v3.25/community]
OK: 28698 distinct packages available
alpine1:~$
alpine1:~$
alpine1:~$ doas apk add --upgrade apk-tools
(1/1) Upgrading musl (1.2.6-r3 -> 1.2.6-r7)
OK: 73.0 MiB in 60 packages
alpine1:~$
alpine1:~$
alpine1:~$ doas apk upgrade --available
( 1/59) Upgrading alpine-baselayout-data (3.7.2-r1 -> 3.8.0-r0)
  Installing file to etc/fstab.apk-new
  Installing file to etc/group.apk-new
  Installing file to etc/hostname.apk-new
  Installing file to etc/inittab.apk-new
  Installing file to etc/passwd.apk-new
  Installing file to etc/shadow.apk-new
( 2/59) Upgrading busybox (1.37.0-r32 -> 1.38.0-r9)
  Installing file to etc/udhcpc/udhcpc.conf.apk-new
  Executing busybox-1.38.0-r9.post-upgrade
( 3/59) Upgrading busybox-binsh (1.37.0-r32 -> 1.38.0-r9)
( 4/59) Upgrading alpine-baselayout (3.7.2-r1 -> 3.8.0-r0)
  Executing alpine-baselayout-3.8.0-r0.pre-upgrade
  Executing alpine-baselayout-3.8.0-r0.post-upgrade
( 5/59) Replacing bridge (1.5-r5 -> 1.5-r5)
( 6/59) Replacing ifupdown-ng (0.13.0-r0 -> 0.13.0-r0)
( 7/59) Upgrading openrc-user (0.63.2-r0 -> 0.64.3-r1)
( 8/59) Upgrading libcap2 (2.78-r0 -> 2.78-r1)
( 9/59) Upgrading openrc (0.63.2-r0 -> 0.64.3-r1)
  Executing openrc-0.64.3-r1.post-upgrade
(10/59) Upgrading mdev-conf (4.10-r0 -> 4.11-r0)
(11/59) Upgrading busybox-mdev-openrc (1.37.0-r32 -> 1.38.0-r9)
(12/59) Upgrading alpine-conf (3.22.0-r0 -> 3.23.0-r0)
(13/59) Replacing alpine-keys (2.6-r0 -> 2.6-r0)
(14/59) Upgrading alpine-release (3.24.4-r0 -> 3.25.0-r0)
(15/59) Replacing libcrypto3 (3.5.10-r0 -> 3.5.10-r0)
(16/59) Replacing libssl3 (3.5.10-r0 -> 3.5.10-r0)
(17/59) Upgrading ssl_client (1.37.0-r32 -> 1.38.0-r9)
(18/59) Replacing zlib (1.4-r0 -> 1.4-r0)
(19/59) Replacing libapk (3.0.11-r0 -> 3.0.11-r0)
(20/59) Replacing ca-certificates-bundle (20261020-r0 -> 20261020-r0)
(21/59) Replacing apk-tools (3.0.11-r0 -> 3.0.11-r0)
(22/59) Upgrading busybox-openrc (1.37.0-r32 -> 1.38.0-r9)
(23/59) Upgrading busybox-suid (1.37.0-r32 -> 1.38.0-r9)
(24/59) Upgrading scanelf (1.3.9-r1 -> 1.3.11-r0)
(25/59) Upgrading musl-utils (1.2.6-r3 -> 1.2.6-r7)
(26/59) Upgrading alpine-base (3.24.4-r0 -> 3.25.0-r0)
(27/59) Replacing doas (6.8.2-r8 -> 6.8.2-r8)
  Executing doas-6.8.2-r8.post-upgrade
(28/59) Upgrading libeconf (0.8.3-r0 -> 0.8.8-r0)
(29/59) Upgrading libblkid (2.42.3-r1 -> 2.42.4-r3)
(30/59) Replacing libcom_err (1.47.4-r0 -> 1.47.4-r0)
(31/59) Replacing e2fsprogs-libs (1.47.4-r0 -> 1.47.4-r0)
(32/59) Upgrading libuuid (2.42.3-r1 -> 2.42.4-r3)
(33/59) Replacing e2fsprogs (1.47.4-r0 -> 1.47.4-r0)
(34/59) Upgrading linux-firmware-none (20260519-r0 -> 20261124-r0)
(35/59) Replacing xz-libs (5.8.4-r0 -> 5.8.4-r0)
(36/59) Replacing zstd-libs (1.6.0-r1 -> 1.6.0-r1)
(37/59) Upgrading kmod (34.2-r1 -> 34.4-r0)
(38/59) Replacing lddtree (1.27-r0 -> 1.27-r0)
(39/59) Upgrading device-mapper-libs (2.03.35-r3 -> 2.03.44-r1)
(40/59) Upgrading json-c (0.18-r1 -> 0.19-r1)
(41/59) Upgrading cryptsetup-libs (2.8.6-r0 -> 2.8.8-r0)
(42/59) Upgrading kmod-libs (34.2-r1 -> 34.4-r0)
(43/59) Upgrading mkinitfs (3.14.1-r0 -> 3.15.0-r0)
  Installing file to etc/mkinitfs/mkinitfs.conf.apk-new
  Executing mkinitfs-3.15.0-r0.post-upgrade
(44/59) Upgrading linux-virt (6.18.66-r0 -> 7.3.7-r1)
(45/59) Upgrading openssh-keygen (10.3_p1-r2 -> 10.6_p2-r0)
(46/59) Upgrading ncurses-terminfo-base (6.6_p20260516-r0 -> 6.6_p20261114-r0)
(47/59) Upgrading libncursesw (6.6_p20260516-r0 -> 6.6_p20261114-r0)
(48/59) Upgrading libedit (20260508.3.1-r1 -> 20260512.3.1-r0)
(49/59) Upgrading openssh-client-common (10.3_p1-r2 -> 10.6_p2-r0)
(50/59) Upgrading openssh-client-default (10.3_p1-r2 -> 10.6_p2-r0)
(51/59) Upgrading openssh-sftp-server (10.3_p1-r2 -> 10.6_p2-r0)
(52/59) Upgrading openssh-server-common (10.3_p1-r2 -> 10.6_p2-r0)
(53/59) Upgrading openssh-server-common-openrc (10.3_p1-r2 -> 10.6_p2-r0)
(54/59) Upgrading openssh-server (10.3_p1-r2 -> 10.6_p2-r0)
  Executing openssh-server-10.6_p2-r0.post-upgrade
  *
  * The sshd service will now be restarted.
  *
  * This is a special exception to our rule
  * of not managing services through apk.
  *
  * Openssh version 10.4_p1 brought in a change to
  * ssh-session that requires restarting sshd to
  * allow logging in after upgrade.
  *
  * This restart of sshd is to prevent you
  * from being locked out of your system
  * during or after the upgrade.
  *
  *  * Caching service dependencies ... [ ok ]
  * ssh-keygen: generating new host keys: MLDSA44-ED25519
  *  * Stopping sshd ... [ ok ]
  *  * Starting sshd ... [ ok ]
(55/59) Upgrading openssh (10.3_p1-r2 -> 10.6_p2-r0)
(56/59) Replacing openssl (3.5.10-r0 -> 3.5.10-r0)
(57/59) Upgrading mtools (4.0.49-r0 -> 4.0.50-r0)
(58/59) Upgrading blkid (2.42.3-r1 -> 2.42.4-r3)
(59/59) Replacing syslinux (6.04_pre1-r19 -> 6.04_pre1-r19)
  Installing file to etc/update-extlinux.conf.apk-new
  Executing syslinux-6.04_pre1-r19.post-upgrade
Executing busybox-1.38.0-r9.trigger
Executing kmod-34.4-r0.trigger
Executing mkinitfs-3.15.0-r0.trigger
* creating /boot/initramfs-virt for 7.3.7-1-virt
Executing syslinux-6.04_pre1-r19.trigger
* /boot is device /dev/vda1
OK: 74.0 MiB in 60 packages
alpine1:~$
alpine1:~$
```

{{< /collapse >}}

---

## Zdroj

- [Upgrading Alpine Linux to a new release branch](https://wiki.alpinelinux.org/wiki/Upgrading_Alpine_Linux_to_a_new_release_branch)
