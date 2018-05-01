# Modelová vrstva

## Navigace
* [Užitečné informace](#Užitečné-informace)
* [Aircraft](#aircraft)
* [AircraftAirport](#aircraftairport)
* [AircraftImage](#aircraftimage)
* [Airport](#airport)
* [Order](#order)
* [Route](#route)

***
## Užitečné informace
Každý model od základu v Laravelu dědí funkčnost od ```Illuminate\Database\Eloquent\Model```.
V aplikaci se však mezi Laravel modelem a modelovou vrstvou nachází ještě abstraktní třída ```App\BaseModel```.
Tato třída umožnuje všem modelům využívat validaci pomocí ```Watson\Validating\ValidatingTrait``` a získat modely vytvořené za posledních X hodin pomocí query scope ```scopeNew()```. Interval pro výběr nových modelů je v konstantě ```NEW_INTERVAL```.

***
## Aircraft
### Obecný popis
Model představuje typ letadla v aplikaci, nikoliv jednotlivá letadla na letišti. 

### Atributy
* ```name``` - Název letadla, např. Antonov An-2
* ```range``` - Dolet letadla v celých km
* ```speed``` - Rychlost letadla v km/h
* ```cost``` - Cena na provoz letadla v Kč na km

### Relace
* AircraftAirport - všechna letadla tohoto typu, nevyužívá se
* Airport - ```airports()``` - všechna letiště, na kterých se tento typ letadla nachází
* AircraftImage - ```image()``` - letadlu přislušící obrázek

### Užitečné informace
* Model využívá ```SoftDeletes```.
* Metoda ```getDurationForDistance``` vrací čas v sekundách.

***
## AircraftAirport
### Obecný popis
Model představuje instanci určitého typu letadla na určitém letišti. Neobsahuje žádné další podstatné atributy kromě obou cizích klíčů.

### Atributy
Neobsahuje

### Relace
* Aircraft - ```aircraft()``` - příslušné letadlo
* Airport - ```airport()``` - příslušné letiště
* Order - ```orders()``` - všechny objednávky pro toto letadlo

### Užitečné informace
* Model využívá ```SoftDeletes```.
* Tabulka v databázi má nestandartní název: ```aircraft_airport_xref```.

***
## AircraftImage
### Obecný popis
Model představuje obrázek typu letadla.

### Atributy
* ```path``` - Unikátní cesta, kde je obrázek uložen
* ```description``` - Popis obrázku

### Relace
* Aircraft - ```aircrafts()``` - Všechny typy letadel s tímto obrázkem

### Užitečné informace
* Metoda ```saveFromRequest``` ukládá obrázky do složky ```storage/app/public/aircraft-images```. Pro správnou funkci je nutné mít složku ```storage/app/public``` propojenou se složkou ```public/storage```. Toho lze dosáhnout příkazem ```php artisan storage:link```.

***
## Airport
### Obecný popis
Model představuje instanci letiště.

### Atributy
* ```name``` - Název letiště
* ```lat``` - Zeměpisná šířka letiště
* ```lon``` - Zeměpisná délka letiště
* ```code``` - ICAO kód letiště

### Relace
* Aircraft - ```aircrafts()``` - všechny typy letadel, které se na tomto letišti nacházejí
* AircraftAirport - všechna letadla na tomto letišti, nevyužívá se
* Route - všechny trasy startující z tohoto letiště, nevyužívá se
* Route - všechny trasy končící na tomto letišti, nevyužívá se

### Užitečné informace
* Validace souřadnic využívá stejný regex jako validační pravidlo [RouteJson](https://github.com/martinbrom/fly-by/wiki/JSON-form%C3%A1t-trasy).

***
## Order
### Obecný popis
### Atributy
### Relace
### Užitečné informace

***
## Route
### Obecný popis
### Atributy
### Relace
### Užitečné informace