## Općenito
Naš program obrade podataka vodomjera namijenjen je upraviteljima zgrada i ima svrhu olakšati njihov posao automatizacijom repetitivnih zadataka. 

## Implementirano <br>
Program započinje svoj rad očitavanjem vodomjera, tj. skriptom [ApatorMaddalena.py](https://github.com/antunsimic/digitalnivodomjer/wiki/ApatorMaddalena.py). Iz datoteka koje generiraju uređaji za očitanje vodomjera program izvuče korisne podatke o potrošnji i unese ih za svaki vodomjer u [bazu podataka](https://github.com/antunsimic/digitalnivodomjer/wiki/Baza-podataka). <br>
Zatim je na redu izračunavanje potrošnje po korisniku, za što služi skripta [izracunObracuna.py](https://github.com/antunsimic/digitalnivodomjer/wiki/izracunObracuna.py). <br>
Nakon što su obračuni spremni, generiraju se izvješća. Postoje 2 tipa izvješća: namijenjeno zgradama, i namijenjeno Vodovodu. Za tu funkciju napravljene su dvije skripte: [Izvjesce_zgrade.py](https://github.com/antunsimic/digitalnivodomjer/wiki/Izvjesce_zgrade.py) i [GeneriranjeIzvjestajaZaVodovod.py](https://github.com/antunsimic/digitalnivodomjer/wiki/GeneriranjeIzvjestajaZaVodovod.py). <br>
Paraleno, program nudi funkcionalnost unosa podataka o plaćanjima za uslugu očitanja, za što je napravljena skripta [bankovni_izvodi.py](https://github.com/antunsimic/digitalnivodomjer/wiki/bankovni_izvodi.py) koja unosi bitne podatke o svakoj uplati u bazu podataka,

## Ciljevi <br>
Skripte za generiranje izvješća će se unaprijediti da izvješća izrađuju u user-friendly formatu (PDF i Excel datotekama) i automatski ih slati na propisane adrese e-pošte.
Ove Python skripte objedinit će se u jednu web aplikaciju koristeći Flask za backend operacije i React za intuitivno korisničko sučelje. 
Web aplikacija će također nuditi alat za grafički prikaz potrošnje vode po korisniku i koristiti strojno učenje zajedno sa starim obračunima unatrag više godina da bi pokušala predvidjeti buduću potrošnju, za što će se koristiti odgovarajuće Python knjižnice.