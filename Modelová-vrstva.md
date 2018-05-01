# Modelová vrstva

## Navigace
* [Aircraft](#aircraft)
* [AircraftAirport](#aircraftairport)
* [AircraftImage](#aircraftimage)
* [AirportModel](#airport)
* [Order](#order)
* [Route](#route)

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
* Airport - ```airports()``` - všechna letiště, na kterých se tento typ letadla nachází
* AircraftImage - ```image()``` - letadlu přislušící obrázek

### Užitečné informace
* Model využívá ```SoftDeletes```.
* Metoda ```getDurationForDistance``` vrací čas v sekundách.


***
## AircraftAirport
### Obecný popis
### Atributy
### Relace
### Užitečné informace
***
## AircraftImage

***
## Airport

***
## Order

***
## Route
