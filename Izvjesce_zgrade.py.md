### Dokumentacija za program generiranja izvještaja za zgrade o potrošnji vode

#### Zadužena osoba
@luxon001

#### Opis programa
Program je dizajniran za generiranje detaljnih izvještaja o potrošnji vode za svaku zgradu, temeljeno na podacima iz baze podataka `vodomjeri.db`. Izvještaji uključuju podatke o svim stanarima zgrade te potrošnju vode za svaki vodomjer.

#### Struktura klasa

- **vodomjer**: Sadrži informacije o pojedinim vodomjerima uključujući njihov serijski broj, modul, ID korisnika, očitanje i lokaciju.
- **stanar**: Predstavlja stanare zgrade s detaljima kao što su ime, prezime, pripadnost zgradi te popis vodomjera.
- **Zgrada**: Sadrži informacije o zgradi kao što su adresa, poštanski broj, mjesto, razdoblje za koje se izvještaj generira te popis stanara.

#### Korištenje programa
Program automatski generira izvještaje za sve zgrade u bazi podataka.

#### Proces rada programa

1. **Povezivanje s bazom podataka**: Program se spaja na lokalnu SQLite bazu podataka `vodomjeri.db`.
2. **Dohvat najnovijeg datuma**: Iz tablice `Ocitanje` se dohvaća najkasniji datum prethodnog mjerenja, koji se koristi za definiranje razdoblja izvještaja.
3. **Generiranje izvještaja po zgradama**:
   - Za svaku zgradu, program dohvaća informacije o zgradi i kreće s izradom izvještaja.
   - Za svaku zgradu, program dohvaća popis stanara te njihove vodomjere.
   - Za svaki vodomjer, dohvaća se potrošnja iz prethodnog razdoblja.
   - Ako je lokacija vodomjera nepoznata (NULL), ostavlja se prazno mjesto u izvještaju.
   - Informacije se prikupljaju i zapisuju u strukturu `Izvjesca`.

#### Detalji implementacije
- **SQL upiti**: Koristi se serija SQL upita za dohvat potrebnih podataka iz baze.
- **Zapisivanje podataka**: Podaci se dinamički dodaju u liste i klase koje predstavljaju stanare i zgrade.

Program pruža jednostavan i automatiziran način za generiranje izvještaja o potrošnji vode za svaku zgradu, što je korisno za upravitelje nekretnina i vodovodne kompanije za učinkovito praćenje i upravljanje potrošnjom vode po zgradama.