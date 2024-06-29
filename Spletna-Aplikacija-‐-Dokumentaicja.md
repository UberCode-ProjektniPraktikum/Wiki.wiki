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

#### AddBranchOffice.js:

AddBranchOffice je komponenta v Reactu, ki omogoča uporabniku, da doda novo podružnico v aplikacijo. Komponenta je oblikovana kot obrazec, ki sprejme različne podatke o podružnici, vključno z imenom, lokacijo, telefonsko številko, prodajalcem, naslovom, delovnim časom in datumi, ko je podružnica zaprta.
Podrobnosti o posameznih poljih: 
 
name: Ime podružnice.

locationType: Tip lokacije, privzeto nastavljeno na 'Point'.

latitude in longitude: Koordinate lokacije podružnice.

phoneNumber: Telefonska številka podružnice.

seller: Prodajalec, ki je povezan s to podružnico.

address: Naslov podružnice.

workingHours: Delovni čas podružnice za vsak dan v tednu.

closedDates: Datumi, ko je podružnica zaprta.

Ko uporabnik izpolni obrazec in ga pošlje, se podatki o novi podružnici pošljejo na strežnik preko HTTP zahteve POST. Če je zahteva uspešna, se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem shranjevanju podružnice.


