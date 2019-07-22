# Karakteristike dobrih unit testova
- Bitni kao i kod koji se piše
- Čisti, čitljivi i održljivi
- Ne sadrže logiku
- Izolirani od ostalih testova
- Nisu ni previše specifični ni previše opšti
## Šta testirati a šta ne testirati
Testiraju se rezultati funkcija. Te funkcije su query-i i komande.
Ne treba testirati mogućnosti koje dolaze uz programski jezik nit mogućnosti od library-a trećeg lica.
## Kako imenovat i organizovat testove
Svaki projekat zahtjeva dva projekta za testiranje, jedan za unit testove a drugi za integration testove. Integration testovi su spori i njih rjeđe pokrećemo

Unutar projekta za testiranje klase bi trebale biti organizovane isto kao i u projektu koji testiramo.
Svaka klasa iz projekta zahtjeva test klasu. Ako imamo metodu sa puno različitih ishoda onda možemo napraviti zasebnu klasu za tu metodu.

Testovi bi trebali biti imenovan na sljedeći način:
[Klasa]Tests
A test metode:
[Metoda]_[Slučaj]_[Ishod slučaja]
## Osnovni pojmovi
Kada testiramo metodu, broj testova bi trebao biti jedna ili veći od broja ishoda koja metoda može da pruži.

Parametri koje koristimo za testiranje trebaju biti što jednostvaniji, primjer integeri 0, 1 i 2 za integer parametre metode.
### Black-box testiranje
Kada testiramo metod prva stvar što uradimo je da napišemo prazne test metode za sve moguće ishode, na ovaj način ćemo izbjeći da fulimo test metodu za nekih ishod.

Koji ishode imamo možemo saznati gledajući namjenu metode i parametre koje prima, pri tom zanemarivajući implementaciju metode. U tom slučaju metoda je kao crna kutija (black-box).
### SetUp atribute
Ako imamo polje koje se koristi u više test metoda, pametno je napisati void metodu sa SetUp atribute koja će instancirati to polje.
Prije poziva svake test metode metoda sa SetUp atribute će biti pozvana.
### TearDown atribute
Kod integration testiranja koristimo TearDown atribute da izbrišemo neke podatke koje smo stvorili u bazi.
### Parameterized testovi
Kada testiramo metode sa istim brojem parametara možemo koristiti TestCase atribute.

Umjesto više sličnih test metoda napišemo samo jednu sa parametrima koje šaljemo kao ulaz i parametrom koji očekujemo kao rezultat tog testiranja.
Iznad metode stavimo TestCase atribute i stvarne parametre.
### Ignore atribute
Ako tokom razvijanja aplikacije može se desiti da izmjenimo kod tako da neka test metode prestane raditi onako kako smo je prvobitno zamislili

U ovom slučaju umjesto brisanje test metode stavimo Test atribute iznad nje sa porukom zašto smo odlučili da je ignorišemo.
### Vjerodostojni testovi
Jedan način da pišemo vjerodostojne testove je da koristimo test driven princip pisanja koda.

Drugi način je da, kada uspješno testiramo metodu koja je već napisana, izmjenimo implementaciju metode koju testiramo da nam test, koji je uspješno izvršen, faila.

