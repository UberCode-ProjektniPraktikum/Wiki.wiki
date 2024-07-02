# Projektne specifikacije
## 1. Predstavitev projekta Spletna Aplikacija v obliki SRS dokumenta
   1. #### Namen projekta

Namen projekta Spletna Aplikacija je ustvaritev spletnega vmesnika za upravljanje s podatki, ki vključuje obdelavo in prikaz podatkov, pridobljenih iz različnih virov. Spletna aplikacija omogoča uporabnikom dodajanje, urejanje in pregled podatkov preko enostavnega in intuitivnega uporabniškega vmesnika.

   2. #### Skupine uporabnikov

Aplikacija je namenjena za širok spekter uporabnikov, vključno z administratorji, prodajalci in končnimi uporabniki. Administratorji imajo dostop do vseh funkcionalnosti in lahko upravljajo z vsemi vidiki podatkovne baze. Prodajalci lahko upravljajo s svojimi prodajnimi podatki, medtem ko imajo končni uporabniki dostop do pregledovanja podatkov in izvajanja osnovnih operacij.

   3. #### Potrebe uporabnikov

- **Administratorji**: Potrebujejo popoln dostop do vseh funkcionalnosti za upravljanje s podatki, vključno z dodajanjem, urejanjem, brisanjem in pregledovanjem podatkov.
- **Prodajalci**: Potrebujejo dostop do svojih prodajnih podatkov, vključno z dodajanjem novih izdelkov, popustnih kartic in podružnic.
- **Končni uporabniki**: Potrebujejo možnost pregledovanja podatkov, izvajanja poizvedb in osnovnih operacij, kot so iskanje in filtriranje podatkov.

## 2. Opis rešitve

Spletna aplikacija je razdeljena na zaledni del in čelni del. Zaledni del skrbi za obdelavo in upravljanje s podatki, medtem ko čelni del zagotavlja uporabniški vmesnik za interakcijo z aplikacijo. 

### Zaledni del

Zaledni del aplikacije vsebuje logiko za obdelavo podatkov in upravljanje z njimi. Glavne komponente vključujejo:

- **Routers (Usmerjevalniki)**: Definirajo poti (endpoints), preko katerih se čelni del aplikacija povezuje z Zalednim delom. Usmerjajo zahteve na ustrezne kontrolerje.
- **Models (Modeli)**: Opredeljujejo strukturo podatkov in shemo za shranjevanje v podatkovno bazo ali drugo shrambo podatkov.
- **Controllers (Kontrolerji)**: Vsebujejo poslovno logiko aplikacije. Obdelujejo zahteve od usmerjevalnikov, komunicirajo z modeli za dostop do podatkov in vračajo ustrezne odgovore.

### Čelni del

Čelni del aplikacije je razvit v Reactu, JavaScript knjižnici za gradnjo uporabniških vmesnikov. Vključuje naslednje komponente:

- **Komponente Reacta**: Definirajo delčke uporabniškega vmesnika, kot so gumbi, obrazci, seznami itd.
- **HTML**: Struktura strani, generirana dinamično s pomočjo React komponent.
- **CSS**: Stilizacija komponent, ki določa izgled in postavitev elementov na strani.
- **JavaScript**: Omogoča dinamično interakcijo z uporabnikom in komunikacijo z zalednim delom preko API klicev.

React omogoča dinamično interakcijo z uporabnikom in posodabljanje vsebine brez potrebe po polnem ponovnem nalaganju strani. Komunicira z zalednim delom preko API klicev, da pridobi in pošlje podatke, ki jih prikaže uporabniku.

## 3. Funkcionalne zahteve projekta

### 1. Čelni del

#### 1.1. **AddBranchOffice.js:**

##### Opis

Komponenta **Dodajanje Podružnice** v React-u omogoča uporabnikom, da dodajo novo podružnico v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o podružnici.

##### Polja Obrazca

- **Ime**: Ime podružnice.
- **Tip Lokacije**: Vrsta lokacije (privzeto nastavljeno na 'Point').
- **Zemljepisna Širina in Dolžina**: Koordinate lokacije podružnice.
- **Telefonska Številka**: Telefonska številka podružnice.
- **Prodajalec**: Prodajalec, povezan s to podružnico.
- **Naslov**: Naslov podružnice.
- **Delovni Čas**: Delovni čas podružnice za vsak dan v tednu.
- **Zaprti Datumi**: Datumi, ko je podružnica zaprta.

##### Oddaja Obrazca

Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novi podružnici se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju podružnice.

#### 1.2. **AddDiscountCard.js:**

##### Opis

Komponenta **Dodajanje Popustne Kartice** v React-u omogoča uporabnikom, da dodajo novo popustno kartico v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o popustni kartici.

##### Polja Obrazca

- **Ime**: Ime popustne kartice.
- **Ima Številko**: Polje, ki določa, ali ima popustna kartica številko ali ne.
- **Prodajalec**: Prodajalec, povezan s to popustno kartico.

##### Oddaja Obrazca

Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novi popustni kartici se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju popustne kartice.

#### 1.3. **AddItem.js:**

##### Opis

Komponenta **Dodajanje Izdelka** v React-u omogoča uporabnikom, da dodajo nov izdelek v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o izdelku.

##### Polja Obrazca

- **Ime**: Ime izdelka.
- **Kategorija**: Kategorija izdelka.
- **EAN**: EAN koda izdelka.
- **URL Slike**: URL naslov slike izdelka.
- **Cena**: Cena izdelka.
- **Cena na enoto**: Cena izdelka na enoto.
- **Enota**: Enota izdelka.
- **Masa**: Masa izdelka.
- **Znamka**: Znamka izdelka.
- **Na zalogi**: Polje, ki določa, ali je izdelek na zalogi ali ne.
- **Prodajalec**: Prodajalec, povezan s tem izdelkom.

##### Oddaja Obrazca

Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novem izdelku se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju izdelka.

#### 1.4. AddItemDiscount.js:

##### Opis
Komponenta **Dodajanje Popustnega Izdelka** v React-u omogoča uporabnikom, da dodajo nov popustni izdelek v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o popustnem izdelku.

##### Polja Obrazca
- **Ime Popusta**: Ime popustnega izdelka.
- **EAN**: EAN koda izdelka.
- **Cena**: Cena izdelka.
- **Cena s Popustom**: Cena izdelka s popustom.
- **Velikost Popusta**: Velikost popusta na izdelek.
- **Veljaven Od**: Datum, od katerega je popust veljaven.
- **Veljaven Do**: Datum, do katerega je popust veljaven.
- **Popustna Kartica**: Polje, ki določa, ali je za popust potrebna popustna kartica.
- **Prodajalec**: Prodajalec, povezan s tem popustnim izdelkom.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novem popustnem izdelku se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju popustnega izdelka.

