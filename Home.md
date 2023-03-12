|Rbr.|Naziv poglavlja      |Upute
|----|---------------------|-----
|2.  |Općeniti opis        |
|2.1.|Perspektiva proizvoda|Softversko rješenje je neovisno, ali je povezano sa ISVU sustavom preko kojeg se radi provjera o potpisima. Softversko rješenje treba imati bazu podataka pa se za to koristi Microsoft SQL. Korištenjem tablica u kojima bi se unosili bodovi ubrzale bi se i automatizirale radnje te kreiranje potrebnih izvještaja i evidencija.  Osim toga, koriste se i drugi alati i programi poput Visual Studio, PostgreSQL, a za operacijski sustav koristi se Microsoft Windows.
|2.2.|Funkcije proizvoda   |Softver ima sljedeće mogućnosti : * ograničenje pristupa evidenciji * redefiniranje elemenata praćenja i uvjeta * redefiniranje bodovne skale * evidencija studenata koji su upisali kolegij * skupni unos studenata * evidencija bodova za svakog studenta iz svih definiranih elemenata praćenja koja ima prikaz koji je nastavnik unio bodove * prijedlog ocjene studenta * popis studenata koji nisu ostvarili uvjete za potpis * prikaz detaljnih rezultata kontinuiranog praćenja za sve studente koji su ostvarili pravo na potpis
|2.3. |Karakteristike korisnika| Softversko rješenje će koristiti nastavnici koji će softver koristiti tijekom cijelog semestra. S obzirom da se radi o privatnim podacima potrebno ih je zaštititi pomoću ograničenog pristupa. Nastavnici će najviše koristiti unos studenata u sustav, unos njihovih bodova te evidencija o bodovima studenata pa se može reći da su i zbog toga te funkcije i prioritet. S obzirom na veliku količinu studenata, softver će se najviše koristiti na početku semestra prilikom unosa studenata u sustav te na kraju semestra kada se zaključuju ocjene iz kontinuiranog praćenja.
|2.4. |Ograničenja    | Podaci unutar softverskog rješenja moraju imati ograničen pristup tako da njima mogu upravljati samo nastavnici. Zbog povezanosti sa drugim sustavima, kao što je ISVU, softversko rješenje potrebno je prilagoditi.
|2.5. |Pretpostavke i ovisnost        | Ukoliko dođe do promjena zakonskih regulativa softver im se mora prilagoditi. Softver koristi API pa ga je potrebno ažurirati i prilagoditi ukoliko dođe do nove verzije API-ja.
|2.6.  |Ostalo  |-
|3.  |Funkcionalni zahtjevi        | Softver mora pružati zaštitu podataka. Pristup podacima kao što su bodovi studenata imaju samo nastavnici. Takva zaštita može se implementirati tako da se prilikom ulaska u evidencije i podacima korisnik mora prijaviti mailom, lozinkom te tokenom koji će dobiti svaki nastavnik i koji se automatski mijenja svakih sat vremena. Ukoliko dođe do promjena u vezi sa kolegijom ( novi elementi praćenja, uvjeti za ostvarivanje potpisa, nova bodovna skala ) nastavnik mora imati mogućnost da te promjene pohrani i u softver. Radi se o jednostavnom sučelju u kojem korisnik ima opcije dodavanja, brisanja ili mijenjanja tablica i njihovih opisa. Potrebno je kreirati evidenciju koja se odnosi na studente koji su upisali kolegij. U softveru se nalazi gumb "Studenti upisani u kolegij" koji korisniku daje .xlsx file u kojem se nalaze svi studenti upisani u kolegij. Potrebno je omogućiti skupni unos studenata u kolegij. Softver u svojem meniju ima opciju takvog unosa koji već ima gotovu strukturu, a korisnik treba samo upisati podatke studenta. Softver ima gumb "Evidencija bodova studenta" koji korisniku daje .xlsx file unutar kojeg se nalazi tablica koja sadrži: ime, prezime, JMBAG , mail studenta, elementi praćenja, ostvaren broj bodova na svakom od elementa praćenja, ukupnu sumu bodova, ime i prezime nastavnika koji je unio bodove, prijedlog ocjene studenta. Prema definiranim uvjetima koje je potrebno ostvariti za potpis kolegija softver na kraju semestra kreira tablicu u kojoj se nalaze svi studenti sa svojim imenom, prezimenom, mailom, JMBAG-om i razlogom zbog nisu ostvarili pravo na potpis. Softver mora imati i tablicu koja sadrži sve studente koji su ostvarili pravo na potpis sa njihovim podacima. Unutar te tablice potrebno je prikazati sljedeće: broj studenata koji su položili predmet preko kontinuiranog praćenja, prosječna ocjena, broj studenata koji su ostvarili ocjenu dovoljan, dobar, vrlo dobar i odličan, prosječan broj bodova koje su studenti ostvarili.

