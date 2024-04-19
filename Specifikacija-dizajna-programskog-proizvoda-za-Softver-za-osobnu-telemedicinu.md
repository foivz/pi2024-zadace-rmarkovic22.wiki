
# Specifikacija dizajna programskog proizvoda za Softver za osobnu telemedicinu
**Kolegij:** Programsko inženjerstvo


**Akademska godina:** 2023./24.


**Autor:** Rea Marković


**Datum izrade:** Travanj 2024.

## 2.1. Opis slučajeva korištenja
Na dijagramima slučajeva korištenja opisana su 2 slučaja korištenja i njihovi međusobni odnosi. Prvi slučaj odnosi se na prijavu korisnika u sustav, zatim unošenje osobnih podataka, odabir načina korištenja (mogućnost ostvarivanja popusta od 10% uz presliku važeće studentske iskaznice (iksice), te mogućnost izvještaja koji bi prikazivao podatke o pretplati, individualnim uslugama te cijenama navedenih usluga. Drugi slučaj korištenja odnosi se na prijavu liječnika u sustav, zatim na odabir pacijenta u sustavu, nakon što liječnik odabere pacijenta ima pristup povijesti bolesti i liječničkom kartonu pacijenta, zatim ukoliko se obavi pregled i pacijentu ustanove neke bolesti i prepišu nekakvi lijekovi, liječnik ima mogućnost urediti (ažurirati) liječnički karton pacijenta.
### 2.1.1. Use case - prijava korisnika u sustav i odabir načina korištenja
![Use Case PI zadaca2](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/0bc41b1a-8d61-4cd8-8d0c-d2f698436679)
### 2.1.2. Use case - pregled liječničkog kartona
![use case](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/cad2a4f0-2b10-4da9-be9c-9c0498873b20)
##2.2. Specifikacija slučaja korištenja Prijava korisnika u sustav i odabir načina korištenja
Naziv| Opis
-|-
Naziv| Prijava korisnika u sustav i odabir načina korištenja
Kratki opis| Korisnik se prijavljuje u sustav, nakon što se prijavio ima mogućnost odabrati način na koji će koristiti aplikaciju, odnosno izbor između pretplate i individualnog korištenja usluga, pri odabiru načina korištenja korisni može priložiti presliku važeće studentske iskaznice kako bi ostvario 10% popusta
Sudionici| Student ubacuje presliku iksice te ostvaruje popust od 10%.
Okidači| 3
Preduvijet| Osiguravajuća kuća
