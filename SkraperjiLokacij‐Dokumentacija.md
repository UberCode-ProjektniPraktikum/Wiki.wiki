#### Vse spodaj dokumentirane skripte se nahajajo v repozatoriju [ScraperjiLokacij](https://github.com/UberCode-ProjektniPraktikum/ScraperjiLokacij)

## Jager Scraper lokacij poslovalnic

Scraper iz [spletne strani](https://www.trgovinejager.com/Poslovalnice/) pridobi podatke o poslovalnicah trgovine Jager.
Scraper je napisan v kotlinu in uporablja knjižnico skrape{it} za pridobivanje podatkov iz spletne strani.
Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko `ime-poslovalnice.json`, katera se shrani v direktorij `Locations`.

### Navodila za uporabo:
1. Namestite in vspostavite kotlin okolje
2. Prenesite repozitorij
3. Počakajte, da se namestitev konča
4. Skripto lahko poženete z vašim IDE-jem ali pa z ukazom `./gradlew run`
5. Počakajte, da se skripta izvede
6. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah

### Delovanje programa:
1. Skripta obišče spletno stran [Jager poslovalnice](https://www.trgovinejager.com/Poslovalnice/)
2. Vse poslovalnice imajo enak class , zato skripta pridobi vse elemente s tem classom
3. Za vsako poslovalnico skripta pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času
4. Podatki se shranijo v json datoteko z imenom `ime-poslovalnice.json`
5. Datoteke se shranijo v direktorij `Locations`

## Mercator Scraper lokacij poslovalnic

Scraper iz [spletne strani ena](https://www.mercator.si/sitemap.xml/sitemap/Store/1) in [spletne strani dva](https://www.mercator.si/sitemap.xml/sitemap/Store/2) pridobi podatke o poslovalnicah trgovine Mercator.
Scraper je napisan v kotlinu in uporablja knjižnico skrape{it} za pridobivanje podatkov iz spletne strani.
Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko `ime-poslovalnice.json`, katera se shrani v direktorij `Locations`.

### Navodila za uporabo:
1. Namestite in vspostavite kotlin okolje
2. Prenesite repozitorij
3. Počakajte, da se namestitev konča
4. Skripto lahko poženete z vašim IDE-jem ali pa z ukazom `./gradlew run`
5. Počakajte, da se skripta izvede
6. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah

### Delovanje programa:
1. Skripta obišče spletne strai na straneh [spletne strani ena](https://www.mercator.si/sitemap.xml/sitemap/Store/1) in [spletne strani dva](https://www.mercator.si/sitemap.xml/sitemap/Store/2)
2. Za vsako poslovalnico skripta pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času
3. Podatki se shranijo v json datoteko z imenom `ime-poslovalnice.json`
4. Datoteke se shranijo v direktorij `Locations`

## Tuš Scraper lokacij poslovalnic

Scraper iz [spletne strani](https://www.tus.si/poslovalnice/) pridobi podatke o poslovalnicah trgovine Tuš.
Scraper je napisan v javascriptu in uporablja knjižnico puppeter za pridobivanje podatkov iz spletne strani.
Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko `ime-poslovalnice.json`, katera se shrani v direktorij `Locations`.

### Navodila za uporabo:
1. Namestite node.js in npm
2. Prenesite repozitorij
3. V terminalu poženite ukaz `npm install` za namestitev potrebnih knjižnic
4. Počakajte, da se namestitev konča
5. Skripto poženete z ukazom `node TusLocationScraper.js`
6. Počakajte, da se skripta izvede
7. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah

### Delovanje programa:
1. Skripta obišče spletno stran [Tuš poslovalnice](https://www.tus.si/poslovalnice/)
2. Vse poslovalnice imajo enak class , zato skripta pridobi vse elemente s tem classom
3. Za vsako poslovalnico skripta pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času
4. Podatki se shranijo v json datoteko z imenom `ime-poslovalnice.json`
5. Datoteke se shranijo v direktorij `Locations`

## Program za pretvorbo naslovov v geolokacije

V tem direktoriju se nahaja program, ki pretvori naslove v geolokacije. Program je napisan v javascriptu in uporablja google-ov geolocation api za pretvorbo naslovov v geolokacije.
Program prebere datoteke, ki so bile pridobljene z skraperji lokacij in se nahajajo v direktoriju `Locations`. Za vsako poslovalnico se pridobi naslov in se ta naslov pretvori v geolokacijo. Geolokacija se shrani v datoteko z imenom `ime-poslovalnice.json`, katera se shrani v direktorij `GeoLocations`.

### Navodila za uporabo:
1. Namestite node.js
2. Prenesite repozitorij
3. Poženite ukaz `npm install`
4. Počakajte, da se namestitev konča
5. Skripto lahko poženete z ukazom `node FindGeoLocation.js`
6. Počakajte, da se skripta izvede

### Delovanje programa:
1. Program prebere datoteko za poslovalnico iz direktorija `Locations`
2. Pridobi naslov za poslovalnico, ki ga pretvori v geolokacijo
3. Geolokacija se shrani v datoteko z imenom `ime-poslovalnice.json` v direktori `GeoLocations` in vsebuje dodatni atribut `geolocation` z vrednostjo geolokacije (latitude in longitude)
4. Program gre skozi vse poslovalnice in za vsako pridobi geolokacijo