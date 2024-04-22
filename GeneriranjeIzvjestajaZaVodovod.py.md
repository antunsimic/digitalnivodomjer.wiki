### Dokumentacija za program koji generira izvještaje potrošnje vode za Vodovod

#### Zadužena osoba
@Rista55

#### Opis programa
Program je dizajniran za automatsko generiranje izvještaja o potrošnji vode po zgradama iz baze podataka `vodomjeri.db`. Program čita najnovije podatke o potrošnji za svaku zgradu te ispisuje relevantne informacije o korisnicima i njihovoj potrošnji.

#### Funkcionalnosti programa
1. **Povezivanje s bazom podataka**: Program se povezuje s SQLite bazom podataka `vodomjeri.db`.
2. **Dohvat najnovijeg razdoblja obračuna**: Iz tablice `Obracun` dohvaća se najnovije razdoblje obračuna potrošnje.
3. **Generiranje izvještaja po zgradama**:
   - Za svaku zgradu unutar baze podataka, program dohvaća i ispisuje detalje svih korisnika te zgrade koji su uključeni u najnovije razdoblje obračuna.
   - Ispisuje se ID korisnika, šifra korisnika, šifra mjernog mjesta, ime i prezime, potrošnja hladne vode, potrošnja tople vode i razlika u potrošnji.

#### Detalji implementacije
- **SQL upiti**: Koriste se za dohvat podataka iz baze. Prvo se dohvaća najnovije razdoblje, zatim se za svaku zgradu dohvaćaju podaci o korisnicima i njihovoj potrošnji.
- **Ispis podataka**: Podaci o potrošnji za svaku zgradu ispisuju se u konzolu u tabličnom formatu.


Program je koristan alat za upravitelje zgrada ili vodovodne kompanije koji trebaju brzi pristup ažuriranim informacijama o potrošnji vode svojih korisnika za najnovije razdoblje obračuna.