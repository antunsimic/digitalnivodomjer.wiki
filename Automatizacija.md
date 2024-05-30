### Automatizacija toka rada
zadužen: @fmartinkovic
#### Pojašnjenje
Prilikom rada na projektu važno je potpuno se posvetiti njemu. Zato GitHub, u svrhu maksimizaranja učinkovitosti programera, nudi opsežne mogućnosti automatizacije repetitivnih jednostavnih zadataka. Jedan od takvih zadataka jest postavljanje zaduženih osoba prilikom izrade Pull request-a. Taj proces je u ovome projektu potpuno automatiziran pomoću GitHub Actions-a.

#### Tehničke specifikacije
YAML datoteka `.github/workflows/review-assignee.yml` prati template za automatizaciju. Prilikom detekcije otvorenog pull request-a, pokreće se `add-reviews`. To poziva akciju `Auto-Assign-Action` koju je kreirao GitHub korisnik `kentaro-m`. Parametri koje ova skripta zahtjeva spremaju se u `.github/postavi-korisnike.yml`. Parametri uključuju imena korisnika koji se postavljaju kao 'Reviewer' ili 'Assignee'. Ključna riječ 'author' signalizira da se postavlja osoba koja je otvorila pull request, bez specificiranja korisničkog imena.