#### 1.5. AddSeller.js:

##### Opis
Komponenta **Dodajanje Prodajalca** v React-u omogoča uporabnikom, da dodajo novega prodajalca v aplikacijo. Oblikovana je kot obrazec, ki zbira različne podrobnosti o prodajalcu.

##### Polja Obrazca
- **Ime**: Ime prodajalca.
- **E-pošta**: E-poštni naslov prodajalca.
- **Telefonska Številka**: Telefonska številka prodajalca.
- **Podružnice**: Seznam podružnic, povezanih s prodajalcem.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novem prodajalcu se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju prodajalca.


#### 1.6. AddShoppingList.js:

##### Opis
Komponenta **Dodajanje Nakupovalne Liste** v React-u omogoča uporabnikom, da dodajo novo nakupovalno listo v aplikacijo. Oblikovana je kot obrazec, ki zbira podrobnosti o nakupovalni listi.

##### Polja Obrazca
- **Ime**: Ime nakupovalne liste.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novi nakupovalni listi se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju nakupovalne liste.

#### 1.7. AdminLogin.js:

##### Opis
Komponenta **AdminLogin** v React-u omogoča administratorjem, da se prijavijo v aplikacijo. Oblikovana je kot obrazec, ki zbira uporabniško ime in geslo administratorja.

##### Polja Obrazca
- **Uporabniško Ime**: Uporabniško ime administratorja.
- **Geslo**: Geslo administratorja.

##### Oddaja Obrazca
Ko administrator izpolni in pošlje obrazec:
- Podatki za prijavo se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešni prijavi se uporabniku prikaže obvestilo o uspešni prijavi in se preusmeri na profilno stran.

#### 1.8. CheapestSeller.js:

##### Opis
Komponenta **CheapestSeller** v React-u omogoča uporabnikom, da najdejo najcenejšega prodajalca za izbrane izdelke. Oblikovana je kot seznam, ki prikazuje podrobnosti o izdelkih in skupno ceno.

##### Funkcionalnosti
- Prikazuje podrobnosti o izdelkih, kot so ime, blagovna znamka, kategorija, cena, popust in količina.
- Omogoča uporabnikom, da označijo izdelke, ki so jih kupili.
- Omogoča uporabnikom, da končajo nakupovanje in odstranijo označene izdelke iz seznama.

##### Uporaba
Komponenta se aktivira, ko uporabnik izbere možnost za iskanje najcenejšega prodajalca. Po prejemu podatkov o izdelkih iz strežnika se prikaže seznam izdelkov z najcenejšim prodajalcem. Uporabniki lahko označijo izdelke, ki so jih kupili, in končajo nakupovanje, kar odstrani označene izdelke iz seznama.

#### 1.9. DiscountCard.js:

##### Opis
Komponenta **DiscountCard** v React-u omogoča uporabnikom, da upravljajo s popustnimi karticami v aplikaciji. Vključuje komponente za dodajanje in spreminjanje popustnih kartic.

##### Dodajanje Popustne Kartice
Komponenta **AddDiscountCard** omogoča uporabnikom, da dodajo novo popustno kartico. Oblikovana je kot obrazec, ki zbira različne podrobnosti o popustni kartici.

##### Polja Obrazca
- **Ime**: Ime popustne kartice.
- **Prodajalec**: Prodajalec, povezan s to popustno kartico.
- **Popust**: Vrednost popusta, ki ga nudi popustna kartica.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novi popustni kartici se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem dodajanju popustne kartice.

##### Spreminjanje Popustne Kartice
Komponenta **ModifyDiscountCard** omogoča uporabnikom, da spremenijo podatke o obstoječi popustni kartici. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o popustni kartici in omogoča njihovo spreminjanje.

#### 1.10. EditBranchOffice.js:

##### Opis
Komponenta **EditBranchOffice** v React-u omogoča uporabnikom, da urejajo obstoječe podružnice v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o podružnici in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime**: Ime podružnice.
- **Tip Lokacije**: Vrsta lokacije (privzeto nastavljeno na 'Point').
- **Zemljepisna Širina in Dolžina**: Koordinate lokacije podružnice.
- **Telefonska Številka**: Telefonska številka podružnice.
- **Prodajalec**: Prodajalec, povezan s to podružnico.
- **Naslov**: Naslov podružnice.
- **Delovni Čas**: Delovni čas podružnice za vsak dan v tednu.
- **Zaprte Datumi**: Datumi, ko je podružnica zaprta.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjeni podružnici se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju podružnice.

#### 1.11. EditDiscountCard.js:

##### Opis
Komponenta **EditDiscountCard** v React-u omogoča uporabnikom, da urejajo obstoječe popustne kartice v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o popustni kartici in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime**: Ime popustne kartice.
- **Ima Številko**: Označuje, ali ima popustna kartica številko.
- **Prodajalec**: Prodajalec, povezan s to popustno kartico.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjeni popustni kartici se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju popustne kartice.

#### 1.12. EditItem.js:

##### Opis
Komponenta **EditItem** v React-u omogoča uporabnikom, da urejajo obstoječe izdelke v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o izdelku in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime**: Ime izdelka.
- **Kategorija**: Kategorija izdelka.
- **EAN**: EAN koda izdelka.
- **Slika**: URL slike izdelka.
- **Cena**: Cena izdelka.
- **Cena na enoto**: Cena izdelka na enoto.
- **Enota**: Enota izdelka.
- **Masa**: Masa izdelka.
- **Blagovna znamka**: Blagovna znamka izdelka.
- **Na zalogi**: Označuje, ali je izdelek na zalogi.
- **Prodajalec**: Prodajalec, povezan s tem izdelkom.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjenem izdelku se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju izdelka.

#### 1.13. EditDiscountItem.js:

##### Opis
Komponenta **EditDiscountItem** v React-u omogoča uporabnikom, da urejajo obstoječe popustne izdelke v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o popustnem izdelku in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime Popusta**: Ime popustnega izdelka.
- **Cena**: Cena izdelka.
- **Cena s Popustom**: Cena izdelka s popustom.
- **Velikost Popusta**: Velikost popusta.
- **Veljaven Od**: Datum, od katerega je popust veljaven.
- **Veljaven Do**: Datum, do katerega je popust veljaven.
- **Popustna Kartica**: Označuje, ali je za popust potrebna popustna kartica.
- **Prodajalec**: Prodajalec, povezan s tem popustnim izdelkom.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjenem popustnem izdelku se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju popustnega izdelka.

#### 1.14. EditSeller.js:

##### Opis
Komponenta **EditSeller** v React-u omogoča uporabnikom, da urejajo obstoječe prodajalce v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o prodajalcu in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime**: Ime prodajalca.
- **Telefonska Številka**: Telefonska številka prodajalca.
- **Email**: Email naslov prodajalca.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjenem prodajalcu se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju prodajalca.

