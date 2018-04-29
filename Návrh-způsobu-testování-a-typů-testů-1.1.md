# Plán testování 1.1

## Cíle testování
* ověření funkčnosti aplikace
* kontrola validace dat na modelové vrstvě
* testování ovladatelnosti aplikace, uživatelská přívětivost

## Seznam testovaných oblastí
* frontend
* modelová vrstva
* celek

## Způsob testování – frontend, celek
Frontend, se stejně jako funkčnost celé aplikace bude testovat uživateli, jak pomocí předepsaných scénářů, tak i bez předepsaných scénářů. Testovat se bude nad umělými daty, která však budou co nejpřesněji připomínat data skutečná.

### Scénáře uživatelského testování
#### Scénář 1
_Sledované údaje_: Výběr letiště na mapě, výběr letadla na letišti, manipulace s mapou (přidávání, posouvání bodů trasy), manipulace s postraní lištou (zjištění ceny a doby letu), manipulace s dokončením objednávky (vložení emailu, poznámky), orientace v emailu o potvrzení objednávky
* Uživatel vybere jako startovní i přistávací letiště Plzeň Líně.
* Uživatel si vybere jakékoli, na tomto letišti dostupné, letadlo.
* Uživatel vybere let tak, aby nejprve proletěl kolem Radyně, poté doletěl k Rokycanům a následně zpátky na startovní letiště.
* Uživatel po zjištění doby a ceny letu přiloží k objednávce svůj email a v případě zájmu i poznámku, a objednávku dokončí.
* Uživateli na zadaný email dojde potvrzení o objednávce.

#### Scénář 2
_Sledované údaje_: Výběr letiště na mapě, výběr letadla z jiného letiště, manipulace s postraní lištou (zjištění ceny za přepravu)
* Uživatel vybere jako startovní i přistávací letiště Plzeň Líně.
* Uživatel si vybere jakékoli, na tomto letišti NEdostupné, letadlo.
* Uživatel vybere jakoukoli trasu v okolí Plzně, kterou bude letadlo schopné uletět.
* Uživatel zjistí cenu za dopravu letadla z vybraného letiště na Plzeň Líně.

#### Scénář 3
_Sledované údaje_: Výběr letiště na mapě, přehlednost / jasnost znázornění neletových zón na mapě
* Uživatel vybere jako startovní i přistávací letiště Plzeň Líně.
* Uživatel zkusí naplánovat trasu skrze neletovou zónu.
* Uživatel sám zkusí trasu přeplánovat tak, aby se vyhla neletové zóně.

***

Po dokončení všech scénářů vyplní uživatel dotazník s otázkami jak se mu s aplikací pracovalo. Otázky se budou týkat sledovaných údajů v každém scénáři. V případě sledování uživatele během testování není vyplnění dotazníku nutné.


## Způsob testování – backend
Testování backendu aplikace, především modelové vrstvy bude zajištěno pomocí unit testů. Testovat se bude validace parametrů modelů, relace mezi modely a ostatní metody modelů.
Veškerá data budou uměle vytvořená pomocí knihovny Faker.

### Vysvětlení termínu použitých v seznamu model unit testů
* required – atribut je nutné vyplnit
* unique – atribut musí obsahovat pro model unikátní hodnotu
* max_length – atribut může obsahovat řetězec maximálně určité délky
* nullable – atribut je možné vynechat (nevyplnit)
* one_to_many – testovaný model má k danému relaci 1:N
* many_to_one – testovaný model má k danému relaci N:1
* many_to_many – testovaný model má k danému relaci M:N
* integer – atribut musí obsahovat celočíselnou hodnotu
* unsigned – atribut musí obsahovat nezápornou hodnotu
* float – atribut musí obsahovat desetinné číslo
* min – číselná hodnota atributu musí být minimálně určitá hodnota
* max – číselná hodnota atributu musí být maximálně určitá hodnota
* timestamp – atribut musí obsahovat validní časovou známku
* route_json – atribut musí obsahovat JSON ve formátu popsaném na Wiki projektu
* email – atribut musí obsahovat validní emailovou adresu

### Seznam testovaných modelů a příslušných testů
#### AircraftImage model
* path – unique, required, max_length = 255
* description – nullable, max_length = 50
* Aircraft relation – nullable, one_to_many

#### Aircraft model
* name – required, max_length = 200
* range – required, integer, min = 0
* speed – required, integer, min = 0
* cost – required, integer, min = 0
* AircraftImage relation – nullable, many_to_one
* canFly()
* getCostForDistance()
* getDurationForDistance()

#### Airport model
* name – required, max_length = 50
* code – required, unique, max_length = 20
* latitude – required, float, min = -90, max = 90
* longitude – required, float, min = -180, max = 180
* Aircraft relation – nullable, many_to_many
* getDistance()
* allOtherQueryScope()

#### Order model
* price – nullable, integer
* flight_price – nullable, integer
* transport_price – nullable, integer
* code – required, unique, max_length = 32
* email – required, email
* user_note – nullable, max_length = 255
* admin_note – nullable, max_length = 255
* confirmed_at – nullable, timestamp
* completed_at – nullable, timestamp, only_if confirmed_at != null
* Route relation – required, many_to_one
* AircraftAirport relation – required, many_to_one
* confirm()
* complete()
* confirmedQueryScope()
* unconfirmedQueryScope()
* completedQueryScope()
* uncompletedQueryScope()
* recalculateDuration()
* recalculateTransportPrice()
* recalculateFlightPrice()
* recalculatePrice()
* generateCode()

#### Route model
* distance – nullable, integer, unsigned
* route – required, route_json
* Order relation – nullable, one_to_many
* Airport relation (airportFrom) – required, many_to_one
* Airport relation (airportTo) – required, many_to_one
* predefinedQueryScope()
* distanceCalculation()

## Harmonogram testování
* frontend (12. týden) Miroslav Krýsl
* backend (11. týden) Martin Brom
* uživatelské testování (12. týden) Jaroslav Chejn