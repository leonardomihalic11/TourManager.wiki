# Specifikacija softverskih zahtjeva za TourManager

## 1. UVOD
### 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen upravljanju turističkih tura u okolici grada Varaždina. Svrha ovog dokumenta je jasno opisati zahtjeve koje novi softverski sustav mora zadovoljiti kako bi ispunio potrebe naručitelja te krajnjih korisnika sustava. Također, dokument služi kao temelj projektiranja, implementacije i testiranja softverskog rješenja. Dokument je namijenjen projekt menadžeru (studentu) koji izrađuje softversko rješenje i turističkoj organizaciji (profesoru) kao naručitelju istog.

Sama struktura dokumenta temelji se na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.
### 1.2. Opseg
Problemska domena kojom se rješenje bavi vezana je uz organizaciju turističkih tura, upravljanje rezervacijama, praćenje popunjenosti tura te evidenciju prihoda. Trenutačno se svi podaci vode ručno ili putem jednostavnih tablica što često dovodi do dvostrukih rezervacija, prekoračenja kapaciteta pojedinih tura ili nepreglednog praćenja broja prijavljenih osoba. Osim toga, otežano je praćenje prihoda i popunjenosti tura prilikom velikih gužvi tijekom sezone. Stoga, softversko rješenje će se upotrebljavati u kontekstu interne uporabe u turističkoj agenciji, na uredskim računalima zaposlenika kao desktop aplikacija. Naziv softverskog rješenja je TourManager, a kako se radi o potpuno novom rješenju biti će verzije 1.0. 

Softver će omogućiti evidenciju turističkih tura, a za svaku će se turu moći evidentirati naziv ture, datum i vrijeme održavanja, trajanje, cijena po osobi i maksimalan broj sudionika. Softver će također omogućiti dodavanje, izmjenu i brisanje tura, unos i pregled rezervacija, evidentiranje osnovnih podataka o klijentima i broja prijavljenih osoba te kontrole kapaciteta pojedine ture. Osim toga, softver će omogućiti pregled prihoda po pojedinoj turi i ukupnih prihoda u određenom razdoblju te će podržavati različite razine pristupa zaposlenika.

Softver neće služiti kao platforma za online rezervacije turista, za web prodaju suvenira, za online plaćanje turističkih tura niti za upravljanje cjelokupnim poslovanjem turističke agencije.

