---
title: "Virtualizácia Alpine Linuxu v OpenBSD (vmm/vmd)"
date: 2026-11-24T18:57:56+01:00
draft: false
description:
type: posts
tags:
  - OpenBSD
  - Virtualizácia
  - Alpine Linux
categories:
  - Poznámky
toc: true
---

## Cieľ

Chcem v prostredí operačného systému OpenBSD vytvoriť linuxový virtuálny stroj, s malou distribúciou ako je napríklad Alpine Linux.

---

## Riešenie

### Nastavenie OpenBSD

Aby som mohol používať OpenBSD hypervízor vmm, musí procesor podporovať hardvérovú virtualizáciu. To zistím najľahšie priamo z hlásení jadra.

Pre oboch hlavných výrobcov CPU sú to rôzne pomenované technológie, ktoré potrebujem nájsť vo výpise:

- Intel
  - VMX -- Intel VT-x
  - EPT -- Extended Page Tables
- AMD
  - SVM -- AMD-V
  - RVI -- Rapid Virtualization Indexing

Ďalej môžem nainštalovať / aktualizovať firmware a povoliť sieťový prístup z VM do hostiteľského OS. Toto stačí vykonať raz, nastavenie ostane uložené v konfiguračných súboroch.

```bash
# Overenie možnosti virtualizácie
dmesg | grep -E "cpu0:|vmm0 at"
dmesg | grep -E '(VMX/EPT|SVM/RVI)'

# Kontrola dostupnosti aktualizácii pre firmvér
doas fw_update -n

# Povolenie IP forwardingu (jednorázovo)
doas cp -v /etc/sysctl.conf /etc/sysctl.conf.bck
doas sysctl net.inet.ip.forwarding=1
echo 'net.inet.ip.forwarding=1' | doas tee -a /etc/sysctl.conf

# Povolenie NAT pre IP z VM (jednorázovo)
doas cp -v /etc/pf.conf /etc/pf.conf.bck
echo 'match out on egress from 100.64.0.0/10 to any nat-to (egress:0)' | doas tee -a /etc/pf.conf
doas pfctl -nf /etc/pf.conf
doas pfctl -f /etc/pf.conf
```

---

### Príprava virtualizácie

