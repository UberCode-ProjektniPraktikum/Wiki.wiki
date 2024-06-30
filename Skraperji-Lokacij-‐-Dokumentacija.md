# ScraperjiLokacij Dokumentacija

## 1. Predstavitev projekta ScraperjiLokacij

### Namen projekta

Namen projekta ScraperjiLokacij je pridobivanje in obdelava podatkov o poslovalnicah različnih trgovin s pomočjo spletnih scraperjev. Projekt vključuje skripte za pridobivanje podatkov o lokacijah poslovalnic trgovin Jager, Mercator, in Tuš ter pretvorbo teh podatkov v geolokacije.

### Skupine uporabnikov

Projekt je namenjen razvijalcem, ki potrebujejo avtomatizirano zbiranje podatkov o lokacijah poslovalnic za nadaljnjo analizo in prikaz na zemljevidih.

### Potrebe uporabnikov

Projekt omogoča avtomatizirano zbiranje, shranjevanje in obdelavo podatkov o poslovalnicah, kar olajša delo uporabnikom, ki potrebujejo natančne in ažurne podatke o lokacijah trgovin. Skripte omogočajo enostavno pridobivanje podatkov ter njihovo pretvorbo v uporabno obliko za analizo ali vizualizacijo.

## 2. Opis rešitve

Projekt ScraperjiLokacij vključuje več skript za pridobivanje podatkov o poslovalnicah različnih trgovin in njihovo pretvorbo v geolokacije. Vsak scraper je specializiran za določeno trgovino in je napisan v jeziku, ki najbolje ustreza specifičnim zahtevam spletne strani, s katere pridobiva podatke. Projekt zagotavlja enostavno integracijo in uporabo teh podatkov za nadaljnjo analizo ali vizualizacijo.

## 3. Funkcionalne zahteve projekta

### 3.1. Jager Scraper Lokacij Poslovalnic

Scraper pridobi podatke o poslovalnicah trgovine Jager iz [spletne strani](https://www.trgovinejager.com/Poslovalnice/). Program je napisan v Kotlinu in uporablja knjižnico skrape{it} za pridobivanje podatkov. Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko ime-poslovalnice.json, katera se shrani v direktorij Locations.

#### Navodila za uporabo:
1. Namestite in vzpostavite Kotlin okolje.
2. Prenesite repozitorij.
3. Počakajte, da se namestitev konča.
4. Skripto lahko poženete z vašim IDE-jem ali pa z ukazom `./gradlew run`.
5. Počakajte, da se skripta izvede.
6. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah.

#### Delovanje programa:
1. Skripta obišče spletno stran [Jager poslovalnice](https://www.trgovinejager.com/Poslovalnice/).
2. Pridobi vse elemente poslovalnic s specifičnim classom.
3. Za vsako poslovalnico pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času.
4. Podatki se shranijo v JSON datoteko z imenom `ime-poslovalnice.json`.
5. Datoteke se shranijo v direktorij `Locations`.

### 3.2. Mercator Scraper Lokacij Poslovalnic

Scraper pridobi podatke o poslovalnicah trgovine Mercator iz [spletne strani ena](https://www.mercator.si/sitemap.xml/sitemap/Store/1) in [spletne strani dva](https://www.mercator.si/sitemap.xml/sitemap/Store/2). Program je napisan v Kotlinu in uporablja knjižnico skrape{it} za pridobivanje podatkov. Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko ime-poslovalnice.json, katera se shrani v direktorij Locations.

#### Navodila za uporabo:
1. Namestite in vzpostavite Kotlin okolje.
2. Prenesite repozitorij.
3. Počakajte, da se namestitev konča.
4. Skripto lahko poženete z vašim IDE-jem ali pa z ukazom `./gradlew run`.
5. Počakajte, da se skripta izvede.
6. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah.

#### Delovanje programa:
1. Skripta obišče spletne strani [spletna stran ena](https://www.mercator.si/sitemap.xml/sitemap/Store/1) in [spletna stran dva](https://www.mercator.si/sitemap.xml/sitemap/Store/2).
2. Za vsako poslovalnico pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času.
3. Podatki se shranijo v JSON datoteko z imenom `ime-poslovalnice.json`.
4. Datoteke se shranijo v direktorij `Locations`.

### 3.3. Tuš Scraper Lokacij Poslovalnic

Scraper pridobi podatke o poslovalnicah trgovine Tuš iz [spletne strani](https://www.tus.si/poslovalnice/). Program je napisan v JavaScriptu in uporablja knjižnico Puppeteer za pridobivanje podatkov. Med samim izvajanjem skripte se podatki o poslovalnicah shranijo v datoteko ime-poslovalnice.json, katera se shrani v direktorij Locations.

#### Navodila za uporabo:
1. Namestite Node.js in npm.
2. Prenesite repozitorij.
3. V terminalu poženite ukaz `npm install` za namestitev potrebnih knjižnic.
4. Počakajte, da se namestitev konča.
5. Skripto poženete z ukazom `node TusLocationScraper.js`.
6. Počakajte, da se skripta izvede.
7. Po končani izvedbi se v direktoriju `Locations` nahajajo datoteke z podatki o poslovalnicah.

#### Delovanje programa:
1. Skripta obišče spletno stran [Tuš poslovalnice](https://www.tus.si/poslovalnice/).
2. Pridobi vse elemente poslovalnic s specifičnim classom.
3. Za vsako poslovalnico pridobi podatke o imenu, naslovu, telefonu (opcijsko, drugače je null), delovnem času.
4. Podatki se shranijo v JSON datoteko z imenom `ime-poslovalnice.json`.
5. Datoteke se shranijo v direktorij `Locations`.

### 3.4. Program za Pretvorbo Naslovov v Geolokacije

Program pretvori naslove v geolokacije z uporabo Google-ovega Geolocation API. Prebere datoteke, ki jih generirajo scraperji, in za vsako poslovalnico pridobi naslov ter ga pretvori v geolokacijo.

#### Navodila za uporabo:
1. Namestite Node.js.
2. Prenesite repozitorij.
3. Poženite ukaz `npm install`.
4. Počakajte, da se namestitev konča.
5. Skripto lahko poženete z ukazom `node FindGeoLocation.js`.
6. Počakajte, da se skripta izvede.

#### Delovanje programa:
1. Program prebere datoteke poslovalnic iz direktorija `Locations`.
2. Pridobi naslov za vsako poslovalnico in ga pretvori v geolokacijo.
3. Geolokacija se shrani v datoteko z imenom `ime-poslovalnice.json` v direktoriju `GeoLocations`, ki vsebuje dodaten atribut `geolocation` (latitude in longitude).
4. Program obdeluje vse poslovalnice in pridobi njihove geolokacije.

### 3.5. Sistemske zahteve

1. **Kotlin okolje** za Jager in Mercator scraperje.
2. **Node.js in npm** za Tuš scraper in program za pretvorbo naslovov v geolokacije.
3. **Internetna povezava** za dostop do spletnih strani in API-jev.
4. **Prostor na disku** za shranjevanje JSON datotek z podatki o poslovalnicah in njihovih geolokacijah.
5. Priporocena je uporaba **IntelliJ IDEA** IDE-ja za kotlin in uporaba **vscode ali WebStrom** IDE-ja za node.js


