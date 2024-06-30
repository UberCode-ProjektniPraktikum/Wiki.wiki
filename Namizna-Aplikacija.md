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

4. Zaženite datoteko `Main.kt`.
# Ključni primeri uporabe

Ključni primeri uporabe so opisani v [ključnih funkcionalnostih](https://github.com/UberCode-ProjektniPraktikum/Wiki/wiki/Namizna-Aplikacija#klju%C4%8Dne-funkcionalnosti).\
Postopek kako jih izvesti pa je razviden v tem videoposnetku uporabe našega grafičnega vmesnika.
[namizna-aplikacija-video.zip](https://github.com/user-attachments/files/16044184/Posnetek.2024-06-10.080824.zip)\
Zaradi omejitev velikosti je bil videoposnetek stisnjen v `.zip` datoteko.