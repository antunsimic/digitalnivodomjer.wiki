#### Zadužena osoba
@antunsimic

![Model podataka (1)](https://github.com/antunsimic/digitalnivodomjer/assets/95712724/91be0594-a364-4009-a6d1-0da97e86fdfe)

### Razriješeni problemi
Ova baza napravljena je uz pomoć polaznog primjera baze koja je uvezena iz Microsoft Accessa u SQLite i prilagođena ovom projektu. Problem je nastao jer je Access imao tip podataka Datum, a SQLite nema. Zato je sortiranje datuma na početku u SQLite-u bilo nemoguće. Nakon više razmotrenih pristupa rješavanja ovog problema, kao najjednostavniji odabran je: promijeniti postavke tijekom izvoza iz Accessa da datumi budu formatirani kao YYYY.MM.DD, tako da ih SQLite može sortirati čak i kad su spremljeni kao String, s obzirom da u tom slučaju će abecedno sortiranje biti jednako kronološkom.