
![baza_asp2](https://github.com/tesictesic/luxury-watches-api/assets/95642543/9f2b1e5e-9c3a-4680-a43a-5174271e0dbe)


Ovo je jedan od nacina izgleda baze podataka za jednu normalnu prodavnicu satova i nakita.

-Sat: Svaki sat ima odredjeni brend, takodje sat moze da pripada i prema kome je namenjen( muski, zenski, unisex). Satovi takodje imaju specifikacije poput tipa ogrlice, da li je vodotporan, od cega je napravljen... Satovi takodje ne moraju da budu jednobojni, vec moze jedan sat da ima neke primarnu boju, takodje i boju koja se sadrzi na tom satu. Takodje prate se i cene satove, jer su podlozne promenama, pa mozemo da imamo uvid i u staru cenu i u novu i na osvonu toga ispisati korisiku neki popust.

-Korisnik: Ovde je korisnik definisan prema use case (slucajevi_koriscenja) ima mogucnost da radi odredjene stvari na sajtu. Sve njegove mogucnosti su se nalaze u tabeli UserUseCases.

-Korpa: Ovo je i glavna funkcionalnost na sajtu gde korisnik kada se uloguje ima pristup za narucivanje sata. Sve njegove porudzbine se upisuju tabelu i ostaju trajno zabelezene i uvek ce korisnik imati mogucnost da pregleda svoje narudzbine

U ovoj aplikaciji se takodje i cuvaju odredjene aktivnosti korisnika, kao sto su:
1) Pracenje svih aktivnosti korisnika na sajtu - UserUseCaseLog tabela
2) Svaka greska koja se desi u aplikaciji bice uocena i upisana u bazu podataka - ErrorLog tabela

Sve tabele su napravljene kroz Code First pristup, tako da imamo svaku migrafiju i konfiguraciju za svaku tabelu u kodu.