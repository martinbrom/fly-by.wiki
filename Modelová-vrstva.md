# Modelová vrstva

## Navigace
* [Užitečné informace](#Užitečné-informace)
* [Aircraft](#aircraft)
* [AircraftAirport](#aircraftairport)
* [AircraftImage](#aircraftimage)
* [AirportModel](#airport)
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
* ```cost``` - Cena na provoz letadla v Českých korunách na km

### Relace
* AircraftAirport - nevyužívá se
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

***
## Airport

***
## Order

***
## Route