# Analiza prodaje Northwind 2013–2022

Analiza prodaje in trgov na bazi Northwind z uporabo SQL, Pythona, Excela in Power BI: kako se je gibala prodaja ter kateri trgi, kategorije in stranke prinesejo največ.

## Podatki

Uporabil sem bazo Northwind, ki je prosto dostopna na spletu in je namenjena učenju analitike. Naročila v njej so generirana, zato ugotovitve ne opisujejo resničnega podjetja. Podatki vsebujejo naročila z datumom, stranko, državo, zaposlenim, dobaviteljem, kategorijo, izdelkom, dostavljavcem, ceno, količino, popustom in prihodkom. Pri analizi prihodkov leti 2012 in 2023 nista vključeni, ker sta nepopolni.

## Orodja

- **SQL (SQLite):** poizvedbe in priprava podatkov
- **Python (pandas, NumPy):** obdelava podatkov, analiza in izvoz v CSV
- **Excel:** povzetki po letih, državah, kategorijah in mesecih
- **Power BI:** interaktivni pregled kupcev in kategorij izdelkov

## Ključne ugotovitve

- Skupni prihodek je 396,5 mio USD iz 14.496 naročil.
- Letni prihodek je stabilen (38,3–41,4 mio USD).
- ZDA, Nemčija, Francija in Brazilija prinesejo skoraj polovico prihodka.
- Najmočnejša kategorija je Beverages (20,57 %), najšibkejša Grains/Cereals (6,36 %).
- Deset največjih strank prinese 13,55 % prihodka.
- Z zamudo je bilo odpremljenih 22 % naročil, pri roku do 7 dni pa 62 %.

## Dashboard

### Analiza kupcev
![Analiza kupcev](slike/pbi_kupci.png)

### Analiza kategorij izdelkov
![Analiza kategorij izdelkov](slike/pbi_kategorije.png)
