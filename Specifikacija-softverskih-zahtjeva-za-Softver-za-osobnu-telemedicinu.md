
# Specifikacija softverskih zahtjeva za Softver za osobnu telemedicinu
**Kolegij:** Programsko inženjerstvo


**Akademska godina:** 2023./24.


**Autor:** Rea Marković


**Datum izrade:** Ožujak 2024.

## 1.UVOD
### 1.1. Svrha
Ovaj dokument je specifikacija softverskih zahtjeva za softver za osobnu telemedicinu, odnosno aplikaciju "MyDoc". Svrha ovog dokumenta je predstaviti softverske zahtjeve za izradu aplikacije koju je naručila jedna osiguravajuća kuća, zahtjevi se predstavljaju prema uputama koje su dobivene od strane osiguravajuće kuće, odnosno prema njihovim zahtjevima i očekivanjima od aplikacije. Dokument je ponajprije namijenjen projekt menadžerima, dizajnerima, programerima i testerima aplikacije jer je njihov zadatak osmisliti rješenje, zatim ga implementirati, a potom i testirati odnosno provjeriti slaže li se dano rješenje sa zahtjevima naručitelja. Isto tako ovaj dokument predstavlja svojevrstan ugovor između naručitelja (koji je isto ciljana skupina koja će koristiti dokument) i između izvođača.

### 1.2. Opseg
Aplikacija "MyDoc" predviđena je kao aplikacija koja bi potaknula ljude, osobito mlađe dobi kao što su studenti, zbog kojih je inicijalno i osmišljena, više brinuli o svom zdravlju. Naime, osmišljena je iz razloga što se studenti u ovom slučaju susreću s tim da većinom zanemaruju odlaske liječnicima obiteljske medicine dok su izvan mjesta prebivališta. Kako bi se prevencije radi ova situacija popravila osiguravajuća kuća osmislila je aplikaciju na principu pretplate koja omogućuje različite stupnjeve iste te tako olakšava odlaske liječniku ili konzultacije s liječnicima. Ova aplikacija predstavlja potpuno novo rješenje koje je inovativno i veoma korisno pogotovo za mlađe koji možda još nisu svjesni potrebe prevencije u liječenju te će se u tom kontekstu i koristiti. Softver će omogućavati prijavu u sustav sa osobnim podatcima, odnosno e-mail adresom koja će se kasnije upotrebljavati za kontakt, potom mogućnost odabira pretplate koja će se koristiti ili mogućnost korištenja bez pretplate (da se posebno plaćaju sve korištene usluge). Nakon što se korisnik prijavi u sustav i odabere način korištenja aplikacije, može zapravo započeti s uslugama aplikacije. Isto tako aplikacija će nuditi korisniku da može pregledati "povijest" svojih usluga, odnosno koliko puta u mjesecu je koristio koju uslugu, te je li ta usluga unutar paketa na koji je on pretplaćen. 
Tablica 1. Cijena usluga aplikacije MyDoc:
NAZIV USLUGE| OPIS | Cijena
-|-|-
Health basic*| Uključuje dvije mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 20€
Helath advanced*| Uključuje četiri mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 35€
Health premium| Uključuje sedam mjesečnih besplatnih konzultacija s liječnikom obiteljske medicine te jednom mjesečno besplatno vađenje krvi | 70€
Konzultacije sa liječnikom opće prakse| Jednokratne konzultacije s liječnikom opće prakse u predviđenom trajanju od 20 minuta | 25€
Usluga mobilnog vađenja krvi*| Naš stručan tim dolazi do pacijenta, obavlja vađenje krvi te dostavlja uzorak na potrebnu lokaciju | 30€
Izlazak na lokaciju korisnika ** | Jedna od naših dostupnih ugovorenih liječnika izlazi na lokaciji korisnika te obavlja pregled uživo | 50€