Primjena novog softvera donosi mnoge dobrobiti, poput smanjenja mogućnosti pogrešaka pri rezerviranju, jednostavniju organizaciju turističkih tura te omogućuje bolji pregled poslovanja agencije. 
### 1.3. Definicije, akronimi i skraćenice
* Desktop aplikacija - softversko rješenje koje se razvija ovim projektom i koje zaposlenici koriste na uredskim računalima za upravljanje rezervacijama, turističkim turama i drugim mogućnostima softvera.
* Korisnik sustava - zaposlenik turističke agencije koji koristi desktop aplikaciju (softver).
* Uredsko okruženje - radno okruženje turističke agencije u kojem zaposlenici koriste uredska računala za pristup softverskom rješenju.
### 1.4. Reference
1. „830-1998 - IEEE Recommended Practice for Software Requirements Specifications.“ IEEE,1998. [Online]. Available: [[(https://ieeexplore.ieee.org/document/720574)](url)]
2. Dokument opisa korisničkih zahtjeva: „Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina“ 
### 1.5. Struktura dokumenta
U poglavlju 2 općenito opisujemo naše softversko rješenje na način da prvo opisujemo perspektivu proizvoda, točnije proizvod stavljamo u kontekst i opisujemo odnos s drugim povezanim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Nakon toga opisujemo funkcije proizvoda na način da navodimo one glavne koje naše softversko rješenje treba sadržavati, a da pritom ne ulazimo u detalje svake od tih funkcija. Zatim opisujemo korisnike za koje očekujemo da će koristiti naše softversko rješenje te navodimo njihove karakteristike. Nadalje navodimo sva moguća ograničenja na koja softversko rješenje može naići (sigurnosna, zakonska, hardverska i slično) te pretpostavke i ovisnosti koje mogu utjecati na naše softversko rješenje. Na kraju dodajemo ostale aspekte problemske domene i budućeg softverskog rješenja za koje smatramo da su bitni.

U poglavlju 3 definiramo funkcionalne zahtjeve softverskog rješenja na način da dizajnerima i programerima damo dovoljno detalja za osmišljavanjem i realizacijom rješenja, te testerima da osmisle testne slučajeve.

U poglavlju 4 definiramo nefunkcionalne zahtjeve softverskog rješenja koji obuhvaćaju izgled softvera, upotrebljivost softvera, performanse softvera, izvođenje softvera i okruženje te sigurnost i privatnost.

U poglavlju 5 vizualiziramo način interakcije korisnika sa softverskim rješenjem na način da skiciramo grafičko korisničko sučelje.
## 2. OPĆENITI OPIS
### 2.1. Perspektiva proizvoda
Softversko rješenje TourManager samostalno je softversko rješenje koje služi kao zamjena postojećem sustavu koji se temelji na ručnom uvođenju podataka i korištenju jednostavnih tablica. Softversko rješenje biti će u obliku desktop aplikacije, a koristit će se na uredskim računalima zaposlenika agencije. Softversko rješenje biti će dostupno na računalu s instaliranim operacijskih sustavom čije će se osnovne funkcije pohrane podataka, pristupa datotekama i slične moći koristiti od strane softverskog rješenja, stoga softversko rješenje nema potrebu za izravnim korištenjem hardverskih i komunikacijskih tehnologija.
### 2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja TourManager od softvera očekuju sljedeće mogućnosti:
* Ograničavanje pristupa sustavu prema razini ovlasti zaposlenika.
* Unos, izmjena i brisanje podatak o turističkim turama.
* Vođenje i pregled rezervacija pojedine ture.
* Evidentiranje osnovnih podataka o klijentima i broja prijavljenih osoba.
* Praćenje popunjenosti i raspoloživog kapaciteta tura.
* Pregled prihoda i popunjenosti turističkih tura.
### 2.3. Karakteristike korisnika
Korisnici koji će se koristiti softverskim rješenjem TourManager su zaposlenici turističke agencije. S obzirom na različitu ulogu u agenciji, korisnici će imati i različitu razinu prava pristupa na softverskom rješenju. Imamo dvije vrste korisnika: organizatori tura i zaposlenici za rad s klijentima. Organizatori tura imati će veće ovlasti jer će moći upravljati turama, imati će pregled prihoda i pratiti popunjenost, dok će zaposlenici za rad s klijentima softversko rješenje koristiti za unos i pregled rezervacija te će evidentirati podatke o klijentima. Svaki će korisnik za prijavu u sustav morati upisati svoje podatke, a od korisnika se očekuje osnovna računalna pismenost.
### 2.4. Ograničenja
Budući da softversko rješenje TourManager raspolaže s privatnim podacima klijenata, potrebno je osigurati da samo ovlaštene osobe (zaposlenici) imaju pristup tim podacima te je potrebno osigurati kvalitetnu razinu zaštite baze podataka korisnika i klijenata kako ih nitko ne bi mogao zloupotrijebiti. S obzirom na problemsku domenu i karakteristike rješenja, nije uočeno postojanje dodatnih ograničenja: ne radi se o sigurnosno kritičnoj domeni; interakcija s drugim sustavima nije izravna i ne utječe u značajnoj mjeri na razvoj samog softverskog rješenja; hardverske karakteristike današnjih računala su više nego dovoljne za rad sa softverom. Od izvođača se očekuje da razvoj softverskog rješenja bude u skladu s dobrim praksama struke, pri čemu naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade. 
### 2.5. Pretpostavke i ovisnosti
Način organizacije turističkih tura, evidentiranja rezervacija i praćenja prihoda unaprijed je definiran i ne očekuju se značajne promjene tijekom izrade softverskog rješenja TourManager. Osim toga, ne očekuju se promjene u odabranoj tehnologiji niti promjene u zakonskoj regulativi koje bi mogle utjecati na razvoj softverskog rješenja.
### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.
## 3. FUNKCIONALNI ZAHTJEVI
Identifikator | FZ-1
---|---
Zahtjev | Sustav će omogućiti pristup samo autentificiranim korisnicima.
Obrazloženje| TourManager mora ograničiti pristup samo autentificiranim korisnicima.
Način provjere | Nakon što korisnik unese ispravne korisničke podatke moći će uspješno pristupiti aplikaciji. Nakon što korisnik unese neispravne korisničke podatke, pristup aplikaciji biti će mu onemogućen.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-2
---|---
Zahtjev | Sustav će omogućiti unos turističke ture.
Obrazloženje| Zaposlenici trebaju moći evidentirati osnovne podatke o svakoj turi agencije, uključujući naziv ture, datum i vrijeme održavanja, trajanje, cijenu po osobi i maksimalan broj sudionika.
Način provjere | Nakon unosa svih potrebnih podataka, nova turistička tura mora biti spremljena u sustav i prikazana u evidenciji tura.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-3
---|---
Zahtjev | Sustav će omogućiti prikaz popisa turističkih tura.
Obrazloženje| Zaposlenicima je potreban pregled svih evidentiranih tura zbog organizacije rada.
Način provjere | Otvoriti prikaz turističkih tura i provjeriti prikazuje li sustav popis svih evidentiranih tura.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-4
---|---
Zahtjev | Sustav će omogućiti izmjenu podataka o turističkoj turi.
Obrazloženje| Potrebno je ažurirati podatke o turi kada dođe do promjene termina, trajanja, cijene ili kapaciteta.
Način provjere | Izmijeniti podatke postojeće ture i provjeriti prikazuje li sustav ažurirane podatke.
Prioritet [1-3] | 2
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-5
---|---
Zahtjev | Sustav će omogućiti brisanje turističke ture.
Obrazloženje| Potrebno je ukloniti ture koje više nisu aktivne.
Način provjere | Obrisati odabranu turu i provjeriti prikazuje li se obrisana tura u popisu tura.
Prioritet [1-3] | 3
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-6
---|---
Zahtjev | Sustav će omogućiti unos nove rezervacije za turističku turu.
Obrazloženje| Vođenje rezervacija jedna je od osnovnih funkcija sustava.
Način provjere | Unijeti novu rezervaciju za odabranu turu i provjeriti prikazuje li se rezervacija u evidenciji rezervacija.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-7
---|---
Zahtjev | Sustav će omogućiti izradu izvještaja o ukupnim prihodima za zadano vremensko razdoblje.
Obrazloženje| Agenciji je potreban pregled ukupnih prihoda ostvarenih u odabranom vremenskom razdoblju radi praćenja poslovanja.
Način provjere | Odabrati vremensko razdoblje i provjeriti generira li sustav izvještaj o ukupnim prihodima za odabrano razdoblje.
Prioritet [1-3] | 2
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-8
---|---
Zahtjev | Sustav će omogućiti prikaz postotka popunjenost turističke ture.
Obrazloženje| Zaposlenicima je potreban statistički prikaz popunjenosti turističke ture radi planiranja i kontrole rezervacija.
Način provjere | Odabrati turističku turu i provjeriti prikazuje li sustav postotak popunjenosti odabrane ture.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-9
---|---
Zahtjev | Sustav će omogućiti prikaz popisa rezervacija za odabranu turističku turu.
Obrazloženje| Zaposlenicima je potreban pregled svih evidentiranih rezervacija za pojedinu turu radi organizacije i kontrole prijava.
Način provjere | Odabrati turističku turu i provjeriti prikazuje li sustav popis svih rezervacija povezanih s odabranom turističkom turom.
Prioritet [1-3] | 2
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-10
---|---
Zahtjev | Sustav će omogućiti prikaz broja slobodnih mjesta za odabranu turističku turu.
Obrazloženje| Zaposlenicima je potreban točan podatak o preostalom kapacitetu ture pri zaprimanju novih rezervacija.
Način provjere | Odabrati turističku turu i provjeriti prikazuje li sustav broj slobodnih mjesta za odabranu turističku turu.
Prioritet [1-3] | 1
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

Identifikator | FZ-11
---|---
Zahtjev | Sustav će omogućiti odjavu zaposlenika iz aplikacije.
Obrazloženje| Potrebno je omogućiti siguran završetak rada korisnika u sustavu.
Način provjere | Prijaviti zaposlenika u sustav, odabrati funkciju odjave i provjeriti vraća li sustav korisnika na početni zaslon za prijavu.
Prioritet [1-3] | 2
Izvor/Porijeklo | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi s najvećim prioritetom. To uključuje:
* FZ-1 - Sustav će omogućiti pristup samo autentificiranim korisnicima.
* FZ-2 - Sustav će omogućiti unos turističke ture uz evidentiranje naziva ture, datuma i vremena održavanja, trajanja, cijene po osobi i maksimalnog broja sudionika.
* FZ-3 - Sustav će omogućiti prikaz popisa turističkih tura.
* FZ-6 - Sustav će omogućiti unos nove rezervacije za turističku turu.
* FZ-8 - Sustav će omogućiti prikaz postotka popunjenost turističke ture.
* FZ-10 - Sustav će omogućiti prikaz broja slobodnih mjesta za odabranu turističku turu.

U narednim verzijama planirana je realizacija  ostalih zahtjeva:
* FZ-4 - Sustav će omogućiti izmjenu podataka o turističkoj turi.
* FZ-5 - Sustav će omogućiti brisanje turističke ture.
* FZ-7 - Sustav će omogućiti izradu izvještaja o ukupnim prihodima za zadano vremensko razdoblje.
* FZ-9 - Sustav će omogućiti prikaz popisa rezervacija za odabranu turističku turu.
* FZ-11 - Sustav će omogućiti odjavu korisnika (zaposlenika) iz aplikacije.
## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
NFZ-1 - Sustav će u interakciji s korisnikom biti preko grafičkog sučelja.

NFZ-2 - Sustav će koristiti jednostavan pregled i vizualni stil grafičkog sučelja.
### 4.2. Upotrebljivost softvera
NFZ-3 - Sustav će smanjiti mogućnost pogrešaka pri unosu podataka o turističkim turama i rezervacijama.
### 4.3. Performanse softvera
NFZ-4 - Sustav će prikazati popis turističkih tura i pripadajućih rezervacija u roku od najviše 2 sekunde.
### 4.4. Izvođenje softvera i okruženje
NFZ-5 - Sustav će raditi na uredskim računalima s instaliranim operacijskim sustavom Windows 10 ili novijim.
### 4.5. Sigurnost i privatnost
NFZ-6 - Sustav će omogućiti pristup podacima o klijentima samo ovlaštenim zaposlenicima turističke agencije.
### 4.6. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.
## 5. SKICE ZASLONA
### 5.1. Skica zaslona za Prijavu u sustav
<img width="1400" height="900" alt="01_prijava" src="https://github.com/user-attachments/assets/f2744e32-c5f4-43e7-855b-f32f6e863c68" />

### 5.2. Skica zaslona za Početni zaslon sustava
<img width="1400" height="900" alt="02_pocetni_zaslon" src="https://github.com/user-attachments/assets/8de64b2a-87d8-4fec-8339-86090ec6f805" />

### 5.3. Skica zaslona za Pregled turističkih tura
<img width="1400" height="900" alt="03_pregled_tura" src="https://github.com/user-attachments/assets/26c5c7f8-1a49-450e-b7d8-1edfe79e8b57" />

### 5.4. Skica zaslona za Unos nove ture
<img width="1400" height="900" alt="04_unos_ture" src="https://github.com/user-attachments/assets/967ef0b0-79e6-4406-81fb-0e24946156a9" />

### 5.5. Skica zaslona za Pregled rezervacija
<img width="1400" height="900" alt="06_pregled_rezervacija" src="https://github.com/user-attachments/assets/17eae2a8-0ed4-4f26-876c-4f0344646a17" />

### 5.6. Skica zaslona za Unos rezervacije
<img width="1400" height="900" alt="05_unos_rezervacije" src="https://github.com/user-attachments/assets/1bc8e98d-250c-4b76-a690-692883fff70c" />

### 5.7. Skica zaslona za Izvještaj i statistiku
<img width="1400" height="900" alt="07_izvjestaji_statistika" src="https://github.com/user-attachments/assets/bbc50cc7-7e59-43f4-9c9d-5d1419c474e6" />

### 5.8. Skica zaslona za Izvještaj o prihodima
<img width="1448" height="1086" alt="izvještaj o prihodima" src="https://github.com/user-attachments/assets/31b7745d-a0df-46b0-a3e8-0dd66448a387" />

