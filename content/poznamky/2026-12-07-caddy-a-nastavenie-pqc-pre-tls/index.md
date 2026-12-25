---
title: "Caddy a nastavenie PQC pre TLS"
date: 2026-12-07T09:02:25+01:00
draft: false
description: "Ako sprísniť konfiguráciu TLS v Caddy vynútením TLS 1.3 a postkvantovej výmeny kľúčov, vyradením 256-bitových kriviek a prechodom na certifikáty P-384."
type: posts
tags:
  - Caddy
  - Bezpečnosť
  - Webový server
categories:
  - Poznámky
toc: true
---

## Cieľ

Štandardný Caddy 2.11.9 už síce v základe podporuje hybridnú [postkvantovú](https://cs.wikipedia.org/wiki/Postkvantov%C3%A1_kryptografie) výmenu kľúčov (`x25519mlkem768`), no stále ponecháva zapnutý protokol TLS 1.2, klasické 256-bitové krivky aj koncový certifikát P-256.

Chcem sprísniť konfiguráciu TLS vo webovom serveri Caddy vynútením TLS 1.3 a postkvantovej výmeny kľúčov, vyradením 256-bitových kriviek a prechodom na certifikáty P-384 v celom reťazci.

---

## Upozornenie

Pri nesprávnej úprave nastavení webového servera môže dôjsť k prerušeniu jeho prevádzky. Je potrebné byť obzvlášť opatrný, ak je server reálne využívaný, a zvážiť najskôr otestovanie na neprodukčných webových serveroch.

Platí univerzálne pravidlo, že zvyšovaním bezpečnosti a sprísňovaním pravidiel sa znižuje počet klientov schopných využívať služby webového servera.

Pri väčšine parametrov, ktoré je potrebné upraviť, Caddy v oficiálnej dokumentácii uvádza upozornenie: „Tieto nastavenia NEMEŇTE, pokiaľ neviete, čo robíte.“

---

## Riešenie

Pri posudzovaní bezpečnosti ľubovoľného verejne dostupného webového servera pomocou nástroja [openssl s_client](https://docs.openssl.org/4.1/man1/openssl-s_client/) môžem hodnotiť štyri základné oblasti TLS spojenia:

- Mechanizmus výmeny kľúčov (najvyššia priorita v tomto kontexte)
- Celý vydavateľský reťazec certifikátu
- Verzia TLS protokolu a odolnosť voči zníženiu verzie (downgrade)
- Symetrická šifra a integrita prenášaných dát

---

### Mechanizmus výmeny kľúčov

Tento mechanizmus zabezpečuje bezpečné dohodnutie spoločného šifrovacieho kľúča medzi klientom a serverom a určuje odolnosť tejto výmeny voči klasickým aj kvantovým útokom.

Potrebujem zabezpečiť, aby pri bežnom spojení, bez vynútenia skupín, webový server dohodol s klientom odolný postkvantový mechanizmus výmeny kľúčov:

- `X25519MLKEM768` (Hybrid ECDHE + PQC) -- predvolený od [Caddy v2.10.0](https://github.com/caddyserver/caddy/releases/tag/v2.10.0)
- `SecP256r1MLKEM768` (Hybrid ECDHE + PQC) -- [Caddy PR #8511](https://github.com/caddyserver/caddy/pull/8511) (v čase publikovania ešte nedostupný)
- `SecP384r1MLKEM1024` (Hybrid ECDHE + PQC) -- [Caddy PR #8511](https://github.com/caddyserver/caddy/pull/8511) (v čase publikovania ešte nedostupný)

Zároveň potrebujem, aby server odmietol 256-bitové krivky (X25519, P-256 -- ak nie sú kombinované s postkvantovým mechanizmom) a staré Diffie-Hellman skupiny.

Ak treba z dôvodu spätnej kompatibility (veľmi starý klient) zachovať aj staršie mechanizmy, je potrebné zabezpečiť, aby mali aspoň 384-bitové krivky (secp384r1 -- 192-bitová úroveň bezpečnosti) alebo klasický DH s minimálne 3072-bitovým modulom (128-bitová bezpečnostná úroveň). Nie že by tieto mechanizmy neboli v súčasnosti dostatočne bezpečné, ale nepatria do skupiny postkvantových.

Aktuálny stav môžem skontrolovať bez vynútenia skupín.

```sh
DOMENA="example.com"
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -brief </dev/null
```

Vo výstupe vidím to, na čom sa dohodli server a klient, teda nie všetky možnosti, ktoré ponúka server -- na to netreba zabúdať.

Pri kontrole hľadám vo výstupe `Negotiated TLS1.3 group:` aj s nejakým odolným mechanizmom. Na dohodnutie a overenie postkvantového `X25519MLKEM768` je potrebný OpenSSL 3.5+.

V konfigurácii Caddy môžem parametrom [curves](https://caddyserver.com/docs/caddyfile/directives/tls#curves) explicitne určiť, aké krivky bude server podporovať a akceptovať počas TLS handshaku (ale nie ich prioritu!):

- `x25519mlkem768 secp384r1`

Alebo ešte prísnejšie (len PQC):

- `x25519mlkem768`

Poradím parametrov totiž, žiaľ, neurčujem prioritu, podľa ktorej bude server vyberať spomedzi klientom ponúkaných skupín.

Celý snippet pre konfiguráciu Caddy pozri [nižšie](#etccaddycaddyfile).

---

### Certifikáty

Certifikát slúži na autentifikáciu identity servera v reálnom čase počas nadväzovania spojenia.

Tu hneď na začiatku kapitoly chcem upozorniť, že zmenou konfigurácie Caddy viem priamo ovplyvniť len koncový certifikát pre môj server (presnejšie jeho parametre). Pre koreňový a medziľahlý certifikát však neviem priamo nastaviť ich parametre, ale viem si vybrať minimálne z [dvoch rôznych koreňových](https://letsencrypt.org/certificates/) (pri certifikačnej autorite Let's Encrypt).

Jeden reťazec s koreňovým `ISRG Root X1` je postavený na 4096-bitovom RSA a druhý s koreňovým `ISRG Root X2` je postavený na ECDSA P-384. A práve ten druhý je pre mňa zaujímavý.

Aktuálny stav certifikačného reťazca viem skontrolovať opäť pomocou `openssl`.

```sh
DOMENA="example.com"
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="/tmp/c"a".pem"; print >out }' \
  && for f in /tmp/c*.pem; \
    do echo "=== $f ==="; \
    openssl x509 -in "$f" -noout -text \
    | grep -E "Subject:|Issuer:|Not Before|Not After|Public-Key:|Public Key Algorithm:|Signature Algorithm:"; \
    rm -f "$f"; \
  done
```

Vo výstupe by som mal vidieť certifikáty zaslané serverom: koncový a medziľahlý (v jeho poli `Issuer:` uvidím koreňovú CA).

Dôležité je, že celý reťazec je len taký silný ako najslabší certifikát (veľmi zjednodušene).

Takže pri certifikačnej autorite Let's Encrypt si môžem zvoliť, že celý reťazec bude zložený z odporúčaných certifikátov `ECDSA P-384`.

- Parametrom [key_type](https://caddyserver.com/docs/caddyfile/directives/tls#syntax) vyberiem typ vydávaného certifikátu:
  - `p384`
- Parametrom [root_common_name](https://caddyserver.com/docs/caddyfile/directives/tls#root_common_name) môžem vybrať koreňový certifikát certifikačnej autority:
  - `ISRG Root X2`
- A parametrom `profile` zvolím jeden z troch Let's Encrypt [profilov](https://letsencrypt.org/docs/profiles/):
  - `classic` (predvolený, platnosť 90 dní)
  - `tlsserver` (platnosť 45 dní)
  - `shortlived` (platnosť 160 hodín)

Celý snippet pre konfiguráciu Caddy pozri [nižšie](#etccaddycaddyfile).

---

### TLS protokol

Toto nastavenie určuje úroveň zabezpečenia komunikácie medzi klientom a serverom a chráni pred vynúteným použitím staršej, menej bezpečnej verzie TLS.

Aktuálne predvolené nastavenie (aj Caddy v2.11.9) povoľuje dve posledné verzie TLS, minimálne 1.2 a maximálne 1.3.

Toto by som chcel sprísniť, povoliť len verziu TLS 1.3 a zvýšiť tak odolnosť voči snahe klienta, ale hlavne sieťového útočníka (MITM) zámerne znížiť verziu protokolu.

Parametrom [protocols](https://caddyserver.com/docs/caddyfile/directives/tls#protocols) môžem nastaviť minimálnu a maximálnu verziu TLS protokolu:

- `tls1.3`

Bude to mať, samozrejme, vplyv na staršie verzie klientov, ktoré sa nebudú schopné pripojiť k webovému serveru. Ide však už naozaj o veľmi staré verzie (a staršie), ako sú napríklad:

- Chrome 69
- Firefox 62
- Safari 12.0 (macOS 10.14.3)
- Safari (iOS 12.1)
- OpenSSL 1.1.0
- GnuTLS 3.6.4
- curl 7.51
- Node.js 11
- Go 1.11
- .NET 4.x (na starších Windows)
- .NET Core 2.x

Celý snippet pre konfiguráciu Caddy pozri [nižšie](#etccaddycaddyfile).

---

### Symetrická šifra

Zabezpečuje dôvernosť prenášaných údajov medzi klientom a serverom a chráni ich pred neoprávnenou zmenou počas prenosu.

Každý paket obsahuje zašifrované dáta aj autentifikačnú značku (Authentication Tag), takže akákoľvek modifikácia paketu po ceste vedie k okamžitému zahodeniu spojenia.

Typ symetrickej šifry (cipher suite) nie je možné pri protokole TLS 1.3 nastaviť. Takto je to definované v štandardnej knižnici jazyka Go [crypto/tls](https://pkg.go.dev/crypto/tls), ktorú Caddy využíva.

Podobne ako pri dohadovaní o mechanizme výmeny kľúčov, klient ponúkne zoznam podporovaných algoritmov a server vyberie na základe [vnútorných pravidiel knižnice](https://go.googlesource.com/website/%2Bshow/1fe7e470bf50459571fe30bf268c4826fd877bd8/go.dev/_content/blog/tls-cipher-suites.md) oboma stranami podporovaný algoritmus pre symetrické šifrovanie.

Pri TLS 1.3 podporuje Caddy ([go/tls](https://cs.opensource.google/go/go/+/9d0819b27ca248f9949e7cf6bf7cb9fe7cf574e8:src/crypto/tls/cipher_suites.go;l=342-355)) tri algoritmy v tomto poradí od najpreferovanejšieho:

- `TLS_AES_128_GCM_SHA256`
- `TLS_AES_256_GCM_SHA384`
- `TLS_CHACHA20_POLY1305_SHA256`

Ak procesor nemá hardvérovú akceleráciu AES (napr. AES-NI / ARMv8 AES), zmení sa len poradie a na prvé miesto sa presunie jediný algoritmus bez AES.

Môžem skontrolovať, aké algoritmy je schopný akceptovať daný webový server.

```sh
DOMENA="example.com"
nmap -sV --script ssl-enum-ciphers -p 443 "$DOMENA"
```

Správne nastavený server by mal odmietnuť spojenie s ponúkaným slabým šifrovacím algoritmom.

```sh
DOMENA="example.com"
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -tls1_2 \
  -cipher TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA \
  -brief </dev/null
```

---

### /etc/caddy/Caddyfile

Celý [snippet](https://caddyserver.com/docs/caddyfile/concepts#snippets) môže byť deklarovaný v úvode konfiguračného súboru a neskôr použitý pri konfigurovaní každého hosta.

```caddyfile
(tls_pqc_hardened) {
  tls {
    key_type p384
    protocols tls1.3
    curves x25519mlkem768 secp384r1
    issuer acme {
      preferred_chains {
        root_common_name "ISRG Root X2"
      }
      profile tlsserver
    }
  }
}
```

Pre každú doménu, kde požadujem takéto zvýšenie bezpečnosti, môžem vložiť import ihneď po otvorení deklarácie pre danú doménu.

```caddyfile
example.com {
  import tls_pqc_hardened
  ...
}
```

Po uložení zmien by som mal overiť platnosť upravenej konfigurácie.

```sh
sudo caddy validate --config /etc/caddy/Caddyfile
```

Ak potrebujem certifikáty pre jednotlivé domény vydať znova (lebo som napríklad menil typ certifikátu), najúčinnejšie je bezpečne ich odstrániť z predvoleného miesta.

```sh
sudo mkdir -p /root/caddy-certs-backup

sudo sh -c 'mv /var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/* /root/caddy-certs-backup/'

sudo ls -l /root/caddy-certs-backup/
```

A po ich bezpečnom presunutí môžem reštartovať systemd službu Caddy.

```sh
sudo systemctl restart caddy
```

Po úspešnom reštarte by sa všetky zmeny mali prejaviť.

---

### Kontrola stavu

```sh
# Kontrolovaná doména
DOMENA="example.com"
```

```sh
# 1. Predvolený handshake bez vynútenia skupiny
# (protokol, šifra, podpis handshaku, PQC skupina)
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -brief </dev/null
```

```sh
# 2. Kontrola celého certifikačného reťazca
# (kľúče, podpisy, platnosť, koreňová CA)
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="/tmp/c"a".pem"; print >out }' \
  && for f in /tmp/c*.pem; \
    do echo "=== $f ==="; \
    openssl x509 -in "$f" -noout -text \
    | grep -E "Subject:|Issuer:|Not Before|Not After|Public-Key:|Public Key Algorithm:|Signature Algorithm:"; \
    rm -f "$f"; \
  done
```

```sh
# 3. Test odolnosti voči zníženiu verzie (downgrade) na TLS 1.2
# (bezpečný server musí odmietnuť)
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -tls1_2 \
  -brief </dev/null
```

```sh
# 4. Test odmietnutia klasických 256-bitových kriviek
# (bezpečný server musí odmietnuť)
openssl s_client \
  -connect "$DOMENA:443" \
  -servername "$DOMENA" \
  -tls1_3 \
  -groups X25519:P-256 \
  -brief </dev/null
```

---

## Zdroj

- [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- [Chrome will distrust P-256 CA keys on March 15, 2027: how to check your certificate chain](https://cybersecuritynewsreport.com/2026-12-04-chrome-p256-ca-key-distrust-march-2027-check-your-chain.html)
- [Cryptographic Algorithm Plans and Recommendations](https://letsencrypt.org/2026/12/03/crypto-algorithms)
- [Caddy: Adding Better PQC, Disabling 256-bit ECC, and Using P-384 Let's Encrypt Certificates](https://www.triplebit.org/blog/pqc-2026-caddy/)
- [Caddy -- tls](https://caddyserver.com/docs/caddyfile/directives/tls)
- [Caddy -- tls -- Issuers](https://caddyserver.com/docs/caddyfile/directives/tls#issuers)
- [Čo vieme o oslabení eliptických kriviek: fakty, pravdepodobnosti a hmla](https://www.root.cz/clanky/co-vieme-o-oslabeni-eliptickych-kriviek-fakty-pravdepodobnosti-a-hmla/)