#### 1.15. EditShoppingList.js:

##### Opis
Komponenta **EditShoppingList** v React-u omogoča uporabnikom, da urejajo obstoječe nakupovalne sezname v aplikaciji. Oblikovana je kot obrazec, ki prikazuje trenutne podrobnosti o nakupovalnem seznamu in omogoča njihovo spreminjanje.

##### Polja Obrazca
- **Ime**: Ime nakupovalnega seznama.
- **Izdelki**: Seznam izdelkov na nakupovalnem seznamu. Vsak izdelek vključuje EAN kodo in količino.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o spremenjenem nakupovalnem seznamu se pošljejo na strežnik preko HTTP zahteve PUT.
- Ob uspešnem oddajanju se obrazec ponastavi in uporabniku se prikaže obvestilo o uspešnem urejanju nakupovalnega seznama.

#### 1.16. Header.js:

##### Opis
Komponenta **Header** v React-u prikazuje glavo aplikacije, ki vključuje navigacijsko vrstico. Navigacijska vrstica vsebuje povezave do različnih delov aplikacije, ki so dostopni glede na to, ali je uporabnik prijavljen ali ne.

##### Navigacijske Povezave
- **Home**: Povezava do domače strani.
- **Profile**: Povezava do profila uporabnika (vidno samo, če je uporabnik prijavljen).
- **Map**: Povezava do zemljevida (vidno samo, če je uporabnik prijavljen).
- **Seller**: Povezava do prodajalca (vidno samo, če je uporabnik prijavljen).
- **Branch Office**: Povezava do podružnice (vidno samo, če je uporabnik prijavljen).
- **Item**: Povezava do izdelka (vidno samo, če je uporabnik prijavljen).
- **Discount Card**: Povezava do popustne kartice (vidno samo, če je uporabnik prijavljen).
- **Discount Item**: Povezava do popustnega izdelka (vidno samo, če je uporabnik prijavljen).
- **Create List**: Povezava do ustvarjanja seznama (vidno samo, če je uporabnik prijavljen).
- **My Lists**: Povezava do mojih seznamov (vidno samo, če je uporabnik prijavljen).
- **Login**: Povezava do prijave (vidno samo, če uporabnik ni prijavljen).
- **Register**: Povezava do registracije (vidno samo, če uporabnik ni prijavljen).
- **Logout**: Povezava do odjave (vidno samo, če je uporabnik prijavljen).

##### Funkcionalnost
Komponenta **Header** uporablja kontekst uporabnika za določanje, katere povezave so vidne. Če je uporabnik prijavljen, so prikazane povezave, ki so relevantne za prijavljene uporabnike. Če uporabnik ni prijavljen, so prikazane povezave za prijavo in registracijo.

#### 1.17. ItemSearch.js:

##### Opis
Komponenta **ItemSearch** v React-u omogoča uporabnikom, da iščejo izdelke v aplikaciji. Oblikovana je kot iskalno polje, ki zbira iskalni izraz uporabnika.

##### Polje Iskanja
- **Add Item**: Iskalni izraz uporabnika.

##### Izvajanje Iskanja
Ko uporabnik vpiše iskalni izraz in klikne na gumb za iskanje:
- Iskalni izraz se pošlje na strežnik preko HTTP zahteve GET.
- Strežnik vrne seznam izdelkov, ki ustrezajo iskalnemu izrazu.
- Seznam izdelkov se prikaže uporabniku.
- Če iskanje ne vrne nobenih rezultatov, se prikaže sporočilo "No items found".

#### 1.18. LocationInfo.js:

##### Opis
Komponenta **LocationInfo** v React-u prikazuje podrobnosti o določeni lokaciji. Te podrobnosti vključujejo ime lokacije, naslov, telefonsko številko, delovni čas in datume, ko je lokacija zaprta.

##### Lastnosti
- **location**: Objekt, ki vsebuje podrobnosti o lokaciji.
- **toggleMoreInfo**: Funkcija, ki omogoča prikaz ali skrivanje dodatnih informacij o lokaciji.
- **moreInfoVisibility**: Stanje, ki določa, ali so dodatne informacije o lokaciji vidne ali ne.

##### Funkcionalnost
Komponenta **LocationInfo** prikazuje podrobnosti o lokaciji, ki vključujejo ime lokacije, naslov in telefonsko številko. Uporabnik lahko klikne na povezavo "Show Info" ali "Hide Info", da prikaže ali skrije dodatne informacije, ki vključujejo delovni čas in datume, ko je lokacija zaprta.

#### 1.19. Login.js:

##### Opis
Komponenta **Login** v React-u omogoča uporabnikom, da se prijavijo v aplikacijo. Oblikovana je kot obrazec, ki zbira uporabniško ime in geslo uporabnika.

##### Polja Obrazca
- **Username**: Uporabniško ime uporabnika.
- **Password**: Geslo uporabnika.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o prijavi se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešni prijavi se uporabnik preusmeri na profilno stran.
- Če prijava ni uspešna, se prikaže napaka "Invalid username or password".

#### 1.20. Logout.js:

##### Opis
Komponenta **Logout** v React-u omogoča uporabnikom, da se odjavijo iz aplikacije. Ob odjavi se uporabniški in JWT token kontekst nastavita na null.

##### Funkcionalnost
Ko se komponenta naloži:
- Uporabniški in JWT token kontekst se nastavita na null.
- Izvede se HTTP zahteva GET na strežnik za odjavo uporabnika.
- Uporabnik se preusmeri na domačo stran.

#### Uporaba
Komponenta **Logout** se lahko uporabi za odjavo uporabnika iz aplikacije. Po odjavi se uporabnik preusmeri na domačo stran.

#### 1.21. Map.js:

##### Opis
Komponenta **Map** v React-u omogoča uporabnikom, da vidijo lokacije podružnic na zemljevidu. Zemljevid prikazuje markerje za vsako podružnico, ki so oblikovani glede na ime prodajalca in stanje odprtosti podružnice.

##### Lastnosti
- **isOpenNow**: Stanje, ki določa, ali se prikažejo samo trenutno odprte podružnice ali vse.
- **selectedSellers**: Seznam izbranih prodajalcev, katerih podružnice se prikažejo na zemljevidu.
- **radius**: Radij iskanja za prikaz podružnic v določenem radiju od uporabnikove lokacije.
- **isSliderActive**: Stanje, ki določa, ali je aktiviran drsnik za izbiro radija iskanja.

##### Funkcionalnost
Komponenta **Map** prikazuje zemljevid z markerji za vsako podružnico. Markerji so oblikovani glede na ime prodajalca in stanje odprtosti podružnice. Uporabnik lahko izbere, ali želi videti samo trenutno odprte podružnice ali vse, in lahko izbere, kateri prodajalci se prikažejo na zemljevidu. Prav tako lahko uporabnik aktivira drsnik za izbiro radija iskanja, da se prikažejo samo podružnice v določenem radiju od njegove lokacije.

