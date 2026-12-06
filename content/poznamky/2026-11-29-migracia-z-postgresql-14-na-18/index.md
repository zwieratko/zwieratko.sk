---
title: "Migrácia z PostgreSQL 14 na 18"
date: 2026-11-29T09:43:40+01:00
draft: false
description: "Ako bezpečne premigrovať dáta z databázy PostgreSQL 14 do PostgreSQL 18 pomocou základných klientských aplikácií pg_dump / pg_restore z lokálneho shellu."
type: posts
tags:
  - PostgreSQL
  - DB
  - Linux
categories:
  - Poznámky
toc: true
---

## Cieľ

Chcem bezpečne premigrovať dáta z databázy PostgreSQL 14 do PostgreSQL 18 pomocou základných klientských aplikácií pg_dump / pg_restore z lokálneho shellu.

---

## Upozornenie

Novšie verzie PostgreSQL prinášajú zlepšenia, opravy a zrýchlenie, no môžu tiež odstrániť niektoré [vlastnosti](https://www.postgresql.org/about/featurematrix/) alebo priniesť nové chyby. Prechod na novú verziu PostgreSQL môže narušiť funkčnosť systému! Na toto nesmiem zabudnúť. Pred prechodom je potrebné vyskúšať novšiu verziu na neprodukčných serveroch.

Tento postup migrácie bol vhodný pre moje súkromné a relatívne malé PostgreSQL DB, ktoré slúžia výlučne na výučbové a testovacie účely. Strata dát by nebola fatálna. Je skutočne otázne, či je takýto postup vhodný pre produkčné prostredie s DB obsahujúcimi cenné alebo kritické dáta.

---

## Riešenie

PostgreSQL 14 došiel až po verziu [14.25](https://www.postgresql.org/docs/release/14.25/) a jeho podpora bola [ukončená](https://www.postgresql.org/support/versioning/) 12. novembra 2026.

Vytvorenie novej, cieľovej PostgreSQL 18 DB je nad rámec tejto poznámky. Podpora Postgres 18 by mala trvať až do novembra 2030.

Celú migráciu by som chcel vykonať z pohodlia domáceho shellu 😉.

Použijem nástroje z oficiálneho aplikačného/klientského rozhrania [libpq](https://www.postgresql.org/docs/current/libpq.html).

Inštaláciu `libpq` vykonám napríklad s Homebrew.

```sh
brew install libpq
```

{{< collapse "Nainštalované nástroje." >}}

```
cd /opt/homebrew/opt/libpq/bin/

ll
total 13064
-r-xr-xr-x@ 1 radovan  admin   117K 19 nov 22:17 clusterdb*
-r-xr-xr-x@ 1 radovan  admin   117K 19 nov 22:17 createdb*
-r-xr-xr-x@ 1 radovan  admin   117K 19 nov 22:17 createuser*
-r-xr-xr-x@ 1 radovan  admin   116K 19 nov 22:17 dropdb*
-r-xr-xr-x@ 1 radovan  admin   116K 19 nov 22:17 dropuser*
-r-xr-xr-x@ 1 radovan  admin   892K 16 nov 21:02 ecpg*
-r-xr-xr-x@ 1 radovan  admin   193K 19 nov 22:17 initdb*
-r-xr-xr-x@ 1 radovan  admin   137K 19 nov 22:17 pg_amcheck*
-r-xr-xr-x@ 1 radovan  admin    75K 16 nov 21:02 pg_archivecleanup*
-r-xr-xr-x@ 1 radovan  admin   199K 19 nov 22:17 pg_basebackup*
-r-xr-xr-x@ 1 radovan  admin   175K 19 nov 22:17 pg_combinebackup*
-r-xr-xr-x@ 1 radovan  admin    57K 16 nov 21:02 pg_config*
-r-xr-xr-x@ 1 radovan  admin    76K 16 nov 21:02 pg_controldata*
-r-xr-xr-x@ 1 radovan  admin   172K 19 nov 22:17 pg_createsubscriber*
-r-xr-xr-x@ 1 radovan  admin    96K 16 nov 21:02 pg_ctl*
-r-xr-xr-x@ 1 radovan  admin   466K 19 nov 22:17 pg_dump*
-r-xr-xr-x@ 1 radovan  admin   265K 19 nov 22:17 pg_dumpall*
-r-xr-xr-x@ 1 radovan  admin   112K 16 nov 21:02 pg_checksums*
-r-xr-xr-x@ 1 radovan  admin   116K 19 nov 22:17 pg_isready*
-r-xr-xr-x@ 1 radovan  admin   134K 19 nov 22:17 pg_receivewal*
-r-xr-xr-x@ 1 radovan  admin   134K 19 nov 22:17 pg_recvlogical*
-r-xr-xr-x@ 1 radovan  admin    97K 16 nov 21:02 pg_resetwal*
-r-xr-xr-x@ 1 radovan  admin   248K 19 nov 22:17 pg_restore*
-r-xr-xr-x@ 1 radovan  admin   196K 19 nov 22:17 pg_rewind*
-r-xr-xr-x@ 1 radovan  admin    77K 16 nov 21:02 pg_test_fsync*
-r-xr-xr-x@ 1 radovan  admin    74K 16 nov 21:02 pg_test_timing*
-r-xr-xr-x@ 1 radovan  admin   239K 19 nov 22:17 pg_upgrade*
-r-xr-xr-x@ 1 radovan  admin   140K 19 nov 22:17 pg_verifybackup*
-r-xr-xr-x@ 1 radovan  admin   172K 16 nov 21:02 pg_waldump*
-r-xr-xr-x@ 1 radovan  admin    94K 16 nov 21:02 pg_walsummary*
-r-xr-xr-x@ 1 radovan  admin   232K 19 nov 22:17 pgbench*
-r-xr-xr-x@ 1 radovan  admin   742K 19 nov 22:17 psql*
-r-xr-xr-x@ 1 radovan  admin   135K 19 nov 22:17 reindexdb*
-r-xr-xr-x@ 1 radovan  admin   135K 19 nov 22:17 vacuumdb*

./pg_dump --version
pg_dump (PostgreSQL) 19.0

./pg_restore --version
pg_restore (PostgreSQL) 19.0
```

{{< /collapse >}}

Používanie nástrojov pg_dump a pg_restore v major verzii zodpovedajúcej cieľovému PostgreSQL serveru je dôrazne odporúčané, nie však striktne vyžadované.

---

### Prístup k DB

Na bezpečný, ale stále dostatočne jednoduchý prístup k DB použijem overenie identity heslom. A na nastavenie takého prístupu použijem dva odporúčané konfiguračné súbory, oba v domovskom priečinku užívateľa, s ktorým budem vykonávať migráciu.

- [~/.pgpass](https://www.postgresql.org/docs/18/libpq-pgpass.html)

Nasledujúci úryvok prepíše existujúci konfiguračný súbor `~/.pgpass`!

```sh
cat << 'EOF' > ~/.pgpass
# ~/.pgpass
# hostname:port:database:username:password

# testdb_14
db.example.com:5432:database01:user01:password01
# testdb
db.example.com:5432:database02:user02:password02
EOF
```

Keďže tento konfig obsahuje mimoriadne citlivé údaje, ako sú heslá, mal by byť prístupný výlučne vlastníkovi súboru.

```sh
chmod 600 ~/.pgpass
```

- [~/.pg_service.conf](https://www.postgresql.org/docs/18/libpq-pgservice.html)

Nasledujúci úryvok prepíše existujúci konfiguračný súbor `~/.pg_service.conf`!

```sh
cat << 'EOF' > ~/.pg_service.conf
# ~/.pg_service.conf
#[shop_prod]
#host=db1.example.com
#port=5432
#dbname=shop
#user=app
#sslmode=verify-full
#application_name=reporting

[testdb_14]
host=db.example.com
port=5432
dbname=database01
user=user01
sslmode=verify-full
sslrootcert=system

[testdb]
host=db.example.com
port=5432
dbname=database02
user=user02
sslmode=verify-full
sslrootcert=system
EOF
```

Tieto konfiguračné súbory nie sú dôležité len počas migrácie, ale aj pre bežnú možnosť pripojenia k DB bez nutnosti zadávať heslo ručne.

---

### Príprava

Keďže budem pracovať s dátami z databáz a chcem zachovať istú mieru bezpečnosti, najskôr si zmením predvolenú masku na nastavenie prístupových práv vytváraných súborov/adresárov na hodnotu `077`, čo by malo zabezpečiť, že vytvárané súbory budú prístupné výlučne pre majiteľa súboru.

```sh
umask 077
```

Toto nie je trvalá zmena a platí len počas trvania session. Takže, ak reláciu v termináli preruším alebo spustím novú, je potrebné príkaz zadať znova a naopak, ak ukončím migráciu, môžem nastavenie vrátiť do pôvodného stavu (zvyčajne `022`).

Potom vytvorím vo svojom domácom adresári nový adresár špeciálne pre túto migráciu a rovno sa do neho prepnem.

```sh
mkdir -p ~/pg14_backup && cd ~/pg14_backup
```

---

### Nastavenie premenných

Keďže chcem migrovať viacero DB, tak si nastavím premenné a nasledujúce príkazy budú rovnaké pre všetky DB.

```sh
svc="testdb"
dump="${HOME}/pg14_backup/${svc}-$(date +%Y%m%d-%H%M%S).dump"
```

---

### Kontrola pred migráciou

Pri samotnom príkaze [psql](https://www.postgresql.org/docs/current/app-psql.html) (na rozdiel od pg_dump/pg_restore) nepoužívam celú cestu k príkazu, lebo mám vytvorený link v `/usr/local/bin`, predsa len `psql` používam častejšie.

Skontrolujem nainštalované rozšírenia (extensions) v pôvodnej 14-kovej databáze.

```sh
psql -w "service=${svc}_14" -c "\dx"
```

A potom porovnám základné parametre starej (14) a novej (18) DB, ako sú:

- číslo verzie (bude rozdielne)
- názov DB (bude rozdielny)
- kódovanie znakov
- locale používané na triedenie textu
- locale používané na klasifikáciu znakov a prevody veľkých/malých písmen

Je nutné, aby obe DB mali rovnako nastavené parametre (kódovanie, locale).

```sh
SQL="
SELECT version();

SELECT
    datname,
    pg_encoding_to_char(encoding) AS encoding,
    datcollate,
    datctype
FROM pg_database
WHERE datname = current_database();
"

psql -w "service=${svc}_14" -c "$SQL"
psql -w "service=${svc}" -c "$SQL"
```

---

### Ukončenie zápisov do DB

Od tohto okamihu musím zabezpečiť, aby do DB už nepribúdali žiadne nové dáta. Čokoľvek, čo komunikuje s DB, je potrebné buď úplne zastaviť, alebo minimálne daný proces/aplikáciu prepnúť do takého stavu, aby do DB už nezapisovala.

Z DB je možné ďalej čítať, ale určite sa nesmú už vytvárať nové záznamy.

Ideálne by bolo úplne prerušiť spojenie medzi aplikáciou a DB.

---

### Stiahnutie dát

**Toto je jeden z kľúčových krokov.** Stiahnutie obsahu celej DB do počítača, z ktorého vykonávam migráciu. Pozor, musím mať dostatok miesta na disku!

Dáta stiahnem pomocou základného klientského nástroja [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html).

```sh
/opt/homebrew/opt/libpq/bin/pg_dump -w -Fc "service=${svc}_14" -f "$dump"
```

Prepínač `-w` zakáže interaktívne pýtanie hesla. Vhodné obzvlášť do skriptu, v prípade, že heslo (autentifikácia) nie je dostupné, spojenie zlyhá.

Prepínač `-Fc` nastaví formát, v akom sa budú dáta sťahovať. Voľba `c` ako „custom“ vytvorí zálohu vo vlastnom komprimovanom formáte PostgreSQL.

Po dokončení sťahovania môžem skontrolovať obsah stiahnutých dát.

```sh
/opt/homebrew/opt/libpq/bin/pg_restore -w -l "$dump"
```

---

### Nahratie dát

Pred nahratím dát do novej DB je výslovne vhodné overiť, či je cieľová DB prázdna. Pre úspešnosť nahrávania to je nevyhnutná podmienka.

```sh
n=$(psql -w "service=${svc}" -Atc "SELECT count(*) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog','information_schema')")
[ "$n" -eq 0 ] || { echo "DB: ${svc} is NOT empty! ($n tables)." >&2; return 1 2>/dev/null || exit 1; }
```

Ak je cieľová, novovytvorená DB PostgreSQL 18 prázdna, môžem do nej nahrať stiahnuté dáta.

**Toto je druhý kľúčový krok.**

Dáta nahrám do DB pomocou základného klientského nástroja [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html).

```sh
/opt/homebrew/opt/libpq/bin/pg_restore -w -O -x -1 -d "service=${svc}" "$dump" \
  2>&1 | tee "${dump%.dump}.restore.log"
```

Prepínač `-w` zakáže interaktívne pýtanie hesla. Ak heslo nie je dostupné, spojenie zlyhá.

Prepínač `-O` zabezpečí, že pri obnove sa nenastavuje vlastník databázových objektov podľa pôvodnej zálohy. Obnovené objekty budú patriť používateľovi, pod ktorým sa vykonáva obnova.

Prepínač `-x` nastaví, že sa neobnovujú oprávnenia (GRANT/REVOKE) uložené v zálohe.

Prepínač `-1` je v kontexte migrácie veľmi dôležitý: celá obnova sa vykoná v jednej transakcii. Ak obnova zlyhá, vykoná sa ROLLBACK. Buď to prejde celé, alebo nič.

---

### Kontrola po migrácii

Zbežne skontrolujem indexy a sekvencie v novej DB.

```sh
psql -w "service=${svc}" -c "\di" -c "\ds"

psql -w "service=${svc}" -c "ANALYZE"
```

Skontrolujem a porovnám počet záznamov v starej a novej DB.

```sh
cnt() {
  psql -w "service=$1" -c "
  DO \$\$
  DECLARE r RECORD; cnt BIGINT;
  BEGIN
    FOR r IN SELECT schemaname, tablename FROM pg_tables
             WHERE schemaname NOT IN ('pg_catalog','information_schema')
             ORDER BY 1, 2
    LOOP
      EXECUTE format('SELECT count(*) FROM %I.%I', r.schemaname, r.tablename) INTO cnt;
      RAISE NOTICE '%: %', r.schemaname || '.' || r.tablename, cnt;
    END LOOP;
  END
  \$\$;" 2>&1
}
diff <(cnt "${svc}_14") <(cnt "${svc}") && echo "COUNT OK"
```

Skontrolujem a porovnám počítadlá záznamov (sekvencie).

```sh
q="SELECT schemaname, sequencename, last_value FROM pg_sequences ORDER BY 1, 2"
diff <(psql -w "service=${svc}_14" -Atc "$q") <(psql -w "service=${svc}" -Atc "$q") && echo "SEQ OK"
```

Skontrolujem a porovnám schémy.

```sh
for s in "${svc}_14" "${svc}"; do
  /opt/homebrew/opt/libpq/bin/pg_dump -w -s -O -x "service=$s" > "schema-$s.sql"
done
f='^(--|\\(un)?restrict)'
diff <(grep -Ev "$f" "schema-${svc}_14.sql") <(grep -Ev "$f" "schema-${svc}.sql") && echo "SCHEMA OK"
```

A v prípade, ak to nie sú obrovské DB, s veľkým počtom záznamov, môžem ešte porovnať aj obsah jednotlivých tabuliek porovnaním ich kontrolných súčtov.

```sh
md5all() {
  psql -w "service=$1" -qAt -c "
    SELECT 'SET TIME ZONE ''UTC''; ' || string_agg(
      format('SELECT %L AS t, coalesce(md5(string_agg(x::text, '''' ORDER BY x::text)), ''empty'') AS h FROM %I.%I x',
             schemaname||'.'||tablename, schemaname, tablename),
      ' UNION ALL ' ORDER BY schemaname, tablename) || ';'
    FROM pg_tables WHERE schemaname NOT IN ('pg_catalog','information_schema')" \
  | psql -w "service=$1" -qAt | sort
}
diff <(md5all "${svc}_14") <(md5all "${svc}") && echo "MD5 OK"
```

---

## Zdroj

- [25.1. SQL Dump](https://www.postgresql.org/docs/current/backup-dump.html)
