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

#### Description
The **AddBranchOffice** component in React allows users to add a new branch office to the application. It is designed as a form that collects various details about the branch office.

#### Form Fields
- **Name**: Name of the branch.
- **Location Type**: Type of location (default set to 'Point').
- **Latitude and Longitude**: Coordinates of the branch location.
- **Phone Number**: Phone number of the branch.
- **Seller**: Salesperson associated with this branch.
- **Address**: Address of the branch.
- **Working Hours**: Operating hours of the branch for each day of the week.
- **Closed Dates**: Dates when the branch is closed.

#### Submission
When the user completes and submits the form:
- The data about the new branch office is sent to the server via an HTTP POST request.
- Upon successful submission, the form resets, and the user is presented with a notification confirming the successful addition of the branch office.