#### 1.22. MapFilter.js:

##### Opis
Komponenta **MapFilter** v React-u omogoča uporabnikom, da filtrirajo podružnice, ki se prikažejo na zemljevidu. Uporabniki lahko izberejo, kateri prodajalci se prikažejo na zemljevidu, ali se prikažejo samo trenutno odprte podružnice, in lahko aktivirajo drsnik za izbiro radija iskanja.

##### Lastnosti
- **selectedSellers**: Seznam izbranih prodajalcev, katerih podružnice se prikažejo na zemljevidu.
- **isOpenNow**: Stanje, ki določa, ali se prikažejo samo trenutno odprte podružnice ali vse.
- **setRadius**: Funkcija za nastavitev radija iskanja.
- **isSliderActive**: Stanje, ki določa, ali je aktiviran drsnik za izbiro radija iskanja.
- **setIsSliderActive**: Funkcija za nastavitev stanja drsnika.

##### Funkcionalnost
Komponenta **MapFilter** omogoča uporabnikom, da filtrirajo podružnice, ki se prikažejo na zemljevidu. Uporabniki lahko izberejo, kateri prodajalci se prikažejo na zemljevidu, in ali se prikažejo samo trenutno odprte podružnice. Prav tako lahko uporabniki aktivirajo drsnik za izbiro radija iskanja, da se prikažejo samo podružnice v določenem radiju od njihove lokacije.

#### 1.23. ModifyBranchOffice.js:

##### Opis
Komponenta **ModifyBranchOffice** v React-u omogoča uporabnikom, da urejajo podatke o obstoječih podružnicah v aplikaciji. Uporabniki lahko izberejo podružnico, ki jo želijo urediti, in spremenijo njene podrobnosti.

##### Lastnosti
- **triggerRender**: Stanje, ki sproži ponovno renderiranje komponente.
- **page**: Trenutna stran, ki se prikazuje.
- **size**: Število podružnic, ki se prikazujejo na stran.
- **totalPages**: Skupno število strani.
- **sellers**: Seznam vseh prodajalcev.
- **selectedSellers**: Seznam izbranih prodajalcev, katerih podružnice se prikažejo na strani.
- **filter**: Filter za prikaz podružnic.

##### Funkcionalnost
Komponenta **ModifyBranchOffice** omogoča uporabnikom, da urejajo podatke o obstoječih podružnicah. Uporabniki lahko izberejo podružnico, ki jo želijo urediti, in spremenijo njene podrobnosti, vključno z imenom, naslovom, telefonsko številko, delovnim časom in datumi, ko je podružnica zaprta. Prav tako lahko uporabniki izbrišejo podružnico.

##### Uporaba
Komponenta **ModifyBranchOffice** se lahko uporabi za urejanje podatkov o obstoječih podružnicah. Po uspešnem urejanju se podatki o podružnici posodobijo na strežniku.

##### 1.24. ModifyDiscountCard.js:

##### Opis
Komponenta **ModifyDiscountCard** v React-u omogoča uporabnikom, da urejajo podatke o obstoječih popustniških karticah v aplikaciji. Uporabniki lahko izberejo popustniško kartico, ki jo želijo urediti, in spremenijo njene podrobnosti.

##### Lastnosti
- **triggerRender**: Stanje, ki sproži ponovno renderiranje komponente.

##### Funkcionalnost
Komponenta **ModifyDiscountCard** omogoča uporabnikom, da urejajo podatke o obstoječih popustniških karticah. Uporabniki lahko izberejo popustniško kartico, ki jo želijo urediti, in spremenijo njene podrobnosti, vključno z imenom in prodajalcem. Prav tako lahko uporabniki izbrišejo popustniško kartico.

##### Uporaba
Komponenta **ModifyDiscountCard** se lahko uporabi za urejanje podatkov o obstoječih popustniških karticah. Po uspešnem urejanju se podatki o popustniški kartici posodobijo na strežniku.

_______________________________________________________

#### 1.25. ModifyItem.js:

##### Opis
Komponenta **ModifyItem** v React-u omogoča uporabnikom, da urejajo podatke o obstoječih izdelkih v aplikaciji. Uporabniki lahko izberejo izdelek, ki ga želijo urediti, in spremenijo njegove podrobnosti.

##### Lastnosti
- **triggerRender**: Stanje, ki sproži ponovno renderiranje komponente.

##### Funkcionalnost
Komponenta **ModifyItem** omogoča uporabnikom, da urejajo podatke o obstoječih izdelkih. Uporabniki lahko izberejo izdelek, ki ga želijo urediti, in spremenijo njegove podrobnosti, vključno z imenom, opisom, ceno in količino na zalogi. Prav tako lahko uporabniki izbrišejo izdelek.

##### Uporaba
Komponenta **ModifyItem** se lahko uporabi za urejanje podatkov o obstoječih izdelkih. Po uspešnem urejanju se podatki o izdelku posodobijo na strežniku.

#### 1.26. ModifyDiscountItem.js:

##### Opis
Komponenta **ModifyDiscountItem** v React-u omogoča uporabnikom, da urejajo podatke o obstoječih popustnih izdelkih v aplikaciji. Uporabniki lahko izberejo popustni izdelek, ki ga želijo urediti, in spremenijo njegove podrobnosti.

##### Lastnosti
- **triggerRender**: Stanje, ki sproži ponovno renderiranje komponente.

##### Funkcionalnost
Komponenta **ModifyDiscountItem** omogoča uporabnikom, da urejajo podatke o obstoječih popustnih izdelkih. Uporabniki lahko izberejo popustni izdelek, ki ga želijo urediti, in spremenijo njegove podrobnosti, vključno z imenom popusta, ceno, popustno ceno, velikostjo popusta, veljavnostjo in ali je povezan s popustno kartico. Prav tako lahko uporabniki izbrišejo popustni izdelek.

##### Uporaba
Komponenta **ModifyDiscountItem** se lahko uporabi za urejanje podatkov o obstoječih popustnih izdelkih. Po uspešnem urejanju se podatki o popustnem izdelku posodobijo na strežniku.

#### 1.27. ModifySeller.js:

#### Opis
Komponenta **ModifySeller** v React-u omogoča uporabnikom, da urejajo podatke o obstoječih prodajalcih v aplikaciji. Uporabniki lahko izberejo prodajalca, ki ga želijo urediti, in spremenijo njegove podrobnosti.

##### Lastnosti
- **triggerRender**: Stanje, ki sproži ponovno renderiranje komponente.

