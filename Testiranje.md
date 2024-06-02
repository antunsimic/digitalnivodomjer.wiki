zadužen: @GordanRistevski
# Pregled
Ova stranica dokumentira testiranje Python programa koji koristi SQLite bazu podataka i generira Excel izvještaje za potrošnju vode. Program dohvaća podatke o zgradama, korisnicima i obračunima, formatira ih i zapisuje u Excel datoteke.

## Struktura testova
### 1. Testiranje funkcije _fetch_zgrade_

* Test case: Provjera dohvata popisa zgrada
* Opis: Ovaj test provjerava ispravnost dohvata popisa zgrada iz baze podataka.
* Očekivani rezultat: Očekuje se da će funkcija fetch_zgrade vratiti listu tuplova koji sadrže ID-jeve zgrada.

### 2. Testiranje funkcije _format_adresa_

* Test case: Provjera formatiranja adrese
* Opis: Ovaj test provjerava ispravnost formatiranja ulične adrese.
* Očekivani rezultat: Očekuje se da će funkcija format_adresa zamijeniti prazna mjesta i kose crte podvlakama i ograničiti duljinu riječi na 6 znakova.

### 3. Testiranje funkcije _fetch_najnovije_razdoblje_

* Test case: Provjera dohvata najnovijeg razdoblja obracuna
* Opis: Ovaj test provjerava ispravnost dohvata najnovijeg razdoblja obracuna iz baze podataka.
* Očekivani rezultat: Očekuje se da će funkcija fetch_najnovije_razdoblje vratiti najveći datum razdoblja obracuna.

### 4. Testiranje funkcije _fetch_korisnici_data_

* Test case: Provjera ispravnosti povratnih podataka za postojeći ID zgrade i razdoblje obracuna

* Opis: Ovaj test provjerava ispravnost povratnih podataka funkcije fetch_korisnici_data kada se predaju valjani ID zgrade i razdoblje obracuna.
* Očekivani rezultat: Očekuje se da će funkcija vratiti listu tuplova koji sadrže podatke o korisnicima zgrade za odabrano razdoblje obracuna.

### 5. Test case: Provjera obrade nepostojećeg ID-a zgrade

* Opis: Ovaj test provjerava kako funkcija fetch_korisnici_data reagira kada se preda nepostojeći ID zgrade.
* Očekivani rezultat: Očekuje se da će funkcija vratiti praznu listu jer ne postoje podaci za nepostojeći ID zgrade.

### 6. Testiranje funkcije _create_excel_file_

* Test case: Provjera generiranja Excel datoteke
* Opis: Ovaj test provjerava ispravnost generiranja Excel datoteke s podacima korisnika.
* Očekivani rezultat: Očekuje se da će funkcija create_excel_file generirati Excel datoteku s odgovarajućim imenom i formatiranim podacima o korisnicima.

## Korišteno
* SQLite: Baza podataka.
* xlsxwriter: Generiranje Excel datoteka.
* unittest: Testiranje funkcionalnosti.
* unittest.mock: Simulacija ponašanja baze podataka i Excel generiranja

## Uputstva za pokretanje testova
1. Klonirajte repozitorij s kodovima 
2. Instalirajte potrebne biblioteke; `pip install xlsxwriter`
3. U odabranoj datoteci gdje se nalaze kodovi dodajte file [vodomjeri.db](https://uniri-my.sharepoint.com/personal/antun_simic_student_uniri_hr/_layouts/15/onedrive.aspx?csf=1&web=1&e=FCqf22&CID=a9bec439%2Dfa05%2D4452%2Dba15%2Db45a28eccfee&FolderCTID=0x0120007E5C782069E2194D9C0D44BFCAC1787A&id=%2Fpersonal%2Fantun%5Fsimic%5Fstudent%5Funiri%5Fhr%2FDocuments%2F6%2E%20semestar%2FProgramsko%20in%C5%BEenjerstvo%2Fprojekt%2FVodomjeri)
4. U terminalu otvorite datoteku i pokrenite testove; `python -m unittest discover`

