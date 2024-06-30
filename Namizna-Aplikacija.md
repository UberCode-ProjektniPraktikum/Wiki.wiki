# Projektne specifikacije
## 1. Predstavitev projekta Namizna Aplikacija v obliki SRS dokumenta
   1. #### Namen projekta

Namen projekta Namizna Aplikacija, je ustvaritev `grafičnega vmesnika` za poenostavljeno upravljanje s podatki, tako s tistimi pridobljeni preko scraparjev, kot tudi preostalimi podatki v naši podatkovni bazi.

Preko grafičnega vmesnika lahko administrator podatkovne baze `pregleda podatke` v poljubni tabeli in le te `selektivno ureja`.\
Prav tako služi aplikacija kot glavno orodje za upravljanje s scraperji in generatorjem namišljenih podatkov.

   2. #### Skupine uporabnikov

Aplikacija je namenjena za `administratorje podatkovne baze`, vendar lahko ti znotraj aplikacije določijo, če naj izvajajo poizvedbe na zaledni del spletne storitve, kot administratorji ali navadni uporabniki.

   3. #### Potrebe administratorjev

Če izvajajo poizvedbe, kot administratorji, so jim omogočene vse implementirani poti oz. končne točke na zalednem delu.\
Če pa izvajajo poizvedbe, kot navadni uporabniki, potem pa jim niso omogočene končne točke kot so npr. dodajanje novega prodajalca, pregled vseh uporabnikov spletne storitve ter druge končne točke.

## 2. Opis rešitve

