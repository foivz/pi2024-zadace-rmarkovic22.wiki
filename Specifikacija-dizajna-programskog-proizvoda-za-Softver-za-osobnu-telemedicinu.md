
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


## 2.2. Specifikacija slučaja korištenja Prijava korisnika u sustav i odabir načina korištenja
### 2.2.1. Detaljna specifikacija za slučaj korištenja Prijava korisnika u sustav i odabir načina korištenja
Naziv| Opis
-|-
Naziv| Prijava korisnika u sustav i odabir načina korištenja
Kratki opis| Korisnik se prijavljuje u sustav, nakon što se prijavio ima mogućnost odabrati način na koji će koristiti aplikaciju, odnosno izbor između pretplate i individualnog korištenja usluga, pri odabiru načina korištenja korisni može priložiti presliku važeće studentske iskaznice kako bi ostvario 10% popusta. Odabirom izbornika za osobne podatke korisnik vidi izbornik pretplate i korištene usluge u koji kada uđe može vidjeti koliko mu još traje pretplata, koliko usluga je iskoristio iz paketa pretplate te ukoliko korisnik ne koristi pretplatu koje je usluge koristio i koje su cijene usluga. 
Sudionici| Korisnik.
Okidači| Prijava korisnika u sustav.
Preduvjet| Korisnik je registriran.
Stanje sustava nakon uspješnog izvršenja | Vidljiv je način korištenja usluge.
Iznimke | Korisnik nije registriran pa se ne može prijaviti bez registracije, odnosno ne može odabrati način korištenja.
Stanje sustava nakon iznimke | Korisniku se šalje poruka da račun ne postoji, da se treba registrirati kako bi mogao koristiti aplikaciju.
Standardni proces | (1) korisnik pristupa prijavi u sustav. (2) Korisnik unosi korisničke podatke za prijavu u aplikaciju. (3) Sustav šalje korisniku izbornik za odabir načina korištenja. (4) korisnik odabira jedan od paketa pretplate ili individualno korištenje. (5) Sustav šalje korisnika na početni zaslon aplikacije. (6) korisnik u izborniku odabire izbornik način korištenja. (7) Sustav ispisuje koji način korištenja je korisnik odabrao i koje su usluge iskorištene, te koja je cijena usluga. (8) Korisni odabire ikonu za izlaz iz izbornika. (9) Korisnik se odjavljuje iz aplikacije. 
Alternativni proces | (1') Korisnik pristupa registraciji u sustav jer nije prijavljen. (2') Korisnik unosi korisničke podatke za registraciju. (3-9) Kao i standardni proces.

### 2.2.2. Skice ekrana uključenih u Prijava korisnika u sustav i odabir načina korištenja.

![prijava u sustav telemedicina drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/6ab1d766-6b9f-4c70-96bc-96c7ed835517)


![nacin korištenja drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/fad6bad0-e6ce-402f-a8df-02fc596df121)

![Nacin kroistenja2 drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/81e084fc-5d4d-49f7-b6ef-f7fba02ad314)

### 2.2.3. Dijagram slijeda Prijava u sustav i odabir načina korištenja
Korisnik unosi podatke za prijavu, sustav provjerava unesene podatke i prikazuje rezultate prijave. Zatim korisnik pristupa odabiru načina korištenja te odabire željeni način korištenja. Sustav odabrani način korištenja pohranjuje u repozitorij Način korištenja. Repozitorij Način korištenja pristupa bazi podataka u koju se pohranjuju podatci o načinu korištenja koji je korisnik odabrao. 

![Sequence Diagram1](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/adb664de-7c48-42eb-b3da-8673e15b1ae7)

### 2.2.4. Dijagram aktivnosti Prijava u sustav i odabir načina korištenja. 

![Activity Diagram1](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/ce2c6436-20c7-4ea2-b4cf-f0ad8af88066)

### 2.2.5. Dijagram klasa Prijava u sustav i odabir načina korištenja

Pacijent ima apstraktnu klasu korisnik jer nije jedini korisnik aplikacije (postoje još admin i liječnik), apstraktna klasa korisnik se sastoji od imena, prezimena, email adrese i kontakta. Pacijent se sastoji od korisničkog imena i lozinke. Forma za prijavu putem koje korisnik ulazi u aplikaciju se sastoji od text box-a za korisničko ime, text box-a za lozinku i gumba prijava. Repozitorij Način Korištenja pohranjuje odabrani način korištenja ( pretplata ili individualno korištenje). Sloj za pristup bazi podataka sastoji se od uspostave veze, dohvaćanja DataReadera i zatvaranja veze.