##### Funkcionalnost
Komponenta **ModifySeller** omogoča uporabnikom, da urejajo podatke o obstoječih prodajalcih. Uporabniki lahko izberejo prodajalca, ki ga želijo urediti, in spremenijo njegove podrobnosti, vključno z imenom, telefonsko številko in e-pošto. Prav tako lahko uporabniki izbrišejo prodajalca.

##### Uporaba
Komponenta **ModifySeller** se lahko uporabi za urejanje podatkov o obstoječih prodajalcih. Po uspešnem urejanju se podatki o prodajalcu posodobijo na strežniku.

#### 1.28. MoveToUserLocationButton.js:

##### Opis
Komponenta **MoveToUserLocationButton** v React-u omogoča uporabnikom, da se premaknejo na svojo trenutno lokacijo na zemljevidu. Oblikovana je kot gumb, ki ob kliku izvede to funkcionalnost.

##### Funkcionalnost
Komponenta **MoveToUserLocationButton** omogoča uporabnikom, da se premaknejo na svojo trenutno lokacijo na zemljevidu. To doseže z uporabo geolokacijske funkcionalnosti brskalnika, ki pridobi trenutne koordinate uporabnika in premakne zemljevid na to lokacijo.

##### Uporaba
Komponenta **MoveToUserLocationButton** se lahko uporabi za premikanje zemljevida na trenutno lokacijo uporabnika. To je koristno, če uporabnik želi hitro najti svojo lokacijo na zemljevidu.

#### 1.29. MyShoppingLists.js:

##### Opis
Komponenta **MyShoppingLists** v React-u omogoča uporabnikom, da pregledajo svoje nakupovalne sezname. Uporabniki lahko izberejo seznam, ki ga želijo urediti, izbrišejo seznam ali delijo seznam z drugim uporabnikom.

##### Funkcionalnost
Komponenta **MyShoppingLists** omogoča uporabnikom, da pregledajo svoje nakupovalne sezname. Uporabniki lahko izberejo seznam, ki ga želijo urediti, izbrišejo seznam ali delijo seznam z drugim uporabnikom. Sezname je mogoče deliti z drugimi uporabniki, tako da vnesete njihovo uporabniško ime.

##### Uporaba
Komponenta **MyShoppingLists** se lahko uporabi za pregledovanje, urejanje, brisanje in deljenje nakupovalnih seznamov. Po uspešnem urejanju, brisanju ali deljenju se podatki o seznamu posodobijo na strežniku.

#### 1.30. PageSizeSelector.js:

##### Opis
Komponenta **PageSizeSelector** v React-u omogoča uporabnikom, da izberejo število elementov, ki jih želijo prikazati na strani. Oblikovana je kot spustni meni, ki omogoča izbiro med različnimi možnostmi.

##### Lastnosti
- **size**: Trenutna izbrana velikost strani.
- **onSizeChange**: Funkcija, ki se pokliče, ko uporabnik spremeni izbrano velikost strani.

##### Funkcionalnost
Komponenta **PageSizeSelector** omogoča uporabnikom, da izberejo število elementov, ki jih želijo prikazati na strani. To doseže z uporabo spustnega menija, ki omogoča izbiro med različnimi možnostmi (15, 30, 45). Ko uporabnik izbere novo velikost strani, se pokliče funkcija `onSizeChange`, ki posodobi trenutno izbrano velikost strani.

##### Uporaba
Komponenta **PageSizeSelector** se lahko uporabi za nadzor nad številom elementov, ki se prikazujejo na strani. To je koristno za strani, ki prikazujejo veliko število elementov in želijo uporabnikom omogočiti, da prilagodijo število prikazanih elementov.

#### 1.31. Pagination.js:

##### Opis
Komponenta **Pagination** v React-u omogoča uporabnikom, da navigirajo med stranmi. Oblikovana je kot niz gumbov, ki omogočajo premikanje naprej in nazaj med stranmi ter neposredno skakanje na določeno stran.

##### Lastnosti
- **pageName**: Ime strani, ki se uporablja za navigacijo.
- **page**: Trenutna stran.
- **totalPages**: Skupno število strani.
- **size**: Število elementov na strani.
- **filter**: Filter, ki se uporablja za filtriranje elementov na strani.
- **onPageChange**: Funkcija, ki se pokliče, ko uporabnik spremeni stran.

##### Funkcionalnost
Komponenta **Pagination** omogoča uporabnikom, da navigirajo med stranmi. To doseže z uporabo gumbov, ki omogočajo premikanje naprej in nazaj med stranmi ter neposredno skakanje na določeno stran. Ko uporabnik izbere novo stran, se pokliče funkcija `onPageChange`, ki posodobi trenutno izbrano stran.

##### Uporaba
Komponenta **Pagination** se lahko uporabi za navigacijo med stranmi. To je koristno za strani, ki prikazujejo veliko število elementov in želijo uporabnikom omogočiti, da enostavno navigirajo med stranmi.

#### 1.32. PriceHistoryGraph.js:

##### Opis
Komponenta **PriceHistoryGraph** v React-u omogoča uporabnikom, da prikažejo zgodovino cen izbranega izdelka. Oblikovana je kot graf, ki prikazuje spremembe cen skozi čas.

##### Lastnosti
- **data**: Podatki, ki se uporabljajo za izris grafa.
- **token**: Avtentikacijski žeton, ki se uporablja za pridobivanje podatkov iz strežnika.
- **location**: Lokacija, ki se uporablja za pridobivanje podatkov o izdelku.
- **ean**: EAN koda izdelka, ki se uporablja za pridobivanje podatkov o izdelku.

##### Funkcionalnost
Komponenta **PriceHistoryGraph** omogoča uporabnikom, da prikažejo zgodovino cen izbranega izdelka. To doseže z uporabo knjižnice D3 za izris grafa in Axios za pridobivanje podatkov iz strežnika. Ko uporabnik izbere izdelek, se podatki o izdelku pridobijo iz strežnika in se uporabijo za izris grafa.

##### Uporaba
Komponenta **PriceHistoryGraph** se lahko uporabi za prikaz zgodovine cen izbranega izdelka. To je koristno za uporabnike, ki želijo spremljati spremembe cen izdelkov skozi čas.

#### 1.33. Profile.js:

##### Opis
Komponenta **Profile** v React-u omogoča uporabnikom, da pregledajo svoj profil. Oblikovana je kot stran, ki prikazuje podrobnosti o uporabnikovem profilu, kot so uporabniško ime, e-pošta in avatar.

##### Lastnosti
- **UserContext**: Kontekst, ki se uporablja za pridobivanje podatkov o trenutno prijavljenem uporabniku.
- **profile**: Stanje, ki hrani podatke o profilu uporabnika.

