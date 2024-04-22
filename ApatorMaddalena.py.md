Dokumentacija za Python program za unos podataka očitanja vodomjera:

#### Zadužena osoba
@fmartinkovic

### Opis programa
Program je dizajniran za čitanje i obradu podataka iz .txt i .xlsx/.xls datoteka koje sadrže informacije o očitanjima vodomjera za različite zgrade. Podaci se zatim pohranjuju u SQLite bazu podataka `vodomjeri.db`. Program obrađuje podatke iz dvije vrste uređaja: Apator Metra i Maddalena.

### Struktura koda
Program se sastoji od tri glavne komponente:
1. **Definicija klasa**: Definirane su klase `RFU30` i `Maddalena` za pohranu podataka očitanih s uređaja.
2. **Obrada Apator datoteka**: Čita .txt datoteke, izvlači podatke, i pohranjuje ih u bazu podataka.
3. **Obrada Maddalena datoteka**: Čita .xlsx/.xls datoteke, obrađuje podatke, izračunava potrošnju prethodnog mjeseca i pohranjuje ih u bazu.

### Funkcionalnosti
- **Čitanje podataka**: Program čita podatke iz datoteka specificiranih formata i izvlači potrebne informacije.
- **Izračun potrošnje**: Za Maddalena uređaje izračunava se potrošnja vode na temelju trenutnog i prethodnog stanja.
- **Pohrana u bazu**: Svi izračunati i obrađeni podaci pohranjuju se u tablicu `Ocitanje` u SQLite bazi podataka.

### Detalji implementacije
- **Klase**:
  - `RFU30`: Sadrži podatke poput serijskog broja, datuma mjerenja, potrošnje i sl.
  - `Maddalena`: Slično kao RFU30, ali specifično za Maddalena uređaje, uključujući izračun potrošnje.
- **Obrada datoteka**:
  - Apator datoteke (.txt): Podaci se čitaju linija po linija, obrađuju i pohranjuju.
  - Maddalena datoteke (.xlsx/.xls): Podaci se učitavaju pomoću Pandas biblioteke, obrađuju i pohranjuju.
- **Baza podataka**:
  - Povezivanje s bazom podataka se vrši putem SQLite3 biblioteke.
  - Podaci se unose koristeći SQL upite unutar Python skripte.

