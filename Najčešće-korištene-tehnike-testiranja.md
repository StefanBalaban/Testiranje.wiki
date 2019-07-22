# Testiranje string-ova
Kada testiramo stringove ako želimo specifičan slučaj koristit ćemo Is.EqualTo(“String”) metodu.
Ako želimo generalnije slučaje onda koristimo Does klasu sa StartWith, EndWith i Contains metodama.

Ove metode su case sensitive, da vršimo provjeru stringa koja nema veze sa velikim i malim slovima koristimo .IgnoreCase.
# Testiranje kolekcija
U jednoj test metodi možemo imati više poziva na Assert klasu.

Za kolekcije sa Assert.That() metodom imamo 5 caka za testiranje:
- Is.Not.Empty - provjera da kolekcija nije prazna
- kolekcija.Count(), Is.EqualTo(veličina) - provjera specifične veličine kolekcije
- Is.EquivalentTo(new Kolekcija() { // članovi}) - provjera specifičnih elemanata kolekcije
- Is.Ordered - provjera da li je kolekcija uređena
- Is.Unique - provjera da kolekcija ima samo jedinstvene elemente
# Provjera return tipa metode
Kada imamo metodu koja vraća podklasu od klase definisane u potpisu metode koristimo ili .Is.TypeOf<Tip>() ili Is.InstanceOf<Tip>() metode.

TypeOf metoda provjera da li je striktno tip koji joj je proslijeđen a InstanceOf gleda da li je taj tip ili neka klasa koja nasljeđuje taj tip.
# Testiranje void metoda
Void metoda obično mijenja stanje nekog podatka ili poziva neki event, to su komandne funkcije.
## Izmjena stanja atributta
Ako void metoda mjenja atribut klase onda testiramo da li stanje atributa odgovara očekivanom. 
## Provjera da li se desio exception tokom izvršenja
Da provjerimo da li se desio exception tokom izvršenja jedne metode koristimo delegat i Throws klasu u Assert.That metodi.
Assert.That( () => klasa.Metod(), Throws.Exception)
## Provjera da li je pozvan neki event
Testiranje eventa se svodi na to da instanciramo klasu koja sadrži event i na event subscribe-amo lambda metodu.
Da znamo da li je event pozvan, u Arrange dijelu testa deklarišemo neku varijablu koju bi event izmjenio kad bi bio pozvan. U lambdi koju smo subscribe-ali na event napišemo liniju koda koja će izmjeniti tu varijablu pri pozivu eventa
U Act dijelu testa pozovemo event a u Assert dijelu provjerimo da li je varijabla iz Arrange dijela izmjenjena.
# Testiranje privatnih metoda
Privatne metode se ne testiraju jer bi one trebale biti detalji implementacije jedne klase.

Ako se desi da imamo privatne metode koje pozivaju privatne metode i tako lanac privatnih metoda, onda je bolje da te metode sklonimo u zasebnu klasu. 
Na ovaj način ćemo moći testirati te metode i onda ih možemo iskoristit u drugi klasama.
# Code coverage alat
Ovakav alat nam govori da li smo testirali sve moguće ishode jedne metode.
Dolazi uz Visual Studio Enterprise.
