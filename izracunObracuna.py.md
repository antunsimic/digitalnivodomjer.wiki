### Dokumentacija za program za obračun potrošnje vode

#### Zadužena osoba
@KarloPaic

#### Opis programa
Program automatski obračunava potrošnju vode po korisniku za sve njegove vodomjere koristeći podatke iz baze `vodomjeri.db`. Koristi SQLite za upravljanje podacima i pripremu izvještaja o potrošnji po zadnjem dostupnom razdoblju.

#### Funkcionalnosti programa
- Izračunava ukupnu potrošnju vode po korisniku.
- Upisuje izračunate podatke u tablicu `Obracun`.
- Kada podaci za neki vodomjer nisu dostupni, program koristi prosjek potrošnje iz prethodnih šest mjeseci.
- Program koristi posljednje dostupne podatke o potrošnji za obračun.

#### Detalji implementacije
- **Uvoz potrebnih biblioteka**: `sqlite3` za rad s bazom podataka i `datetime` za obradu datuma.
- **Definiranje funkcije `upisUTablicu`**: Funkcija za upis podataka u tablicu `Obracun`. Provjerava postojanje podataka prije upisa kako bi se izbjegli duplikati.
- **Dohvat korisnika i vodomjera**: Program dohvaća sve korisnike i njihove vodomjere iz tablice `Ocitanje` te izračunava potrošnju.
- **Provjera i izračun prosjeka**: Ako podaci za potrošnju nisu dostupni, izračunava se prosjek iz prethodnih mjeseci.

Program je izrađen kako bi automatizirao proces izrade izvještaja o potrošnji vode, smanjio ručni rad i povećao preciznost obračuna.