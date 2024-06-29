# Spletna Aplikacija

## Opis
Spletna Aplikacija je razdeljena na back end in front end.

### Back End

Back end aplikacije vsebuje logiko za obdelavo podatkov in upravljanje z njimi. Glavne komponente vključujejo:

Routers (Usmerjevalniki): Definirajo poti (endpoints), preko katerih se front end aplikacija povezuje z back endom. Usmerjajo zahteve na ustrezne kontrolerje.

Models (Modeli): Opredeljujejo strukturo podatkov in shemo za shranjevanje v podatkovno bazo ali drugo shrambo podatkov.

Controllers (Kontrolerji): Vsebujejo poslovno logiko aplikacije. Obdelujejo zahteve od usmerjevalnikov, komunicirajo z modeli za dostop do podatkov in vračajo ustrezne odgovore.

### Front End (React)

Front end aplikacije je razvit v Reactu, JavaScript knjižnici za gradnjo uporabniških vmesnikov. Vključuje naslednje komponente:

Komponente Reacta: Definirajo delčke uporabniškega vmesnika, kot so gumbi, obrazci, sezname itd.

HTML: Struktura strani, generirana dinamično s pomočjo React komponent.

CSS: Stilizacija komponent, ki določa izgled in postavitev elementov na strani.

JavaScript: Omogoča dinamično interakcijo z uporabnikom in komunikacijo z back endom preko API klicev.

React omogoča dinamično interakcijo z uporabnikom in posodabljanje vsebine brez potrebe po polnem ponovnem nalaganju strani. Komunicira z back endom preko API klicev, da pridobi in pošlje podatke, ki jih prikaže uporabniku.

## Back End

## Front End

### AddBranchOffice.js:

#### Opis
Komponenta **Dodajanje Podružnice** v React-u omogoča uporabnikom, da dodajo novo podružnico v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o podružnici.

#### Polja Obrazca
- **Ime**: Ime podružnice.
- **Tip Lokacije**: Vrsta lokacije (privzeto nastavljeno na 'Point').
- **Zemljepisna Širina in Dolžina**: Koordinate lokacije podružnice.
- **Telefonska Številka**: Telefonska številka podružnice.
- **Prodajalec**: Prodajalec, povezan s to podružnico.
- **Naslov**: Naslov podružnice.
- **Delovni Čas**: Delovni čas podružnice za vsak dan v tednu.
- **Zaprte Datumi**: Datumi, ko je podružnica zaprta.

#### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novi podružnici se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju podružnice.