##### Funkcionalnost
Komponenta **Profile** omogoča uporabnikom, da pregledajo svoj profil. To doseže z uporabo konteksta `UserContext` za pridobivanje podatkov o trenutno prijavljenem uporabniku in stanja `profile` za shranjevanje teh podatkov. Ko se komponenta naloži, se izvede zahteva GET na strežnik za pridobitev podatkov o profilu uporabnika.

##### Uporaba
Komponenta **Profile** se lahko uporabi za prikaz podrobnosti o profilu uporabnika. To je koristno za uporabnike, ki želijo pregledati svoje podatke ali posodobiti svoj profil.

#### 1.34. Register.js:

##### Opis
Komponenta **Register** v React-u omogoča uporabnikom, da se registrirajo v aplikacijo. Oblikovana je kot obrazec, ki zbira podrobnosti o uporabniku, kot so uporabniško ime, e-pošta in geslo.

##### Polja Obrazca
- **Email**: E-poštni naslov uporabnika.
- **Username**: Uporabniško ime uporabnika.
- **Password**: Geslo uporabnika.
- **Image**: Slika uporabnika.

##### Oddaja Obrazca
Ko uporabnik izpolni in pošlje obrazec:
- Podatki o novem uporabniku se pošljejo na strežnik preko HTTP zahteve POST.
- Ob uspešni registraciji se uporabnik preusmeri na domačo stran.
- Če registracija ni uspešna, se obrazec ponastavi in prikaže se napaka.

##### Dodatne Funkcionalnosti
- **CAPTCHA**: Za preverjanje, ali je uporabnik človek, se uporablja Google reCAPTCHA.

#### 1.35. SellerSelector.js:

##### Opis
Komponenta **SellerSelector** v React-u omogoča uporabnikom, da izberejo prodajalce za filtriranje elementov. Oblikovana je kot niz potrditvenih polj, ki omogočajo izbiro več prodajalcev.

##### Lastnosti
- **page**: Trenutna stran.
- **pageName**: Ime strani, ki se uporablja za navigacijo.
- **sellers**: Seznam vseh prodajalcev.
- **selectedSellers**: Seznam trenutno izbranih prodajalcev.
- **setSelectedSellers**: Funkcija, ki posodobi seznam izbranih prodajalcev.
- **size**: Število elementov na strani.
- **filter**: Filter, ki se uporablja za filtriranje elementov na strani.
- **setFilter**: Funkcija, ki posodobi filter.

##### Funkcionalnost
Komponenta **SellerSelector** omogoča uporabnikom, da izberejo prodajalce za filtriranje elementov. To doseže z uporabo potrditvenih polj, ki omogočajo izbiro več prodajalcev. Ko uporabnik izbere ali odstrani prodajalca, se posodobi seznam `selectedSellers` in filter.

##### Uporaba
Komponenta **SellerSelector** se lahko uporabi za filtriranje elementov na podlagi izbranih prodajalcev. To je koristno za strani, ki prikazujejo elemente različnih prodajalcev in želijo uporabnikom omogočiti, da prilagodijo prikazane elemente.

#### 1.36. UserStats.js:

##### Opis
Komponenta **UserStats** v React-u omogoča uporabnikom, da prikažejo statistiko obiskanih trgovin. Oblikovana je kot graf, ki prikazuje obiskane trgovine uporabnika.

##### Lastnosti
- **token**: Avtentikacijski žeton, ki se uporablja za pridobivanje podatkov iz strežnika.
- **ref**: Referenca na DOM element, ki se uporablja za prikaz grafa.

##### Funkcionalnost
Komponenta **UserStats** omogoča uporabnikom, da prikažejo statistiko obiskanih trgovin. To doseže z uporabo knjižnice D3 za izris grafa in Fetch API za pridobivanje podatkov iz strežnika. Ko se komponenta naloži, se izvede zahteva GET na strežnik za pridobitev podatkov o obiskanih trgovinah uporabnika.

##### Uporaba
Komponenta **UserStats** se lahko uporabi za prikaz statistike obiskanih trgovin uporabnika. To je koristno za uporabnike, ki želijo spremljati svoje obiske trgovin.

#### 1.37. App.js:

##### Opis
Komponenta **App** v React-u je glavna komponenta, ki upravlja z usmerjanjem in kontekstom uporabnika v aplikaciji. Oblikovana je kot usmerjevalnik, ki določa, katera komponenta se prikaže glede na trenutno pot v brskalniku.

##### Kontekst
- **UserContext**: Kontekst, ki se uporablja za shranjevanje in posodabljanje podatkov o trenutno prijavljenem uporabniku.
- **JwtTokenContext**: Kontekst, ki se uporablja za shranjevanje in posodabljanje JWT žetona za avtentikacijo.
- **AdminContext**: Kontekst, ki se uporablja za shranjevanje in posodabljanje stanja, ali je trenutni uporabnik administrator.

##### Usmerjanje
Komponenta **App** uporablja knjižnico `react-router-dom` za usmerjanje med različnimi komponentami v aplikaciji. Vsaka pot je povezana z določeno komponento, ki se prikaže, ko je pot v brskalniku enaka tej poti.

##### Uporaba
Komponenta **App** je glavna komponenta, ki se uporablja za zagon aplikacije. Vse ostale komponente so otroške komponente te komponente. Poleg tega komponenta **App** upravlja s kontekstom uporabnika, kar omogoča dostop do podatkov o uporabniku v vseh komponentah aplikacije.

#### 1.38. index.css:

##### Opis
Datoteka **index.css** vsebuje globalne stile za celotno aplikacijo. Stili, definirani v tej datoteki, se uporabljajo po vsej aplikaciji, kar omogoča enotno oblikovanje in izgled.

##### Glavne Stilske Definicije
- **body**: Določa osnovne stile za telo dokumenta, vključno s pisavo, obrobo in gladenjem pisave.
- **code**: Določa stile za prikazovanje kode.
- **img**: Določa stile za slike.
- **.card**: Določa stile za kartice.
- **...**

##### Uporaba
Stili v datoteki `index.css` se uporabljajo po vsej aplikaciji za zagotavljanje enotnega oblikovanja in izgleda. Če želite spremeniti globalne stile, lahko to storite v tej datoteki.

### 2. Zaledni del

#### 2.1 Modeli

1. **User Model**
   - Predstavlja uporabnika v aplikaciji. Vsebuje podatke, kot so uporabniško ime, geslo (ki je šifrirano z bcrypt), e-pošta, slika profila in popustne kartice. Vključuje metodo za avtentikacijo uporabnika.

2. **Shopping List Model**
   - Predstavlja seznam nakupov. Vsebuje podatke, kot so ime, ustvaril, deljeno z, EAN kode, datum ustvarjanja in datum spremembe.

3. **Seller Model**
   - Predstavlja prodajalca. Vsebuje podatke, kot so ime, telefonska številka, e-pošta, poslovalnice in izdelki.

