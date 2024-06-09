### Direktorij za svakog korisnika

### Zadužena osoba
 @KarloPaic

#### Opis funkcionalnosti:
Pri loginu korisnika dodijeljuje se id po kojem se kreira direktorij. U direktoriju se dodaju izvjestaji/vodovodi, izvjestaji/zgrade, uploads te datoteke po uploadu baze podataka. Uglavnom, baza podataka, izvodi i izvjestaji s kojima će radit pojedini korisnik se smještaju u zaseban folder na način da neće smetati ili biti dostupan ostalim korisnicima. Kako se omogućuje pristupanjem putanji direktorija preko sessiona. Direktorij se po log out-u briše.
#### Funkcionalnosti
- zaseban direktorij za rad po korisniku
- zasebne baze podataka, izvještaju i izvodi po korisnik
- razdvojenost rada različitih korisnika
- pružanje potrebnih putanja za pristup dakotekama u korisnikovom direktoriju


#### Glavni elementi 
- **`app.py` rute**: `/login` i `/logout` u kojima se poziva `prepare_user_directory()` za kreiranje i `delete_user_dir()` za brisanje direktorija
- **`userDirManagement.py`** datoteka u kojoj se nalazi kod za upravljanje direktorijim
- **`connectToDb.py`** datoteka sa `connect_to_db()` za pojednostavljivanje povezivanje na bazu podataka

#### userDirManagement.py
##### **`prepare_user_directory()`**
1. Otvara se `session['user_id']` sa random ID-jem uz pomocu `uuid4` iz `uuid` knjižnice
2. Koristeći taj session formira se putanja i kreira direktorij sa nazivom po ID-ju
3. Kreiraju se direktoriji za izvode (uploads), izvještaje zgrada i vodovoda 
4. Kreira se envs.py sa informacijama o korisniku - **Vjerojatno nije potrebno**
##### **`delete_user_dir()`**
- Pri logoutu, ako postoji sesija `user_id` briše se direktorij korisnika koji napušta stranicu
##### **`Funkcije za dohvaćanje putanja`**
- **`get_user_dir_path()`**: vračanje putanje do korisničkog direktorija
- **`get_user_izvjestaji_zgrade_path()`**: vračanje putanje do direktorija izvještaja za zagrade
- **`get_user_izvjestaji_vodovod_path()`**: vračanje putanje do direktorija izvještaja za vodovode
- **`get_user_upload_path()`**: vračanje putanje do direktorija za upload izvoda

#### Dodatne izmjene
- **Sva povezivanja na bazu** u aplikaciji izmjenjena da se izvršavaju `connect_to_db` fukcijom u `connectToDb.py` datoteci radi osivguravanja pristupa pravom na pravo mjesto
- **Mjesta gdje su korištene putanje** na direktorije izmjenjena da koriste prije navedene funkcije