Napomene:
*Uz ove usluge studenti mogu ostvariti 10% popusta uz dostavu preslike važeće studentske iskaznice. <br>
**Izlazak na lokaciju korisnika samo je moguć u većim studentskim gradovima – Zagreb, Osijek, Rijeka,
Split, Zadar i Varaždin


### 1.3. Definicije, akronimi, skraćenice
Health basic - Uključuje dvije mjesečne besplatne konzultacije s
liječnikom obiteljske medicine
Health advanced - Uključuje četiri mjesečne besplatne konzultacije s
liječnikom obiteljske medicine 
Health premium - Uključuje sedam mjesečnih besplatnih konzultacija s liječnikom 

### 1.4. Reference
Dokument opisa problemske domene <br>
“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. 
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

### 1.5. Struktura dokumenta 
U **poglavlju 2** definiramo perspektivu proizvoda, funkcije i mogućnosti koje proizvod ima, karakteristike korisnika, ograničenja sustava, pretpostavke i ovisnosti.
U **poglavlju 3** ispisani su funkcionalni zahtjevi.
U **poglavlju 4** ispisani su nefunkcionalni zahtjevi.
U **poglavlju 5** nalaze se skice zaslona.

## OPĆENITI OPIS 
### 2.1. Perspektiva proizvoda
MyDoc zamišljen je kao samostalno softversko rješenje koje bi zamijenilo dosadašnji način komuniciranja s liječnicima i dogovaranja termina. Osmišljeno je na principu da se prijavom u sustav u kojem studenti mogu ostvariti popust od 10% skenirajući svoju studentsku iskaznicu, odabiru paket za pretplatu koji im najviše odgovara. Nakon odabira paketa koji im odgovara imaju mogućnost korištenja usluga unutar tog paketa bez naknade, a isto tako i korištenje usluga koje su izvan paketa uz dodatnu naknadu. Dakle sustav zamjenjuje postojeći način obavljanja pregleda za koji se potrebno prvo naručiti pa onda otići na njega, aplikacija predstavlja lakši način za to. Putem e-maila se korisniku pošalje poveznica za zoom video razgovor s liječnikom u kojem korisnik objašnjava razloge potreba za liječničkom pomoći, potom liječnik procjenjuje treba li se vaditi krv korisniku te prepisuje lijek koji korisnik podiže u ljekarni. Isto tako korisnik ima mogućnost odabrati da neko od liječnika dođe k njemu obaviti pregled i vađenje krvi ukoliko mu je to potrebno i ne može otići to obaviti. Softversko rješenje predstavlja aplikaciju koja će se nalaziti na računalu korisnika. Interakcija s drugim sustavima nije predviđena unutar softverskog rješenja. Ima mogućnost korištenja komunikacijske tehnologije, ali ona je opcionalna za svakog korisnika (ukoliko se želi konzultirati sa liječnikom putem zoom aplikacije).
### 2.2. Funkcije proizvoda
Korisnici MyDoc softverskog rješenja očekuju od softvera sljedeće mogućnosti:
* prijavljivanje u sustav sa osobnim podatcima
* mogućnost odabira načina korištenja (pretplata ili individualno korištenje usluga uz plaćanje svake usluge)
* otvaranje mogućnosti korištenja nakon pretplate na određenu uslugu
* pregled iskorištenih usluga u tekućem mjesecu te usluga koje su ostale neiskorištene u paketu
* mogućnost pregleda svih do sad korištenih usluga
* mogućnost prekida pretplate na neku uslugu ili zamjene paketa pretplate za neki drugi
### 2.3. Karakteristike korisnika
Korisnici aplikacije biti će admin, pacijent i liječnik. Admini kao korisnici pristupaju aplikaciji radi provjera na samoj aplikaciji i radi održavanja. Pacijenti pri pristupu aplikaciji odabiru način korištenja same aplikacije, odnosno žele li koristiti aplikaciju s pretplatom, da se pretplate na određeni paket i koriste usluge paketa ili žele individualno koristiti usluge koje aplikacija pruža. Liječnici kao korisnici aplikaciji pristupaju u poslovne svrhe, odnosno svojom prijavom obavljaju svoj posao, pregledavaju liječničke kartone pacijenata, odgovaraju na upite pacijenata, održavaju web sastanke s pacijentima te daju konačno mišljenje o bolesti.
### 2.4. Ograničenja
S obzirom da softversko rješenje MyDoc podrazumijeva rad sa privatnim podacima korisnika (osobni podaci, podatci o bolestima, rezultati nekakvih pregleda), isti su podložni GDPR odredbama. Stoga je potrebno osigurati da samo liječnik koji je "zadužen" za korisnika ima pristup njegovim osobnim podacima. Nema dodatnih ograničenja jer softversko rješenje nije u interakciji s drugim sustavima. Isto tako nema ni hardverskih ograničenja jer su karakteristike današnjih računala dovoljne za održavanje softvera ovog tipa. Naručitelj ne postavlja ograničenja s obzirom na alate, tehnologiju izrade i metodološki pristup. 
### 2.5. Pretpostavke i ovisnosti
Cjenik usluga u aplikaciji je unaprijed definiran te nije podložan promjenama u cijenama u skorije vrijeme. Ne očekuju se izmjene cijena ili paketa usluga u odnosu na zahtjeve naručitelja tijekom izrade samog softverskog rješenja. 
### 2.6. Ostalo
Nema aspekata programske domene i softverskog rješenja koje se može u ovom paragrafu dodatno elaborirati. 
## 3.SPECIFIČNI FUNKCIONALNI ZAHTJEVI
Identifikator| FZ-1
-|-
Zahtjev| Sustav će omogućiti samo autentificiranim korisnicima pristup
Obrazloženje| MyDoc sustav mora ograničiti pristup privatnim podatcima korisnika tako da samo ovlaštene osobe (odabrani liječnik) ima pristup podacima
Način provjere| Upisivanje ispravnih korisničkih podataka omogućuje prijavu u sustav i mogućnost rada. Unošenje neispravnih podataka onemogućuje autentifikaciju i prijavu u sustav
Prioritet[1-5]| 1
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ-2
-|-
Zahtjev| Sustav će omogućiti korisnicima da odaberu način korištenja aplikacije
Obrazloženje| Nakon prijave u sustav korisnici biraju žele li se pretplatiti na određeni paket ili žele usluge koristiti individualno te ih individualno platiti
Način provjere| Odlaskom na osobne podatke može se provjeriti za koju se opciju odlučio korisnik
Prioritet[1-5]| 1
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ-3
-|-
Zahtjev| Sustav će omogućiti korisniku praćenje trajanja pretplate i individualno korištenje
Obrazloženje| Ukoliko se korisnik u prethodnom koraku odlučio za korištenje pretplate, sustav će mu omogućiti da može provjeriti koliko pretplate mu je još ostalo, koje usluge još može iskoristiti i usluge koje je koristio izvan pretplate. Ukoliko se korisnik odlučio za individualno korištenje aplikacije također može provjeriti koje je usluge koristio te koliko to sve košta.
Način provjere| Korisnik odabire menu koji se odnosi na osobne podatke korisnika, u osobnim podatcima nalazi se opcija pretplate i korištenja u koju kada uđe može pregledati trajanje pretplate, korištenje usluga u paketu i izvan paketa. Ukoliko korisnik nije pretplaćen na neki paket u ovom izborniku korisniku se prikazuju usluge koje je koristio i cijena iskorištenih usluga. 
Prioritet[1-5]| 1
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ- 4
-|-
Zahtjev| Sustav će omogućiti studentima 10% popusta uz presliku važeće iksice.
Obrazloženje| Prilikom registracije studenti mogu priložiti presliku iksice te time dobivaju 10% popusta jer su oni naša ciljana skupina.
Način provjere| Student ubacuje presliku iksice te ostvaruje popust od 10%.
Prioritet[1-5]| 3
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ-5
-|-
Zahtjev| Sustav će omogućiti pacijentu ispis svih pregleda na kojima je bio.
Obrazloženje| Na profilu korisnika ima mogućnost pregledati povijest svih pregleda na kojima je bio putem aplikacije te ih ispisati po potrebi.
Način provjere| Odlaskom na profil pojavi se mogućnost ispisa povijesti pregleda.
Prioritet[1-5]| 4
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ-6
-|-
Zahtjev| Sustav će omogućiti liječnicima pristup podatcima povijesti bolesti korisnika.
Obrazloženje| Kako bi konzultacije sa liječnikom bile što bolje potrebno je da ima uvid u povijest bolesti korisnika zbog čega sustav omogućuje da pristupi povijesti bolesti pacijenta.
Način provjere| Prilikom konzultacija liječniku je odobren pristup povijesti bolesti korisnika.
Prioritet[1-5]| 2
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ- 7
-|-
Zahtjev| Sustav će omogućiti ispis izvještaja svih korištenih usluga izvan paketa.
Obrazloženje| Kako bi mogli pregledati statističke podatke o uslugama koje se nude u aplikaciji, sustav omogućuje ispis svih usluga koji se koriste izvan nekog od ponuđenih paketa pretplate.
Način provjere| Odabir opcije ispisa izvještaja korištenih usluga.
Prioritet[1-5]| 4
Izvor/Porijeklo| Osiguravajuća kuća

