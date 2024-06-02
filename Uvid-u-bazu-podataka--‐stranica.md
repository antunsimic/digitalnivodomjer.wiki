### Stranica za upload i download baze podataka

### Zadužene osobe
@dorotea376 i @KarloPaic

#### Opis rada stranice:
Na stranici se nalazi slika formata baze podataka, forma za upload baze podataka i gumb za preuzimanje baze ukoliko je uploadana. Po odabiru datoteke baze podataka i kliku na upload button ta datoteka se peimenuje u `vodomjeri.db` i smješta u `datoteke` folder aplikacije.

#### Funkcionalnosti stranice
- odabir i uload datoteke baze podataka
- preuzimanje postojeće datoteke baze podataka

#### Glavni elementi
- **`app.py` rute**: `/upload` sa `upload_db()`, `/download` sa `download_db()`, `/delete` sa `delete_db()` i `/database-availability` sa `vodomjeri_availability()`
- **`bazaPodatakaFunct.py`** datoteka u kojoj se nalazi poslovna logika odnosno funcije koje se pozivaju rutama
- **`DatabasePage.tsx`** react componenta koja sadrži frontend i interakciju sa backendom
- **`DatabaseProvider.tsx`** react context za stanje dostupnosti baze podataka pisem sessiona
#### bazaPodatakaFunct.py:
. **Potrebne knjižnice**`iz `flask` uvoze se `request` za dohvat argumenata pretraga baze podataka, `jsonify` za vraćanje vrijednosti u JSON obliku, `send_file` za preuzimanje baze te `session` za pristup putanji baze podataka te os za potrebe putanja 
- **Upload baze**: provjerava postojanos `datoteke` foldera i kreiranje po potrebi, ako je odabran validan file sa `.db` nastavkom sprema se u `datoteke` pod nazivom `vodomjeri.db`, otvara se `session` sa putanjom do baze
- **Download baze**: `download_db()` koji iz `session` dohvaća bazu podataka i uz pomoću `send_file` preuzima bazu
- **Brisanje baze**: `delete_db()`koji briše bazu i zatvara `session`, nije korišten 
- **Provjera stanja baze**: `vodomjeri_availability()` koji vraća true/false ovisno je li baza uploadana, ne koristi se
#### DatabasePage.tsx
- **Upload baze**: `handleUpload` konstanta za proslijeđivanje datoteke `/upload` ruti i ispis stalja uploada
- **Download baze**: `handleDownload' konstanta za preuzimanje po kliku na gumb putem `/download` rute
- **Provjera stanja baze**: `useEffect` u kojem se na temelju vrijednosti iz `DatabaseProvider` vraća poruka ako postoji ili ne
- **HTML komponente**: prozor za sliku, choose file, upload i download button, područje za poruku stanja baze
- **Uvozi**: slika `er_dijagram.png`, `useDatabase` iz `DatabaseProvider`