Grafični vmesnik je napisan v programskem jeziku [Kotlin](https://kotlinlang.org). Za grafične gradnike smo uporabili [Compose for Desktop](https://www.jetbrains.com/lp/compose-multiplatform/). Za namene povezovanja na zaledni del naše spletne storitve smo uporabili [okHttp](https://square.github.io/okhttp/) knjižnico. Za generiranje namišljenih podatkov pa [kotlin-faker](https://github.com/serpro69/kotlin-faker) knjižnico.
Prav tako naša rešitev, temelji na pretvorbi podatkov v/iz `.json` formata. Za ta namen smo uporabili knjižnico [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization).

## 3. Funkcionalne zahteve projekta
   1. #### Ključne funkcionalnosti

- Pregled podatkov določene kolekcije v podatkovni bazi
- Selektivno urejanje podatkov
- Dodajanje novih podatkov
- Brisanje podatkov
- Pridobivanje podatkov preko scraperjev
- Generiranje namišljenih podatkov

2. #### Sistemske zahteve

- Izvajalno okolje [JDK](https://www.oracle.com/java/technologies/downloads/)
- Izgradno ogrodje [Gradle](https://gradle.org)
- Sistem za verzioniranje kode [Git](https://git-scm.com)
> [!TIP]
> Priporočamo tudi uporabo IDE-ja, ki je namenjen za programski jezik Kotlin.
> Sami razvijamo v orodju [Intellij IDEA](https://www.jetbrains.com/idea/).

# Navodila za namestitev

1. Preverite ali vaš sistem zadostuje vsem navedenim sistemskim zahtevam. Če katere točke ne zadovoljuje najprej namestite manjkajočo programsko opremo.
2. Klonirajte repozitorij [NamiznaAplikacija](https://github.com/UberCode-ProjektniPraktikum/NamiznaAplikacija). URL za kloniranje: ```https://github.com/UberCode-ProjektniPraktikum/NamiznaAplikacija.git```
3. Dodajte datoteko `config.json` v paket `util`.\
   Koda v datoteki `config.json`:
```
{
  "adminUsername" : "string",
  "adminPassword" : "string",
  "normalUsername" : "string",
  "normalPassword" : "string"
}
```
Pri čemer je `adminUsername` in `adminPassword` uporabniško ime in geslo administratorskega računa našega zalednega dela spletne storitve,\
`normalUsername` in `normalPassword` pa sta uporabniško ime in geslo katerega koli uporabnika naše spletne storitve.\
Registracija na našo spletno storitev je na voljo na tej povezavi [registracija](http://ubercode.ddns.net/register).

Podatki o prijavi administratorja pa so zaupne narave in so zato interni.
Zaradi tega boste primorani izvajati poizvedbe na naš zaledni del, kot navadni uporabnik naše spletne storitve.

4. Zaženite datoteko `Main.kt`. Pojavilo se bo okno z grafičnim vmesnikom. Za informacije o navigiranju in uporabi vmesnika glejte naslednjo točko.

# Ključni primeri uporabe

Vsi primeri uporabe našega vmesnika so našteti v [ključnih funkcionalnostih](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#klju%C4%8Dne-funkcionalnosti).

Pet najpogostejših načinov uporabe pa so:

1. #### Pregled podatkov določene kolekcije v podatkovni bazi

Po zagonu datoteke `Main.kt` se bo prikazalo okno našega grafičnega vmesnika. Privzeto se prikaže zavihek Credits and Info. Če želite pogledati podatke v kolekciji podatkovne baze morate samo klikniti s svojo miško na enega izmed gumbov v stranski vrstici. Na voljo so kolekcije Items, Custom Items, Users, Shopping Lists, Sellers in Branch Offices. Ko ste na željeni kolekciji se bo vam privzeto pokazal zmanjšan obseg podatkov za določen vnos v kolekciji. Poln pogled na en vnos lahko dosežete s klikom na dan vnos.

<img src="https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/149892259/0334a417-9f9b-4260-b98c-ef798c4741ed" alt="Prikaz podatkov v kolekciji Branch Offices" width="900" />

2. #### Selektivno urejanje podatkov

Najprej se pomaknemo na zavihek željene kolekcije podatkov. Sledite navodilov v točki [Pregled podatkov](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#pregled-podatkov-dolo%C4%8Dene-kolekcije-v-podatkovni-bazi).\
Po tem ko ste na željenem zavihku poiščeti vnos, ki ga želite urediti. To lahko naredite preko uporabe drsnega traka na skrajnem desnem robu okna ali pa preko uporabe srednjega gumba na miški. Podobno kot pri pregledu podatkov morate tukaj klikniti na dan vnos, da se vam prikaže poln pogled za dan vnos. V polnem pogledu boste desno spodaj zasledili ikono peresa. Ob kliku na ikono, se vam bodo prikazala vnosna polja za vse podatke danega vnosa. S pomočjo vnašanja podatkov v vnosna polja boste spremenili podatke danega vnosa, ki ga urejate. Spremembe, ki ste jih naredili pa morate potrditi s klikom na gumb Save, ki se prikaže levo spodaj, ko urejate določen vnos.

<img src="https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/149892259/25f1053d-75dc-4820-a8a0-0be6ef40c7be" alt="Prikaz vnosnih polj ob urejanju določenega vnosa v kolekciji Branch Offices" width="400" />

3. #### Pridobivanje podatkov preko scraperjev

Grafični vmesnik nam pri tej točki ponuja dva scraperja.
#### Scraper lokacij
Če želimo pridobiti podatke o lokacijah poslovalnic moramo kliknit na gumb Kotlin Scraper. Ob kliku na gumb se takoj začne izvajat sam scraper. Po približno nekaj sekundah se nam prikažejo vse pridobljene lokacije poslovalnic.

<img src="https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/149892259/c7d98080-8e3c-4b07-9abb-cf19ad75437c" alt="Kotlin Scraper" width="900" />

#### Scraper izdelkov
Podatke o izdelkih pa pridobimo preko klika gumba JavaScript Scraper v stranski vrstici. Ob kliku na gumb se nam prikaže vnosno polje, v katero podamo željeno število izdelkov, ki jih naj pridobi scraper. Po vnosu številke moramo klikniti na gumb Scrape, da zaženemo ta scraper. Podobno kot pri prejšnjem scraperju se nam tudi tu prikaže list vseh pridobljenih izdelkov.

<img src="https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/149892259/6820a271-f230-4230-9eb3-23eb37035e96" alt="JavaScript Scraper" width="600" />

4. #### Dodajanje podatkov

Administrator lahko podatke vnaša v podatkovno bazo preko vmesnika na dva načina. Prvi je preko uporabe scraperjev, glej točko [3. Pridobivanje podatkov](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#pridobivanje-podatkov-preko-scraperjev), drugi način pa je preko uporabe generatorja namišljenih podatkov, glej točko [5. Generiranje podatkov](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#generiranje-nami%C5%A1ljenih-podatkov). Ne glede na to za kateri način se odloči administrator se shranjevanje novih podatkov izvede podobno, kot urejanje podatkov, preko klika gumba Save, glej točko [2. Urejanje podatkov](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#selektivno-urejanje-podatkov).

5. #### Generiranje namišljenih podatkov

Za generiranje naključnih podatkov mora uporabnik klikniti na gumb Faker v stranski vrstici. Ob kliku na gumb se mu prikaže zavihek za delo s fakerjem. Uporabnik mora samo vnesti število in tip podatkov, ki jih želi generirati. Po vnosu obojega mora še samo klikniti na gumb Generate Data. Po kliku na gumb se mu bo prikazal list namišljenih podatkov. Te lahko pregleda, ureja in vnaša v podatkovno bazo enako kot razloženo v prejšnjih točkah.

<img src="https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/149892259/61acc5d6-f830-4cbb-ba97-4240adda37f1" alt="Generiranje podatkov za uporabnike" width="900" />

# Videoposnetek uporabe
Za dodatne informacije o uporabi grafičnega vmesnika dodajamo tudi videoposnetek same uporabe
[namizna-aplikacija-video.zip](https://github.com/user-attachments/files/16044184/Posnetek.2024-06-10.080824.zip).\
Zaradi omejitev velikosti je bil videoposnetek stisnjen v `.zip` datoteko.