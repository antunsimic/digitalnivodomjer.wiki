### Dokumentacija za program za obradu bankovnih izvoda

#### Zadužena osoba
@DadoCres

#### Opis programa
Program je razvijen za automatiziranu obradu bankovnih izvoda spremljenih u formatu `.OTP`. Program čita datoteke iz zadanog direktorija, obrađuje ih i unosi relevantne podatke u bazu podataka `vodomjeri.db` pod tablicu `Uplata`.

#### Funkcionalnosti programa
- Automatsko očitavanje i obrada svih `.OTP` datoteka unutar specificiranog direktorija.
- Ekstrakcija i validacija podataka iz izvoda prema specifičnim oznakama (`903` i `905`).
- Unos podataka u bazu samo ako prethodno ne postoji zapis s istim identifikatorima izvoda i stavke.

#### Struktura koda
Program se sastoji od sljedećih glavnih dijelova:
- **Uvoz potrebnih modula**: `sqlite3` za rad s bazom podataka, `datetime` za obradu datuma i `os` za interakciju s operativnim sustavom.
- **Definiranje funkcije za obradu datoteke** (`process_file`): Funkcija koja prima putanju do datoteke i izvršava proces čitanja i unosa podataka.
- **Glavni blok koda**: Iteracija kroz sve datoteke u direktoriju i pozivanje funkcije `process_file` za svaku datoteku.

#### Detalji implementacije
- **Čitanje datoteke**: Datoteka se otvara i čita linija po linija.
- **Identifikacija tipa linije**: Ovisno o zadnjim znakovima svake linije, linija se tretira kao zaglavlje izvoda (`903`) ili kao transakcijska stavka (`905`).
- **Uvjeti za unos**: Unos se izvršava samo za transakcijske stavke koje zadovoljavaju određene uvjete (oznaka `20` na početku).
- **Prevencija duplikata**: Prije unosa provjerava se postojanje zapisa u bazi kako bi se izbjegli duplikati.

Program omogućuje efikasno upravljanje bankovnim transakcijama iz otp datoteka, osiguravajući brzu i točnu obradu podataka bez ručnog unosa.