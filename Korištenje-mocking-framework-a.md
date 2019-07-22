Kada unit testamo klase koje komuniciraju sa nekim eksternim dependency-em tipa baza podataka moramo prvo razdvojiti tu klasu od eksternog dependency-a

To znači da metode za komunikaciju sa bazom (u ovom slučaju) deklarišemo u interface-u i onda implementiramo klasu za taj interface.
Zbog interface-a sad možemo koristit i test double odnosno mock klasu koja će također implementirati ovaj interface ali neće imati dodira sa eksternim dependncy-em

I zadnja stvar što radimo jeste da prvobitnu klasu, koja će sada koristit implementaciju interface-a za komnukaciju sa eksternim dependency-em, izmjenimo tako da instancira taj interface kroz dependency injection.
Na ovaj način tokom testiranja toj klasi proslijedimo test double putem dependency injection-a.

Za test double možemo sami deklarisati klasu koja implementira interface ali bolje je koristiti mocking framework kao Moq.
# Moq
Moq je framework za test double-ove odnosno mock-ove. Dodamo ga kao NuGet paket našem testnom projektu.

Radi tako što ga u arrange dijelu testa instanciramo, davajući mu interface, kao tip.
Nakon instanciranja možemo mu deklarisati metode od interface-a kojeg implementira.

Deklarisanje implementirane metode na Moq objektu radimo sa .Setup() metodom kojom putem lambde proslijeđujemo sami Moq objekat i na njemu deklarišemo parametar na metodu koju implementira sa interface-a.
Sa .Returns() metodom deklarišemo očekivanu povratnu vrijednost iz implementirane metode.

# Interaction testiranje
Prateći gore definisani pattern sa dependency injection i Moq framework-om, možemo implementirati testove interakcjie.

Ovi testovi provjeravaju da li je metoda mock klasu pozvana sa odgovarajućim parametrom.
Na Moq objekat pozivamo .Verify() metodu kao što i radimo sa Setup() metodom. To nam je ujedno i assert dio testa.