Vyberiem a stiahnem si požadovaný ISO obraz Alpine Linuxu, napríklad z kategórie [virtual](https://alpinelinux.org/downloads/).

V tej istej ceste môžem rovno aj vytvoriť prázdny [qcow2](https://www.qemu.org/docs/master/interop/qcow2.html) disk.

Keďže by som tú VM chcel spúšťať ako neprivilegovaný užívateľ, tak to môžem sťahovať/vytvárať v domácom priečinku daného užívateľa.

Ďalej si vytvorím konfiguračný súbor [/etc/vm.conf](https://man.openbsd.org/vm.conf.5) so základnými parametrami VM, a okrem cesty ku vytvoreného disku, nastavím aj cestu ku inštalačnému ISO obrazu.

Potom zapnem a spustím virtualizačného démona [vmd](https://man.openbsd.org/vmd.8) a nakoniec spustím aj samotnú VM pomocou [vmctl](https://man.openbsd.org/vmctl.8) a rovno sa pripojím ku sériovej konzole spustenej VM.

```bash
# Stiahnutie ISO a vytvorenie prázdneho 4 GB qcow2 disku
mkdir -p ~/vmm
cd ~/vmm
ftp https://dl-cdn.alpinelinux.org/alpine/v3.24/releases/x86_64/alpine-virt-3.24.4-x86_64.iso
vmctl create -s 4G ~/vmm/alpine-base.qcow2

# Konfigurácia vmd pre inštaláciu z ISO
doas tee /etc/vm.conf << 'EOF'
vm "alpine1" {
    memory 512M
    disable
    owner rado
    cdrom "/home/rado/vmm/alpine-virt-3.24.4-x86_64.iso"
    disk "/home/rado/vmm/alpine-base.qcow2"
    local interface
}
EOF

# Spustenie virtualizačnej služby
doas rcctl enable vmd
doas rcctl start vmd

# Spustenie VM a pripojenie ku sériovej konzole
vmctl start -c alpine1
```

---

### Inštalácia Alpine Linuxu

Ďalej budem pokračovať už vo vnútri spustenej VM.

Cez sériovú konzolu sa prihlásim ako "root", bez hesla.

Najskôr nastavím a sieť, aktivujem sieťové rozhranie, spustím DHCP klienta a pridám službu `networking` do runlevelu boot v [OpenRC](https://wiki.alpinelinux.org/wiki/OpenRC), aby došlo k spustenie sieťovej služby počas bootovania systému.

Ďalej nastavím príhodné meno systému, pridám štandardné repozitáre, aktualizujem z nich údaje o balíkoch a doinštalujem OpenSSH server. Ten potom pridám podobne ako sieť do zoznamu služieb ktoré sa majú spustiť po zavedení OS (iný runlevel).

Nakoniec nainštalujem Alpine Linux na disk a po úspešnom dokončení inštalácie systém vypnem.

```bash
# Nastavenie siete
mkdir -p /etc/udhcpc
echo 'RESOLV_CONF="NO"' > /etc/udhcpc/udhcpc.conf
echo 'nameserver 1.1.1.1' > /etc/resolv.conf

cat << 'EOF' > /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
EOF

ip link set eth0 up
udhcpc -i eth0
rc-update add networking boot

# Nastavenie hostname
setup-hostname alpine1

# Pridanie repozitárov
cat << 'EOF' > /etc/apk/repositories
https://dl-cdn.alpinelinux.org/alpine/v3.24/main
https://dl-cdn.alpinelinux.org/alpine/v3.24/community
EOF

# Doinštalovanie OpenSSH servera
apk update
apk add doas openssh

# Nastavenie spustenia OpennSSH servera po štarte
rc-update add sshd default

# Nainštalovanie Alpine Linuxu na VM disk
setup-disk -m sys /dev/vda

# Korektné vypnutie VM
poweroff
```

---

### Nastavenie virtualizácie

Na chvíľu zase v hostiteľskom OpenBSD, upravím VM konfigurák tak, že odoberiem jeden riadok s cestou ku ISO obrazu, keďže už môžem Alpine Linux zavádzať z disku.

Znovu načítam zmenenú konfiguráciu VM a spustím VM a ešte posledný krát sa pripojím cez konzolu.

```bash
# Úprava konfigurácia vmd pre bežné spúštanie
doas tee /etc/vm.conf << 'EOF'
vm "alpine1" {
    memory 512M
    disable
    owner rado
    disk "/home/rado/vmm/alpine-base.qcow2"
    local interface
}
EOF

# Opätovné načítanie upravenej konfigurácie
doas rcctl reload vmd

# Spustenie VM a pripojenie ku sériovej konzole
vmctl start -c alpine1
```

---

### Nastavenie Alpine Linuxu

Pokračujem ďalej vo VM, cez sériovu kozolu sa prihlásim zase ako `root`.

Vytvorím bežného užívateľa `alpine`, pridám ho do skupiny `wheel`, aby mohol vykonávať administratívne úlohy.

Bezpečne vytvorím v domácom priečinku novovytvoreného užívateľa priečinok `.ssh` a v ňom súbor `authorized_keys` s kľúčmi užívateľov/identít, ktorým chcem umožniť prihlasovať sa ako užívateľ alpine.

Nakoniec vykonám zbežnú kontrolu, overím si prítomnosť novovytvoreného užívateľa `alpine` v príslušných konfigoch, existenciu a obsah konfiguráku s kľúčmi a aj vlastnosti samotného užívateľa alpine.

Pred vypnutím VM ešte nesmiem zabudnuť overiť či je OpenSSH služba nastavená tak aby sa spustila po zavedení Alpine Linuxu, keďže najbližšie už by som sa chcel prihlásiť cez SSH a nie cez sériovú konzolu.

```bash
# Prihlásiť sa ako "root", bez hesla

# Vytvorenie bežného užívateľa
adduser -D alpine
addgroup alpine wheel
passwd -u alpine
mkdir -p /etc/doas.d
echo 'permit nopass :wheel' > /etc/doas.d/wheel.conf

# Bezpečné pridanie SSH kľúčov
install -d -o alpine -g alpine -m 700 /home/alpine/.ssh

cat << 'EOF' > /home/alpine/.ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMu8XrIjv/K2pXVQhlkrOApwofzbfYGwg2qAnjCl/ctk rado@openbsd-20260725
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIBcz5mqedOJiIQsQwkkd9+AxuvLq7HuIuf96VG5c2rL radovan@m4-zw
EOF

chown alpine:alpine /home/alpine/.ssh/authorized_keys
chmod 600 /home/alpine/.ssh/authorized_keys

# Záverečná kontrola
grep alpine /etc/passwd /etc/group
ls -la /home/alpine/.ssh/authorized_keys
id alpine && ls -ld /home/alpine

rc-service sshd status

# Korektné vypnutie VM
poweroff
```

---

### Prvé prihlásenie do VM

Po spustení VM s Alpine Linuxom, sa môžem konečne prihlásiť ako bežný uživateľ a konečne cez oveľa pohodlnejšie SSH. Overím identitu a možnosť spúšťať príkazy ako privilegovaný užívateľ.

VM s Alpine Linuxom v prostredí OS OpenBSD je pripravená na používanie.

```bash
# Spustenie VM
vmctl start alpine1
vmctl status

# Pripojenie ku VM ale už cez SSH
ssh alpine@100.64.1.3

# Kontrola vlastnosti a možností bežného užívateľa
id

doas id

doas apk update

# Korektné vypnutie VM
doas poweroff
```

---

### Uloženie obrazu disku

Toto je len voliteľný krok. V hostiteľskom OpenBSD.

Môžem si vytvoriť kópiu disku s čerstvo nainštalovaným a nastaveným Alpine Linuxom. A konfig pre VM upravím tak, aby bootovala z kópie.

Potom môžem VM spustiť -- toto už by mala byť finálna verzia VM s Alpine Linuxom.

```bash
cp -v alpine-base.qcow2 alpine1.qcow2

doas tee /etc/vm.conf << 'EOF'
vm "alpine1" {
    memory 512M
    disable
    owner rado
    disk "/home/rado/vmm/alpine1.qcow2"
    local interface
}
EOF

doas rcctl reload vmd
vmctl start alpine1
```

---

### Prihlásenie do VM cez jump

Do VM sa môžem samozrejme prihlásiť nie len z hostiteľského OpenBSD, ale aj úplne zvonku. V takom prípade, použijem OpenBSD ako jump.

```bash
ssh -J rado@openbsd.lan alpine@100.64.1.3
```

---

### Odstránenie VM

V prípade ak chcem celý porces zopakovať, alebo vykonať niečo inak, mal by som najskôr upratať.

Zastavím VM a vypnem celú virtualizáciu.

Odstránim konfiguráciu, vytvorený disk aj stihnuté ISO. A z OpenBSD `~/.ssh/known_hosts` odstránim záznam o identite VM s Alpine Linuxom.

```bash
vmctl stop -f alpine1 2>/dev/null
doas rcctl stop vmd
doas rcctl disable vmd

doas rm -f /etc/vm.conf
doas rm -rf ~/vmm
ssh-keygen -R 100.64.1.3
```

---

### Nastavenie Alpine Linuxu 2

Aby toho nebolo málo. Alpine Linux je možné nastaviť aj inými spôsobmi. 🤣

1. Interaktívne, ak ihneď po prvom príhlásení v sériovej konzole ako užívateľ `root` spustím pripravený skript [setup-alpine](https://wiki.alpinelinux.org/wiki/Alpine_configuration_management_scripts).
2. Viac deterministicky, vytvorením [konfiguračného súboru](https://wiki.alpinelinux.org/wiki/Using_an_answerfile_with_setup-alpine), ktorý potom použijem ako parameter konfiguračného skriptu.

```bash
setup-alpine -f PATH_TO_FILENAME
```

---

## Zdroj

- [OpenBSD FAQ -- Virtualization](https://www.openbsd.org/faq/faq16.html)
- [Virtualization](https://www.openbsdhandbook.com/virtualization/)