4. **Item Model**
   - Predstavlja izdelek. Vsebuje podatke, kot so ime, kategorija, EAN, slika, cena, cena na enoto, enota, masa, znamka, na zalogi, prodajalec, popusti in zgodovina cen.

5. **Discount Item Model**
   - Predstavlja izdelek s popustom. Vsebuje podatke, kot so ime popusta, EAN, cena, znižana cena, velikost popusta, veljaven od, veljaven do, popustna kartica, prodajalec in izdelek.

6. **Discount Card Model**
   - Predstavlja popustno kartico. Vsebuje podatke, kot so ime, ima številko, prodajalec, uporabnik in številka kartice.

7. **Custom Item Model**
   - Predstavlja prilagojen izdelek. Vsebuje podatke, kot so ime, opis, znamka in prodajalec.

8. **Branch Office Model**
   - Predstavlja poslovalnico. Vsebuje podatke, kot so ime, lokacija, telefonska številka, zaprti datumi, delovni čas, prodajalec in naslov.

#### 2.2 Routes

1. **Branch Office Routes**
   - Omogoča CRUD operacije za poslovalnice.
   - Vključuje poti za pridobivanje seznamov poslovalnic, pridobivanje poslovalnic znotraj določenega radija in ustvarjanje poslovalnic iz namizne aplikacije.

2. **Custom Item Routes**
   - Omogoča CRUD operacije za prilagojene izdelke.

3. **Discount Card Routes**
   - Omogoča CRUD operacije za popustne kartice.
   - Vključuje pot za prikaz popustnih kartic uporabnika.

4. **Item Routes**
   - Omogoča CRUD operacije za izdelke.
   - Vključuje poti za pridobivanje seznamov izdelkov, iskanje unikatnih izdelkov, iskanje izdelkov po EAN kodi, iskanje izdelkov po EAN kodi in prodajalcu, pridobivanje vseh izdelkov z določeno EAN kodo, izračun skupne cene, iskanje najcenejše cene, ustvarjanje izdelkov iz namizne aplikacije in posodabljanje izdelkov po ID-ju.

5. **Item Discount Routes**
   - Omogoča CRUD operacije za popuste na izdelke.

6. **Seller Routes**
   - Omogoča CRUD operacije za prodajalce.

7. **Shopping List Routes**
   - Omogoča CRUD operacije za sezname nakupov.
   - Vključuje poti za pridobivanje seznamov nakupov uporabnika, prikaz grafikona prodajalcev, deljenje seznamov z drugimi uporabniki in odstranjevanje izdelkov iz seznamov.

8. **User Routes**
   - Omogoča CRUD operacije za uporabnike.
   - Vključuje poti za prikaz profila uporabnika, odjavo, prijavo, prijavo kot administrator in ustvarjanje uporabnikov iz namizne aplikacije.

Vsaka pot uporablja JWT žeton za preverjanje avtentikacije in avtorizacije.


#### 2.3 Controllers

1. itemController
   - **list**
     - Poišče in vrne vse izdelke.
   
   - **paged**
     - Poišče in vrne izdelke na podlagi strani in velikosti strani.
   
   - **show**
     - Poišče in vrne izdelek na podlagi ID-ja.
   
   - **create**
     - Ustvari nov izdelek.
   
   - **update**
     - Posodobi obstoječ izdelek.
   
   - **remove**
     - Izbriše izdelek na podlagi ID-ja.
   
   - **getAllWithEan**
     - Poišče in vrne vse izdelke z določenim EAN.
   
   - **findUnique**
     - Poišče in vrne edinstvene izdelke na podlagi imena izdelka.
   
   - **findByEan**
     - Poišče in vrne izdelek na podlagi EAN.
   
   - **findByEanAndSeller**
     - Poišče in vrne izdelek na podlagi EAN in prodajalca.
   
   - **calculateTotalPrice**
     - Izračuna skupno ceno za seznam izdelkov.
   
   - **findCheapestPrice**
     - Poišče in vrne najcenejšo ceno za seznam izdelkov.
   
   - **createOrUpdateItems**
     - Ustvari ali posodobi izdelke.
   
   - **mercatorDemo**
     - Izvede demo za Mercator.
   
   - **updateById**
     - Posodobi izdelek na podlagi ID-ja.
   
   - **createFromDesktopApp**
     - Ustvari izdelek iz namizne aplikacije.

2. itemDiscountController
   - **list**
     - Poišče in vrne vse popuste za izdelke.
   
   - **show**
     - Poišče in vrne popust za izdelek na podlagi ID-ja.
   
   - **create**
     - Ustvari nov popust za izdelek.
   
   - **update**
     - Posodobi obstoječ popust za izdelek.
   
   - **remove**
     - Izbriše popust za izdelek na podlagi ID-ja.

3. sellerController
   - **list**
     - Poišče in vrne vse prodajalce.
   
   - **show**
     - Poišče in vrne prodajalca na podlagi ID-ja.
   
   - **create**
     - Ustvari novega prodajalca.
   
   - **update**
     - Posodobi obstoječega prodajalca.
   
   - **remove**
     - Izbriše prodajalca na podlagi ID-ja.

4. shoppingListController
   - **list**
     - Poišče in vrne vse nakupovalne sezname.
   
   - **show**
     - Poišče in vrne nakupovalni seznam na podlagi ID-ja.
   
   - **create**
     - Ustvari nov nakupovalni seznam.
   
   - **update**
     - Posodobi obstoječ nakupovalni seznam.
   
   - **remove**
     - Izbriše nakupovalni seznam na podlagi ID-ja.
   
   - **myLists**
     - Poišče in vrne vse nakupovalne sezname trenutno prijavljenega uporabnika.
   
   - **removeItems**
     - Odstrani izdelke iz nakupovalnega seznama.
   
   - **sellerChart**
     - Poišče in vrne graf prodajalcev za trenutno prijavljenega uporabnika.
   
   - **addSharedUser**
     - Doda skupnega uporabnika nakupovalnemu seznamu.

5. branchOfficeController
   - **list**
     - Poišče in vrne vse poslovalnice.
   
   - **paged**
     - Poišče in vrne poslovalnice na podlagi strani in velikosti strani.
   
   - **mapList**
     - Poišče in vrne vse poslovalnice.
   
   - **show**
     - Poišče in vrne poslovalnico na podlagi ID-ja.
   
   - **create**
     - Ustvari novo poslovalnico.
   
   - **update**
     - Posodobi obstoječo poslovalnico.
   
   - **getOfficesWithinRadius**
     - Poišče in vrne poslovalnice znotraj določenega radija.
   
   - **remove**
     - Izbriše poslovalnico na podlagi ID-ja.
   
   - **createFromDesktopApp**
     - Ustvari poslovalnico iz namizne aplikacije.

