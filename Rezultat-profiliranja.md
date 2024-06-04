Profilirao sam IzvješćeZaPdf.py, zato što sam upoznat s tim kodom i mislio sam da ga mogu poboljšati

Koristeči cProfile i sys sam našao da kreacija pdf dokumenta se izvodi znatno brže i zauzima znatno manje memorije (u odnosu na memoriju potrebnu da se parsiraju podaci iz baze prema memoriji potrebnoj da se kreira pdf dokument)
Zbog komplikacija sa bazama podataka i jupyter notebookom nisam mogao koristiti snakewiz, što mi nije dopustilo bolji pregled vremena izvršavanja.

U pokušaju optimizacija funkcija nisam našao optimalniji način rješavanja problema, vrijeme izvođenja programa se sastoji skok isključivo od .fetchall() i .execute() metoda, koje su neizbježne u svakom slučaju kojemu se koriste.