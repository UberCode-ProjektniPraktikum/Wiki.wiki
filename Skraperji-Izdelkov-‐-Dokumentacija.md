# Scraperji izdekov

## Tuš scraper izdelkov

### Opis

V tem repozitoriju se nahaja scraper, ki iz spletne strani Tuša pridobi podatke o izdelkih. Sestavljen je iz dveh delov. Prvi del je v `ScraperFunctions.js` in vsebuje funkcije, ki so potrebne za delovanje programa v `Scraper.js`. Med izvajanjem se podatki izdelkov sproti shranjujejo v mapo `ScrapedItems` v datoteke `ean.json`. V primeru napake se te shranijo v datoteko `error.log`.

### Navodila za uporabo

1. Prenesite repozitorij
2. V terminalu poženite ukaz `npm install`
3. Počakajte, da se namestijo vse potrebne knjižnice
4. Poženite ukaz `node Scraper.js`
5. Počakajte, da se program izvede
6. Rezultati bodo shranjeni v mapo ScrapedItems v datoteke `ean.json`
7. V primeru napake se bodo podatki shranili v datoteko `error.log`

### funkcije v `ScraperFunctions.js`

#### funkcije za pridobivanje podatkov in shranjevanje podatkov

`getSitesFromSiteMap(siteMapUrl)` - vrne seznam vseh povezav do izdelkov na strani

`scrapeAllItems(urls)` - sprejme seznam povezav do izdelkov in skrapa vse podatke o izdelkih, ter jih shrani v datoteke

`writeItemToFile(item)` - sprejme podatke o izdelku in jih shrani v datoteko v obliki JSON

`writeDiscountedItemToFile(discountedItem)` - sprejme podatke o izdelku in jih shrani v datoteko v obliki JSON v direktorij `ScrapedItemDiscounts` v obliki discount-ean.json

`getValidTo()` - vrne datum, do katerega so znižani izdelki za vse možne kategorije znižanj

`scrapeItemDiscounts(url)` - skrapa vse znižane izdelke in jih shrani v datoteke

`scrapeAllItemsDiscounts(urls)` - sprejme seznam povezav do znižanih izdelkov in skrapa vse podatke o znižanih izdelkih, ter jih shrani v datoteke

`formatItemData(item)` - sprejme surove podatke o izdelku in jih oblikuje v obliko, ki jo želimo shraniti

`combineAllItems()` - združi vse podatke o izdelkih z 13 mestno ean kodo v eno datoteko `allTusItems.json`

`combineAllDiscountedItems()` - združi vse podatke o znižanih izdelkih z 13 mestno ean kodo v eno datoteko `allTusDiscountedItems.json`

`sendItemsToServer()` - pošlje podatke o izdelkih na strežnik

`sendDiscountsToServer()` - pošlje podatke o znižanih izdelkih na strežnik

#### funkcije s katerimi preverimo napake in, če je potrebno katere izdelke ponovno scrapniti
`getSiteMapIds(siteMapUrl)` - vrne seznam vseh id-jev izdelkov na strani

`getAllIdsFromJsonFiles(directory)` - vrne seznam vseh id-jev izdelkov, ki so bili že shranjeni v datoteke

`getIdsFromErrorLog(FilePath)` - vrne seznam vseh id-jev izdelkov pri katerih je prišlo do napake

## Mercator scraper izdelkov

### Opis

V tem repozitoriju se nahaja scraper, ki iz spletne strani Mercatorja pridobi podatke o izdelkih. Sestavljen je iz dveh delov. Prvi del je v `ScraperFunctions.js` in vsebuje funkcije, ki so potrebne za delovanje programa v `Scraper.js`. Med izvajanjem se podatki izdelkov sproti shranjujejo v mapo `ScrapedItems` v datoteke `ean.json`. V primeru napake se te shranijo v datoteko `error.log`.

### Navodila za uporabo

1. Prenesite repozitorij
2. V terminalu poženite ukaz `npm install`
3. Počakajte, da se namestijo vse potrebne knjižnice
4. Poženite ukaz `node Scraper.js`
5. Počakajte, da se program izvede
6. Rezultati bodo shranjeni v direktorij ScrapedItems v datoteke `ean.json`
7. V primeru napake se bodo podatki shranili v direktorij EanError v datoteko `error.log`

