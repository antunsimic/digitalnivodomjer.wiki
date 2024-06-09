### Stranica za slanje emaila sa izvještajima

### Zadužene osobe
@dutmar i @KarloPaic

#### Opis rada stranice:
Na stranici se nalaze dva prozora i gumb za slanje. U gornjem prozoru se po pristupu stranici izlistavaju svi izvještaji. Po kliku na gumb oblikuji se i šalju emailovi na adrese zgrada i vodovoda. Zgradama se šalje po jedan izvještaj namijenjen njima, a vodovodu zip datoteka sa svim izvještajima za vodovod.  

#### Funkcionalnosti stranice
- slanje emaila sa izještajima svim zgradama 
- slanje emaila sa zip datotekom izvještaja vodovodima
- prikakaz poruka o uspjehu/neuspjehu slanja maila u "stvarnom vremenu" 

#### Glavni elementi
- **`python_google_gmail.py`** datoteka u kojoj se nalazi logika odnosno funcije koje se pozivaju rutama
- **`app.py` rute**: `/reports`, `send_emails`i `/email_status` 
- **`SendingReports.js`** react componenta koja sadrži frontend i funkcionalnosti interakcije sa backendom
#### python_google_gmail.py:
- **`get_report_list()`**: vraća listu izvještaja za prikaz u gornjem prozoru
- **`send_both_emails()`**: povezivanje na bazu, provjera ulogiranosti i poziv zasebnih funkcija za zgrade/vodovode
- **`feedback_msg`**: globalna varijabla za spremanje poruka o uspjehu/neuspjehu slanja
- **`send_reports_for_vodovod()`**: fetch svih emaila vodovoda, poziv `create_zip()` datoteke, iteriranje po mailovima sa pozivom `send_email` sa potrebnom adresom i zip datotekom, dodavanje povratne poruke o statusu maila u `feedback_msg`
- **`create_zip()`**: stvaranje zip datoteke sa svim izvještajima za vodovode
- **`send_reports_for_zgrade()`**: fetch mail adresa i ulica zgrada, fetch najnovijeg razdoblja iz `Obracun` tablice, iteriranje po mailovima, pozivi `generate_filename()` i dodavanje izvještaja na temelju toga, pozivi `send_email`, dodavanje povratne poruke u `feeddback_msg`
- **`generate_filename`**: generiranje naziva izvještaja zgrada iz ulice i najnovijeg razdoblja za pronalazak postojećih izvještaja
- **`send_emails()`**: slaganje emaila i slanje preko SMTP 
#### SendingReports.js
- **`fetchData konstanta`**: unutar `useEffect` za dohvat liste izvještaja preko `/reports` 
- **`startPolling`**, **`stopPolling`** i **`fetchEmailStatus`** za dohvaćanje povratnih poruka o stanju mailova pozivom `/email_status` svake sekunde do kraja slanja
- **`handleSending konstanta`**: početak slanja pozivom na `/sending_emails` 
- **HTML komponente**: prozor za listu izvještaja, prozor za povratne poruke, send button