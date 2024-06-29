DSL (Domain Specific Language), se nahaja v repozatoriju [DSL](https://github.com/UberCode-ProjektniPraktikum/DSL)

# Deterministični Končni Avtomat (DFA) v Kotlinu

Datoteka `Automaton.kt` je osrednja komponenta tega projekta.

## Pregled

DFA je definiran z množico stanj, abecedo, začetnim stanjem in množico končnih stanj. Stanja in abeceda v tej datoteki so predstavljeni kot obsegi števil.

### Glavne Komponente

1. **Definicija Stanj in Abecede**: Stanja in abeceda DFA so definirani kot obsegi števil.
2. **Prehodna Funkcija**: Prehodna funkcija je implementirana kot dvodimenzionalno polje, ki mapira vsako stanje in vhodni simbol na naslednje stanje.
3. **Funkcija Simbolov**: Ta funkcija vrne simbol, ki je povezan z določenim stanjem.
4. **Inicializacijski Blok**: Ta blok kode določa prehode med stanji in dodeljuje simbole za vsako stanje. Vključuje prehode za različne vrste simbolov, kot so REAL, VARIABLE, PLUS, MINUS, TIMES, DIVIDES, INTEGER_DIVIDES, POW, LEFT_PAREN, RIGHT_PAREN, SKIP, ASSIGN, TERM, TO, BEGIN, END, EOF, DEFINE, CONSTRUCT_START, CONSTRUCT_END, HIGHWAY, FOR, WIDTH, DIVIDER, FREEWAY, CITY, ROAD, ONE_WAY, CURVE, BLIND, BUILDING, TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT, CROSSING, BRIDGE, RIVER, RIVER_FLOW, INTERSECTION, ROUNDABOUT, CENTER, RADIUS.
5. **Pomožne Funkcije**: Te funkcije so uporabljene za nastavitev prehodov in simbolov za določena stanja. Vključujejo `setTransition`, `setSymbol`, `multiTransitionForCharacter`, in `multiTransitionForNumber`.

### Pomožne Funkcije

Te funkcije pomagajo pri nastavitvi DFA:

- **`setTransition`**: Določa prehod iz enega stanja v drugo za določen vhodni simbol.
- **`setSymbol`**: Dodeli simbol določenemu stanju.
- **`multiTransitionForCharacter`**: Nastavi prehode za obseg vhodnih znakov.
- **`multiTransitionForNumber`**: Nastavi prehode za obseg številskih vhodov.

## Uporaba

Za uporabo DFA ustvarite instanco razreda `Automaton` in jo inicializirajte z ustreznimi stanjami in prehodi. Uporabite pomožne funkcije za določitev prehodov in simbolov za vsako stanje. DFA lahko nato obdela vhodne simbole in določi rezultatno stanje in simbol.

## Zaključek

Datoteka `Automaton.kt` zagotavlja celovito implementacijo DFA v Kotlinu. Z definiranjem stanj, prehodov in simbolov, ta DFA lahko obdeluje različne vhode in določi ustrezne akcije na podlagi prehodov stanj. Pomožne funkcije poenostavijo nastavitev in konfiguracijo DFA, kar omogoča enostavno razširitev in prilagoditev po potrebi.

# Parser v Kotlinu

Ta projekt vsebuje implementacijo parserja `Parser.kt`, ki analizira tokene, ki jih generira avtomat, in gradi abstraktno sintaktično drevo (AST).

## Pregled

Parser je odgovoren za analizo tokov vhodnih simbolov in gradnjo ustrezne strukture AST, ki predstavlja sintaktično strukturo vhodnega jezika.

### Glavne Komponente

1. **Razred Parser**: Ta razred je glavni del datoteke. Vsebuje metode za analizo različnih delov sintakse jezika, kot so izrazi, stavki in konstrukti.
2. **Metoda `parserStart`**: Ta metoda začne proces parsiranja. Preverja, ali je prvi simbol `CITY` in nato kliče metode za parsiranje ostalih delov sintakse.
3. **Metode za parsiranje konstruktov**: Te metode vključujejo `cityParts`, `cityPart`, `theRest`, `declaration`, `forDeclaration`, `road`, `river`, `crossing`, `roundabout`, `intersection`, `bridge` in druge. Te metode parsirajo posamezne konstrukte v jeziku in gradijo ustrezne dele AST.
4. **Metode za parsiranje izrazov**: Te metode vključujejo `calculation`, `additiveHyphen`, `multiplicative`, `multiplicativeHyphen`, `exponential`, `exponentialHyphen`, `unary` in `primary`. Te metode parsirajo izraze v jeziku in gradijo ustrezne dele AST.
5. **Pomožne metode**: Te metode vključujejo `isSameSymbol`, `isSameToken`, `getCoordinates` in druge. Te metode so uporabljene za preverjanje simbolov in lexemov ter za pridobivanje koordinat za konstrukte.

## Komponente

### Razred Parser

Razred `Parser` vsebuje glavno logiko za analizo sintakse jezika. Metode v tem razredu analizirajo različne dele sintakse, kot so izrazi, stavki in konstrukti, ter gradijo ustrezne dele AST.

### Metoda parserStart

Metoda `parserStart` začne proces parsiranja. Preveri, ali je prvi simbol `CITY`, in nato pokliče ustrezne metode za parsiranje preostalih delov sintakse.

### Metode za parsiranje konstruktov

Te metode parsirajo posamezne konstrukte v jeziku in gradijo ustrezne dele AST:

- **`cityParts`**
- **`cityPart`**
- **`theRest`**
- **`declaration`**
- **`forDeclaration`**
- **`road`**
- **`river`**
- **`crossing`**
- **`roundabout`**
- **`intersection`**
- **`bridge`**

### Metode za parsiranje izrazov

Te metode parsirajo izraze v jeziku in gradijo ustrezne dele AST:

- **`calculation`**
- **`additiveHyphen`**
- **`multiplicative`**
- **`multiplicativeHyphen`**
- **`exponential`**
- **`exponentialHyphen`**
- **`unary`**
- **`primary`**

### Pomožne metode

Te metode so uporabljene za preverjanje simbolov in lexemov ter za pridobivanje koordinat za konstrukte:

- **`isSameSymbol`**
- **`isSameToken`**
- **`getCoordinates`**

## Zaključek

Datoteka `Parser.kt` je ključni del projekta, saj implementira logiko parsiranja, ki je uporabljena za analizo in obdelavo vhodnih podatkov. S kombinacijo metod za parsiranje konstruktov in izrazov ter pomožnih metod, parser gradi abstraktno sintaktično drevo (AST), ki predstavlja strukturo vhodnega jezika.