Identifikator| FZ- 8
-|-
Zahtjev| Sustav će omogućiti unos osobnih podataka korisnika
Obrazloženje| Sustav omogućuje korisnicima da unesu osobne podatke koji su potrebni u svrhu aplikacije kao što su OIB, datum i godina rođenja, krvna grupa, alergije i povijest bolesti.
Način provjere| Da bi korisnik mogao koristiti usluge na koje se pretplatio mora popuniti podatke, ako ih nema dobiva obavijest da kada popuni podatke može koristiti usluge.
Prioritet[1-5]| 2
Izvor/Porijeklo| Osiguravajuća kuća

### 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:
* FZ-1 - Sustav će omogućiti samo autentificiranim korisnicima pristup
* FZ-2 - Sustav će omogućiti korisnicima da odaberu hoće li koristiti pretplatu
* FZ-3 - Sustav će omogućiti korisniku odabir paketa pretplate
* FZ-6 - Sustav će omogućiti liječnicima pristup podatcima povijesti bolesti korisnika
* FZ-8 - Sustav će omogućiti unos osobnih podataka korisnika
U narednim verzijama planirana je realizacija ostalih zahtjeva:
* FZ-4 - Sustav će omogućiti studentima 10% popusta uz presliku važeće iksice
* FZ-5 - Sustav će omogućiti pacijentu ispis svih pregleda na kojima je bio
* FZ-7 - Sustav će omogućiti ispis izvještaja svih korištenih usluga izvan paketa

## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
NFZ-1 - Sustav će interakciju s korisnikom provoditi putem grafičkih sučelja
### 4.2. Performanse softvera
NFZ-2 - Sustav će korisniku biti dostupan 24 sata na dan 365 dana u godini
### 4.3. Ostalo
Nema dodatnih nefunkcionalnih zahtjeva.
## 5. SKICE ZASLONA
### 5.1 Skica zaslona za prijavu u sustav
[![prijava u sustav telemedicina drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/5d562b34-b5b8-48ff-95f4-2a283d92571b)](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/5d562b34-b5b8-48ff-95f4-2a283d92571b)

### 5.2. Skica zaslona za prikaz korisnika osiguranja
[![ispiskorisnika drawio](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/47026aff-d1df-44e4-99fe-680625d64496)](https://github.com/foivz/pi2024-zadace-rmarkovic22/assets/162365778/47026aff-d1df-44e4-99fe-680625d64496)