6. customItemController
   - **list**
     - Poišče in vrne vse prilagojene izdelke.
   
   - **show**
     - Poišče in vrne prilagojen izdelek na podlagi ID-ja.
   
   - **create**
     - Ustvari nov prilagojen izdelek.
   
   - **update**
     - Posodobi obstoječ prilagojen izdelek.
   
   - **remove**
     - Izbriše prilagojen izdelek na podlagi ID-ja.

7. discountCardController
   - **list**
     - Poišče in vrne vse popustne kartice.
   
   - **show**
     - Poišče in vrne popustno kartico na podlagi ID-ja.
   
   - **create**
     - Ustvari novo popustno kartico.
   
   - **update**
     - Posodobi obstoječo popustno kartico.
   
   - **remove**
     - Izbriše popustno kartico na podlagi ID-ja.
   
   - **showUserCards**
     - Poišče in vrne vse popustne kartice, ki pripadajo trenutno prijavljenemu uporabniku.

8. userController

   - **list**
     - Poišče in vrne vse uporabnike.

   - **show**
     - Poišče in vrne uporabnika na podlagi ID-ja.

   - **create**
     - Ustvari novega uporabnika. Uporablja Google reCAPTCHA za preverjanje.

   - **update**
     - Posodobi obstoječega uporabnika.

   - **remove**
     - Izbriše uporabnika na podlagi ID-ja. Prav tako izbriše vse popustne kartice, ki so povezane z uporabnikom.

   - **login**
     - Prijava uporabnika. Uporablja JWT token za avtentikacijo.

   - **adminLogin**
     - Prijava administratorja. Uporablja JWT token za avtentikacijo.

   - **profile**
     - Poišče in vrne profil trenutno prijavljenega uporabnika.

   - **logout**
     - Odjavi trenutno prijavljenega uporabnika.

   - **createFromDesktopApp**
     - Ustvari novega uporabnika iz namizne aplikacije.

# Ključni nameni uporabe

Po obisku spletne strani in registracijo vanjo ima uporabnik na vrhu vrstico z vsemi moznimi fukncionalnostmi aplikacije.
 
![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/ae7322c3-fe40-4cd4-8156-5a7e2704a3e3)

Najpogostejši načini uporabe naše aplikacije

1. #### Pregled poslovalnic trgovin na zemljevidu
Pod zavihkom Map ima uporabnik pregled poslovalnic trgovin, v Sloveniji. Na desni strani je majhen meni, kjer lahko sortiras po željenih rezultatih torej lahko si izberes katere prodajalce želiš videti in če želiš da ti mapa prikaže samo odprte poslovalnice.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/2103eeaa-065d-4ec4-8d61-f6cf57949d20)

2. #### Dodajanje prodajalca
Pod zavihkom Seller je uporabiku z pravicami omogočeno dodajanje novih prodajalcel na primer če bi želeli didati Lidel bi napisali v polje za ime Lidel potem pa se telefonsko stevilko in email prodajalca ta dva sta opcijska in nista nujna za ustvarjanje objekta. Prav tako lahko spodaj med ze narejenimi prodajalci katerega izbriše ali spremeni. To je dovoljeno samo adminu oziroma uporabniku, ki ima te pravice.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/f5cf65e5-0b86-44d8-8217-43a08ec3a2be)

3. #### Dodajanje poslovalnice za prodajalca
Pod zavihkom Branch Office lahko admin oziroma uporabnik z pravicami dodaja nove poslovalnice, to naredi tako da izpolni podan form in stisne gumb Save Branch Office. Ima možnost tudi brisanja in spreminjanja že naretih poslovalnic.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/517b1688-b194-4835-957a-de929df7be1a)

4. #### Dodajanje izdelka
Uporabnik z pravicami oziroma admin ima tudi možnost dodajanja izdelka v podatkovno bazo to stori tako da gre na zavihek Item, kjer izpolni form za izdelek in klikne gumb Save Item

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/0cfe4e95-2b1a-49cd-9b15-eda6a223247f)

Prav tako je posebej še en zavihek Discount Item, kjer lahko dodaja izdelek z popustom, postopek je enak kot pri navadnem izdelku vendar še more uporabik, torej admin dodati velikost popusta.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/b51badcd-edc2-4123-98bc-c03369c0c794)


5. #### Dodajanje kartice za popuste
Vsak uporabnik, ki ima kartico za trgovino lahko na spletni strani to kartico doda, da se mu bodo pri računanju končne cene nakupa upoštevali popusti.
To stori tako da vpiše ime kartice (kako jo hoče imeti poimenovano), nato označi če kartica ima številko, in na koncu med prodajalci, ki so v aplikaciji izbere tistega kateremu kartica pripada.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/a3e0d1c2-d9d3-4441-bd49-c4e9e1f2ce29)

6. #### Ustvarjanje novega nakupovalnega listka in deljenje listka z drugimi uporabniki.
Na zavihku Create List uporabnik ustvari nov nakupovalni listek, temu izbere ime in klike gumb Add.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/46bbee4a-6146-4f68-8c27-73889c35123f)

Na zavihku My Lists ima uporabnik pregled nad vsemi nakupovalnimi listki, če je uporabnik bil tisti, ki je listek ustvaril ima možnost da ga tudi zbriše in da doda uporabnike z katerimi želi listek deliti, to stori tako da v polje napiše ime uporabnika in klikne gumb Deli.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/c49a206a-c605-4ec1-9f99-ffc61c16d326)

7. #### Dodajanje Izdelkov na nakupovalni listek
Najprej mora uporabnik med njegovimi listki izbrati enega na katerega želi dodati nov izedel, to stori tako da stisne na ime listka. Nakupovalni listki so na zavihku My Lists, ki je opisan v 6. točki. Potem uporabnik v poizvedbeno polje mapiše ime izdelka, ki si ga želi najti in med vrnjenemi rezultati izbere tistega, ki si ga želi.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/1a5ff46c-ec33-474c-a607-fcdbc2a7f2fc)

Potem, ko je izdelek dodan se prikaže spodaj na listi. Uporabnik lahko izbere količino za izdelek, koliko jih želi kupiti. Potem klikne gumb Save in njegove spremembe se bojo zabeležile in shranile v podatkovno bazo.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/b126e146-27e1-4e4e-98f2-ae824338d60c)

Ko uporabnik želi nakup izvest, klikne gumb Cheapest Store in aplikaciju mu bo spodaj vrnila vse trgovine z izbranimi izdelki, če jih te vsebujejo.
Zraven bo pri vsaki trgovini napisana cena nakupa na podlagi katere se uporabnik odloči, kam bo šel nakup izvest.

![image](https://github.com/UberCode-ProjektniPraktikum/Wiki/assets/148061777/7d1aa60e-3391-4efa-975c-7a7380d63569)