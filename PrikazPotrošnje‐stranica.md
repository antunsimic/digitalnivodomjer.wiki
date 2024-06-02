### Stranica za prikaz linijskog grafa potrošnje

### Zadužene osobe
@dutmar i @KarloPaic

#### Opis rada stranice:
Na stranici se nalazi izbornik s dropdown odabirom adrese, korisnika i godine. Ispod toga je područje linijskog grafa. Ako je uploadana baza podataka, po odabiru i submitu vrijednosti u izborniku če se iscrtati graf godišnje potrošnje korisnika na toj adresi.

#### Funkcionalnosti stranice
- odabir adrese i na temelju nje korisnika, godine
- prikaz linijskog grafa potrošnje korisnika u navedenoj godini
- mogućnost hoveranja preko točaka grafa za precizniji prikaz informacija

#### Glavni elementi
- **`app.py` rute**: `/get_zgrade` sa `get_zgrade()`, `/get_korisnici` sa `get_korisnici()`, `/get_godine` sa `get_godine()` i `/potrosnja` sa `get_consumption()`
- **`godišnjaPotrošnjaFunct.py`** datoteke u kojoj se nalazi poslovna logika odnosno funcije koje se pozivaju rutama
- **`LineChart.js`** react componenta koja sadrži frontend i funkcionalnosti interakcije sa backendom
- **`Graph.js`** react komponenta koja sadrži sam graf prikazan u `LineChart.js`, izrađen korištenjem `ChartJs` knjižnice
#### godisnjaPotrosnjaFunct.py:
. **Potrebne knjižnice**`iz `flask` uvoze se `request` za dohvat argumenata pretraga baze podataka, `jsonify` za vraćanje vrijednosti u JSON obliku i `session` za pristup putanji baze podataka te `sqlite3` za povezivanje na i pretrage baze podataka 
- **Povezivanje na bazu**: `connect_to_db()` koji koristi session za pronalazak putanje gdje je baza spremljena
- **Oblikovanje datuma**: `format_date()`
- **Dohvat zgrada**: `get_zgrade()` koji vraća sve `ID_zgrada`, `Ulica_kbr`, `Mjesto` iz `Zgrada` tablice baze podataka i vraćajunje u JSON obliku
- **Dohvat korisnika**: `get_korisnici()`koji na temelju zgrade vraća `ID_korisnik`, `Ime`, `Prezime` iz `Korisnik` tablice
- **Dohvat godina**: `get_godine()` koji vraća subrsring godine iz svih `Razdoblje_obracun` vrijednosti iz `Obracun` tablice
- **Vraćanje potrošnja u godini**: `get_consumption()` na temelju odabranih korisnika i godine vraća potrošnje po mjesecu u godini te datume obraćuna formatirane u `format_date`
#### LineChart.js
- **Dohvata zgrada i godina**: `fetchData` konstanta unutar `useEffect`za dohvat ruta i smještanje povratnih vrijednosti u izbornik po pristupu stranici
- **Dohvat korisnika**: `handleBuildingChange` konstanta za dohvat liste korisnika nakon što se izabere zgrada te smještanje u izbornik
- **Submitanje i vrijednosti za graf**: `handleSubmit` konstanta šalje vrijednosti u izborniku `/potrosnja` ruti koja tada vraća vrijednosti za graf
- **Potrebne HTML komponente**: izbornik sa odabirmo zgrade, korisnika i godine, submit gumb
- **Uvoz grafa** sa dobivenim podatcima iz `Graph.js`