|Identifikator|       1        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti zaštićen pristup podataka koji će biti dostupan samo nastavnicima.      | 
|Obrazloženje| Zahtjev se odnosi prema potrebama zaštite osobnih i osjetljivih podataka.
|Način provjere| Zahtjev se provjerava prilikom ulaska u uvid u podatke tako da su podaci dostupni korisniku samo kada se uspješno prijavi sa svojim mailom, lozinkom i tokenom.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       2       |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti skupni unos studenata u kolegij.        | 
|Obrazloženje| Zahtjev se odnosi prema potrebama nastavnika da se omogući brži, skupni unos studenata u kolegij za lakše vođenje evidencije.
|Način provjere| Zahtjev se provjerava tako da se unese nekoliko studenata te se nakon unosa provjeri evidencija u kojoj se vidi jesu li novi studenti upisani ili ne. Ukoliko novi studenti nisu vidljivi, potrebno je popraviti ovu funkciju softvera.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       3        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti  redefiniranje elemenata praćenja, uvjeta i bodovne skale                                                        | 
|Obrazloženje| Zahtjev je potreban kako bi se u sustavu mogli ažurirati uvjeti kolegija,model praćenja i bodovna skala kolegija ukoliko se dogodi njihova promjena.
|Način provjere| Zahtjev se provjerava tako da se dodaju novi uvjeti kolegija i ažuriraju elementi modela praćenja.
|Prioritet [1-5]| 2 - bitan prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       4        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti  prikaz evidencije o upisanim studentima na kolegiju.                                          | 
|Obrazloženje| Zahtjev je potreban kako bi nastavnici imali automatiziranu i točnu evidenciju o studentima koji su upisali kolegij.
|Način provjere| Zahtjev se provjerava tako da se evidencija dobivena softverom usporedi sa točnom, prethodnom evidencijom koju su ručno izradili nastavnici.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       5        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti  prikaz statističkih podataka studenata.     | 
|Obrazloženje| Zahtjev je potreban kako bi nastavnici imali precizne i točne statistike i podatke o studentima na kolegiju. Ovim zahtjevom se prikazuje: broj studenata koji su upisali kolegij, broj studenata koji su ostvarili pravo na potpis, broj studenata koji nisu ostvarili pravo na potpis, broj studenata koji su položili kolegij preko kontinuiranog praćenja, prosječna ocjena, prosječan broj ostvarenih bodova.
|Način provjere| Zahtjev se provjerava tako da se podaci i statistika dobiveni od softvera usporede sa statistikom prethodnih godina koju su ručno izradili nastavnici.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       6        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti izradu izvještaja o ostvarenim bodovima studenata na svakom elementu praćenja.   | 
|Obrazloženje| Zahtjev je potreban kako bi nastavnici mogli voditi evidenciju o bodovima koji su studenti na teorijskim kolokvijima i zadaćama i kako bi mogli vidjeti na kojim elementima praćenja studenti najviše, odnosno najmanje ostvaruju bodove. Zahvaljujući takvoj evidenciji nastavnici mogu dodatno unaprijediti i prema potrebi promijeniti težinu, opširnost i zahtjeve u pojedinim elementima praćenja kako bi kolegij bio još bolji i kvalitetniji. 
|Način provjere| Zahtjev se provjerava tako da se izvještaj dobiven od softvera usporede sa izvještajima prethodnih godina koju su ručno izradili nastavnici.
|Prioritet [1-5]| 1 - najveći prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       7        |
|----|-------------------------|
|Zahtjev|Sustav predlaže ocjenu studenta prema definiranoj bodovnoj skali     | 
|Obrazloženje| Zahtjev je potreban kako bi nastavnici imali automatiziranu dodjelu ocjena prema ostvarenim bodovima studenta. Trenutna bodovna skala kolegija je: 0-49 ocjena 1, 50-60 ocjena 2, 61-75 ocjena 3, 76-90 ocjena 4, 91-100 ocjena 5. Ovim bi se zahtjevom nastavnicima dosta olakšao i ubrzao proces zaključivanja ocjena. Ovaj zahtjev daje samo prijedlog ocjene studenta koje nastavnik može promijeniti.
|Način provjere| Zahtjev se provjerava tako da se za studenta koji je ostvario određen broj bodova provjeri predložena ocjena te se tada ručno pokuša promijeniti ocjena.
|Prioritet [1-5]| 3 - srednje bitan prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 

|Identifikator|       8        |
|----|-------------------------|
|Zahtjev|Sustav će omogućiti  brisanje i dodavanje novih nastavnika  | 
|Obrazloženje| Zahtjev je potreban kako bi u budućnosti novi nastavnici na kolegiju dobili svoj profil kojim bi imali pristup evidenciji i podacima studenata te kako bi imali mogućnost upisa bodova. Ako bi nastavnici otišli sa kolegija, njihov profil je potrebno obrisati.
|Način provjere| Zahtjev se provjerava tako da se kreira novi profil nastavnika, provjeri mogućnost prijave u sustav i provjeri upis bodova studenta.
|Prioritet [1-5]| 4 - manje bitan prioritet
|Izvor/porijeklo| Korisnički zahtjevi za  Softver za evidenciju provedbe modela praćenja na kolegiju Programsko inženjerstvo 
                                                              
                                                              
                                                              
                                                              