### funkcije v `ScraperFunctions.js`

#### funkcije za pridobivanje podatkov in shranjevanje podatkov

`sendEanRequest(itemCode)` - pošlje zahtevo za podatke o izdelku na podlagi notranje kode ter vrne informacije o izdelku in njegovo ean kodo v obliki JSON objekta

`saveEanRequestToFile(itemCode)` - prejete podatke o izdelku shrani v datoteko v obliki JSON

`getNumberOfSitesFromMercator()` - funkcija preveri koliko strani z izdelki ima Mercator in vrne število strani

`scrapeAllMercatorItemLinks()` - funkcija pridobi vse povezave do izdelkov na Mercatorjevi spletni strani in jih shrani v direktorij ItemLinks v datoteko `itemLinks.txt` v primeru napake se podatki shranijo v ItemLinks v datoteko `error.log`

`scrapeAllSkuItems(itemLinks)` - funkcija pridobi vse notranje kode izdelkov iz povezav, ter ime izdelka, znamko, sku, pakiranje, cena na enoto, popuste, opise popustov

`scrapeAllEans()` - funkcija, ki pridobi vse ean kode izdelkov iz notranjih kod

`mergeEanWithSku(itemCode)` - funkcija, ki združi podatke o izdelkih na podlagi notranje kode in ean kode ter jih shrani v datoteko

`reformatEanData(dataString)` - funkcija prejme podatke o izdelku v obliki stringa in formatira podatke o izdelku in popustom v obliko JSON objekta

`combineAllItems()` - funkcija, ki združi vse podatke o izdelkih v eno datoteko `allMercatorItems.json`

`combineAllDiscounts()` - funkcija, ki združi vse podatke o popustih na izdelkih v eno datoteko `allMercatorDiscounts.json`

`sendItemsToServer()` - pošlje podatke o izdelkih na strežnik

`sendDiscountsToServer()` - pošlje podatke o znižanih izdelkih na strežnik

## Jager scraper izdelkov

### Opis

V tem repozitoriju se nahaja scraper, ki iz spletne strani Jager pridobi podatke o izdelkih. Sestavljen je iz dveh delov. Prvi del je v `ScraperFunctions.js` in vsebuje funkcije, ki so potrebne za delovanje programa v `Scraper.js`. Med izvajanjem se podatki izdelkov sproti shranjujejo v mapo `ScrapedItems` v datoteke `ean.json`. V primeru napake se te shranijo v datoteko `error.log`.

### Navodila za uporabo

1. Prenesite repozitorij
2. V terminalu poženite ukaz `npm install`
3. Počakajte, da se namestijo vse potrebne knjižnice
4. Poženite ukaz `node Scraper.js`
5. Počakajte, da se program izvede
6. Rezultati bodo shranjeni v mapo ScrapedItems v datoteke `ean.json`
7. V primeru napake se bodo podatki shranili v datoteko `error.log`

### funkcije v `ScraperFunctions.js`

#### funkcije za pridobivanje podatkov in shranjevanje podatkov

`getSitesFromSiteMap(siteMapUrl)` - vrne seznam vseh povezav do podstrani trgovine Jager

`getAllItemLinks(urls)` - sprejme seznam povezav do podstrani in vrne seznam vseh povezav do izdelkov

`scrapeAllItems(itemLinks)` - sprejme seznam povezav do izdelkov in skrapa vse podatke o izdelkih, ter jih shrani v datoteke

`writeItemToFile(itemData)` - sprejme podatke o izdelku in jih shrani v datoteko v obliki JSON

`reformatItemData(itemData)` - sprejme podatke o izdelku in jih preoblikuje v obliko, ki jo lahko uporabimo za shranjevanje v datoteko

`reformatItemDiscountData(itemData)` - sprejme podatke o izdelku in jih preoblikuje v obliko, ki jo lahko uporabimo za shranjevanje v datoteko

`combineAllItems()` - združi vse podatke o izdelkih z 13 mestno ean kodo v eno datoteko `allJagerItems.json`

`combineAllDiscountedItems()` - združi vse podatke o znižanih izdelkih z 13 mestno ean kodo v eno datoteko `allTusDiscountedItems.json`

`sendItemsToServer()` - pošlje podatke o izdelkih na strežnik