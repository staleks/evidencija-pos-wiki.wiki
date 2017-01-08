# Glavna strana

Nakon sto se korisnik uspesno ulogovao, prikazuje se "Glavna" stranica koja ima slican izgled (u zavisnosti od kolicine podataka) kao na sledecoj slici:

![Glavna strana](https://github.com/staleks/evidencija-pos-wiki/blob/master/user_guide_004.png)

## Sekcije na glavnoj strani

Glavna strana je podeljena na nekoliko segmenata. Podelu mozete videti na sledecoj slici
![Sekcije glavne strane](https://github.com/staleks/evidencija-pos-wiki/blob/master/user_guide_015.png)

Primetne su sledece sekcije:
- OPSTE INFORMACIJE
- IZBOR DANA
- SPISAK RADNIH NALOGA ZA IZABRANI DAN
- OPSTE FINANSIJE
- RADNI NALOZI PO SERVISERU

**OPSTE INFORMACIJE**

Ovo su informacije od opsteg znacaja. Sadrze informaciju o ukupnom broju:
- Proizvodjaca
- Modela 
- Komitenata i
- Radnih naloga

Svaki od ovih brojeva takodje predstavlja i link ka spisku pomenutih entiteta. To znaci da ako bi ste kliknuli na broj "Komitenata" u sistemu ucitala bi Vam se strana sa Komitentima koje ste uneli.

**IZBOR DANA**

Kako se sva evidencija obavlja u toku jednog dana, ovo predstavlja brzi pregled servisnih naloga koje ste ili
uneli/otvorili u toku dana i/ili ste neke naloge od prethodnih naloga menjali u toku danasnjeg dana.
Promena moze biti bilo koje vrste: odredili ste cenu kostanja, odabrali ste servisera koji radi na nalogu i, sto je najcesci slucaj, izdajete popravljeni telefon komitentu (musteriji) i bitno je da vam taj iznos za naplatu
udje u finansijski izvestaj za dan izdavanja.

Takodje izborom dana mozete se brzo prebaciti na bilo koji drugi dan, ukoliko znate da je odredjeni nalog izdat/obradjen za neki drugi dan.

Izbor dana se vrsi preko kalendar komponente koji stoji pored polja za datum.

![Izbor dana](https://github.com/staleks/evidencija-pos-wiki/blob/master/user_guide_016.png)


**SPISAK RADNIH NALOGA ZA DAN**

Spisak radnih naloga za izabrani dan je dat u tabelarnoj formi. Informacije koje mozete odmah da vidite iz ove tabele su:

- BROJ RADNOG NALOGA - dat je u formi KOD_SERVISA, broj naloga u mesecu, mesec i godina. Npr. DEM-1/1/2017.
DEM - je kod servisa, svaki servis ima svoj kod
1/1/2017 - prvi nalog u mesecu Januaru 2017. godine

- VREME - Kada kreirate nalog, dan i vreme momenta kreiranja ostaje zapamceno u sistemu za taj radni nalog.
Takodje vreme poslednje promene na radnom nalogu se pamti. Ukoliko se ova dva vremena razlikuju, onda ce vam biti prikazana oba vremena (kao sto je prikazano na slici).

- S/N (IMEI) - Kao sto vec znate, telefon je u vecini slucajeva jedinstveno odredjen svojim IMEI brojem. Iz tog razloga je bitno sacuvati i prikazati i ovu informaciju u servisnom nalogu.

- KOMITENT - Prezime i ime ili naziv kompanije Vase musterije

- MODEL - Proizvodjac i naziv modela telefona (npr. proizvodjac: LG, model: Nexus 5)

- KVAR - kratak opis kvara koji vam musterija saopstava kada ostavlja telefon. Ta informacija posle pomaze serviseru pri preciznom lociranju problema koji treba otkloniti

- SUMA - sumu cine tri informacije - UKUPNO, DELOVI i ZARADA. Ukupno je krajnja cifra koja treba biti naplacena musteriji, delovi je fiksna cifra koju ste morali potrositi na delove koje ste potrosili pri izvrsenju popravke i na kraju ZARADA je cena rada servisera tzv. "cena za ruke".

- STATUS - oznacava status radnog naloga. Sistem prepoznaje nekoliko statusa o kojima ce biti reci malo kasnije.


**FINANSIJSKI PREGLED**

Ova sekcija je trenutni graficki prikaz finansijskog stanja za izabrani dan. 
Informacije koje pruza su:
- kolika je ocekivana naplata
- kolika je ostvarena naplata.

Takodje ostvarena naplata je segmentirana na: ZARADU i DELOVE.


**URADJENO PO SERVISERU**

Jos jedan graficki prikaz o uradjenim servisnim nalozima po serviseru. Ovaj graficki prikaz je isto segmentiran po uradjenom, zaradi i delovima.