![Class Diagram1](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/c8464002-d9a8-482e-9b52-f0dcc2346305)



## 2.3. Specifikacija slučaja korištenja Pregled liječničkog kartona.
### 2.3.1. Detaljna specifikacija za slučaj korištenja Pregled liječničkog kartona

Naziv| Opis
-|-
Naziv| Pregled liječničkog kartona.
Kratki opis| Liječnik se prijavljuje u sustav, odabire pacijenta čiji liječnički karton želi pogledati, zatim se prikazuje povijest bolesti i liječnički karton tog pacijenta. Ukoliko se pacijentu naprave nekakve pretrage i nalazi, liječnik ima mogućnost ažuriranja pacijentovog liječničkog kartona kao i povijesti bolesti.
Sudionici | Liječnik
Okidači| Prijava liječnika u sustav.
Preduvjet| Postoji pacijent.
Stanje sustava nakon uspješnog izvršenja | Otvoren liječnički karton pacjetna.
Iznimke | Korisnik nije registriran pa se ne može odabrati kao pacijent, ne može se otvoriti njegov liječnički karton.
Stanje sustava nakon iznimke | Liječniku se šalje poruka da pacijent ne postoji.
Standardni proces | (1) liječnik pristupa prijavi u sustav. (2) Liječnik odabire pacijenta. (3) Sustav upućuje liječnika na opciju za odabir liječničkog kartona i povijesti bolesti. (4) Liječnik odabire liječnički karton pacijenta. (5) Sustav otvara liječnički karton pacijenta. (6) Liječnik unosi nove podatke u liječnički karton nakon pregleda. (7) Liječnik odabire ikonu za izlaz iz izbornika. (8) Liječnik se odjavljuje iz aplikacije. 
Alternativni proces | (1-2) Isto kao u standardnom procesu. (3') Odabrani pacijent nije registriran. (4')Sustav ispisuje poruku da odabrani pacijent ne postoji. (5') Sustav omogućuje odabir drugog pacijenta. (6) Liječnik odabire ikonu za izlazak iz izbornika. (7) Liječnik se odjavljuje iz aplikacije.


### 2.3.2. Skice ekrana uključenih u Pregled liječničkog kartona.

![prijava u sustav telemedicina drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/69df983e-8ab1-4655-b960-81ef9845d9d6)

![odabir pacijenta drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/6dd6d841-8e6e-4da4-8743-2164c5e7c369)

![pregled korisnika drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/443304ea-2816-45e3-8b09-0bdb45bfd4e2)

### 2.3.3. Dijagram slijeda Pregled liječničkog kartona

Liječnik unosi korisničke podatke, sustav provjerava unesene podatke i prikazuje rezultate prijave. Liječnik pristupa odabiru pacijenta, sustav u repozitoriju pacijenti pronalazi odabranog pacijenta, repozitorij prikazuje sustavu odabranog pacijenta, a sustav na sučelju otvara prikaz odabranog pacijenta. Liječnik pritišće gumb Liječnički karton pacijenta, sustav u repozitoriju Liječnički karton pacijenta pronalazi odabrani liječnički karton, repozitorij uspostavlja vezu s bazom podataka, sustav omogućuje pregled liječničkog kartona, repozitorij dohvaća Data Reader iz baze podataka, Reader omogućuje čitanje baze podataka, sustav omogućuje ažuriranje liječničkog kartona, repozitorij pohranjuje ažurirane podatke u bazu podataka i zatvara vezu s bazom podataka.

![Sequence Diagram1](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/2cbc86d7-729f-448f-86c3-e62631682b22)


### 2.3.4. Dijagram aktivnosti Pregled liječničkog kartona

![Activity Diagram2](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/37a415c5-5985-4859-bc71-51f1980b04b3)


### 2.3.5. Dijagram klasa Pregled liječničkog kartona



![Class Diagram2](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/b4a73a05-ae4e-4221-a32b-6445ba4f18b4)



## 2.4.Kompletan dijagram klasa

![Class Diagram3](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/69c4024c-d784-47df-8155-6c911eba4904)


## 2.5. Kompletan model podataka (ERA model)

![Entity Relationship Diagram1](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/448c6dcf-44bf-414b-9e9a-a570ad7298dd)



