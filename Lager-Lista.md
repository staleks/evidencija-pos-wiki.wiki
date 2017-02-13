Jos jedna od znacajnih stvari u `evidencija-pos` platformi je podrska za lager (inventar).

Vremenom smo primetili da servisi imaju neke delove na stanju, bilo da su kupljeni unapred ili su ti delovi nastali kao posledica otkupa telefona koji nisu mogli da se poprave a neki delovi su se mogli iskoristiti.

Iz tog razloga odlucili smo da pruzimo mogucnost za vodjenja lagera, kako bi radnik na prijemu i/ili serviser
odmah znao kojim delovima servis raspolaze, a sve u cilju sto preciznije potvrde koliko ce neka popravka trajati.

Vodjenje lager liste, zbog jednostavnije pretrage i manipulacije delovima i sklopovima, podelili smo na:

## Kategorija proizvoda

Do funkcije programa za vodjenje kategorije proizvoda dolazite tako sto cete na pocetnoj strani, u meniju "Katalog", izabrati "Kategorije proizvoda". Pogledati sliku ispod.

![Kategorije Proizvoda Pocetna](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-01.png)

**NAPOMENA:** Lager lista je jos u fazi testiranja, te ista mozda nije dostupna svim korisnicima. Za vise detalja potrebno je obratiti se tehnickoj podrsci na info@evidencija-pos.com


Nakon toga ce vam se pojaviti lista vec unetih kategorija (ili prazna lista ukoliko nema definisane ni jedne kategorije). Pogledati sliku ispod.

![Kategorije Proizvoda Lista](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-02.png)

Kategorije proizvoda predstavljaju deljeni resurs izmedju svih servisa. Sve u cilju prevencije da se slicni podaci bespotrebno dupliraju. Recimo kategorija "Zastitna stakla", bice kategorija koja je deljena medju svim servisima. Iz tog razloga, promena kategorije i brisanje iste nece biti moguca (da ne bi servisi uticali na rad jedni drugima).
Ukoliko vam vas proizvod ne odgovara ni jednoj ponudjenoj kategoriji uvek cete biti u mogucnosti da definisete novu kategoriju koja bi bila specificna samo za vas.

Takodje obratite paznju da ce definisanje "Kategorija proizvoda" i samih "Proizvoda" biti omoguceno samo korisnicima aplikacije koji imaju pristup sa role-om "VLASNIK" ili "MANAGER".
Odrzavanje ove liste pada najvise na teret osoboma koji znaju sta rade i kako hoce da organizuju ove liste.

Sama "Lager lista", odnosno kolicina nekog proizvoda na lageru ce biti moguca za sve korisnike.

Unos nove kategorije proizvoda se obavlja unosom naziva kategorije.
![Kategorije Proizvoda Unos](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-03.png)

Nakon unosa potrebno je pritisnuti dugme "Sacuvaj" i time ce nova kategorija biti sacuvana.
Obratite paznju da ce vas program upozoriti ukoliko unesete kategoriju istog imena. Dupliranje imena kategorije nije dozvoljeno.

## Proizvod

Do funkcije programa za vodjenje proizvoda dolazite tako sto cete na pocetnoj strani, u meniju "Katalog", izabrati "Proizvodi". Pogledati sliku ispod.

![Proizvod Pocetna](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-11.png)

Nakon sto se stranica otvori, sa leve strane se nalazi spisak definisanih kategorija. Lista predstavlja listu koja je definisana kao deo "Kategorije proizvoda". Po ucitavanju uvek ce biti izabrana prva sa liste kategorija.
Sa desne strane se nalazi lista proizvoda.
Ono sto smo smatrali bitnim da bude u tabelarnom prikazu su:
- INTERNI KOD/BARCODE
- NAZIV
- DOBAVLJAC,
- ULAZNA CENA
- IZLAZNA CENA i
- STATUS

Pogledati sliku ispod.
![Proizvod Filtered 1](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-12.png)

Ukoliko izaberete sa leve strane neku drugu kategoriju, tako ce se i lista proizvoda sa desne strane promeniti i reflekotovati izbor. Pogledati sliku ispod.
![Proizvod Filtered 2](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-13.png)

Proizvod sam po sebi ima vise detalja od prikazanih. Za jedan proizvod moze da se definisu sledeci parametri:
- KATEGORIJA - kojoj proizvod pripada
- NAZIV
- INTERNA SIFRA
- BARCODE
- OPIS
- ULAZNA CENA
- IZLAZNA CENA
- DOBAVLJAC
- NAPOMENA

Pogledati sliku ispod.
![Proizvod Unos](https://github.com/staleks/evidencija-pos-wiki/blob/master/lager-lista-14.png)

## Lager lista