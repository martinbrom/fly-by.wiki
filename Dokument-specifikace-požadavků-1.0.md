# Obsah

* [Úvod](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF---verze-1.0#1-%C3%9Avod)
* [Obecný popis](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF-1.0#2-obecn%C3%BD-popis)
* [Funkce systému](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF-1.0#3-funkce-syst%C3%A9mu)
* [Požadavky na vnějši rozhraní](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF-1.0#4-po%C5%BEadavky-na-vn%C4%9Bj%C5%A1%C3%AD-rozhran%C3%AD)
* [Další parametrické (mimofunkční) požadavky](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-požadavků-1.0#5-dal%C5%A1%C3%AD-parametrick%C3%A9-mimofunk%C4%8Dn%C3%AD-po%C5%BEadavky)
* [Ostatní požadavky](https://github.com/martinbrom/fly-by/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF-1.0#6-ostatn%C3%AD-po%C5%BEadavky)

**Verze dokumentu 1.0**

# 1. Úvod
## 1.1 Předmět specifikace
Předmětem specifikace je nový systém pro plánování vyhlídkových letů. Tato aplikace bude využívat Leaflet mapy a Laravel pro webovou aplikaci, pomocí níž se budou trasy letů vytvářet.
Aplikace bude sloužit pro společnost provozujcí vyhlídkové lety. Dále bude možno vybírat z množství letišť a letadel.

## 1.2 Typografické konvence
* Funkce A: Základní funkce, které jsou nutnou součástí aplikace.
* Funkce B: Nemají zásadní vliv na funkčnost aplikace.
* Neletová zóna: Oblast s letovým provozem třídy D – nebezpečné a P – zakázané.

## 1.3 Cílové publikum, návod ke čtení
Tato specifikace slouží k popisu celého projektu. Slouží také jako dohoda mezi týmem a zadavatelem, kterým je Ing. Kamil Ekštein, Ph.D. Další osoby, kterým je tento dokument určen jsou přednášející předmětu KIV/ZSWI Ing. Roman Mouček, Ph.D. a cvičící předmětu KIV/ZSWI Ing. Jakub Sido.

## 1.4 Rozsah projektu
Naším úkolem je vytvořit backend i frontend k webové aplikaci umožňující naplánování vyhlídkové trasy letadla zákazníkům letecké společnosti. Po vytvoření trasy aplikace podá o délce, době a ceně letu. Aplikace bude brát v potaz neletové zóny.

## 1.5 Odkazy
Leaflet mapy: [http://leafletjs.com/](http://leafletjs.com/)
Laravel: [https://laravel.com/](https://laravel.com/)

# 2. Obecný popis
## 2.1 Kontext systému
Jedná se o nový systém. Již existuje aplikace s podobnou funkčností, ta však primárně
slouží pilotům a ne koncovým zákazníkům. Naše aplikace bude uživatelsky přivětivější.

## 2.2 Funkce produktu
* Plánování trasy letu
* Výpočet délky, ceny letu
* Neletové zóny
* Výběr letadel a letišť
* Vytvoření objednávky
* Prostředí pro správu obsahu

## 2.3 Třídy uživatelů
* ZÁKAZNÍK – osoba, která plánuje trasu a vytváří objednávku
* MAJITEL – osoba, která spravuje aplikaci, tj. spravuje letadla, potvrzuje objednávky, definuje přednastavené lety a dostupná letiště

## 2.4 Provozní prostředí
Pro provoz aplikace jsou následující požadavky:
* Česká lokalizace

## 2.5 Omezení návrhu a implementace
Pro frontend jsou následující požadavky:
* Bezproblémová funkčnost na běžně používaných prohlížečích, tj. Firefox, Chrome, Safari
* Bezproblémová funkčnost na mobilních zařízeních

Pro backend jsou následující požadavky:
* PHP verze 7.0+

## 2.6 Uživatelská dokumentace 
* Návod k instalaci
* Manuál pro zákazníka
* Manuál pro majitele

## 2.7 Předpoklady a závislosti
Nezávislost na operačním systému je zajištěna tím, že se jedná o webovou aplikaci. Na webovém serveru je potřeba mít nainstalované:
* PHP verze >= 7.0.0
* PHP rozšíření OpenSSL, PDO, Mbstring, Tokenizer a XML
* MySQL verze >= 5.6

# 3. Funkce systému
## 3.1 Plánování trasy letu
### 3.1.1 Popis a priorita
Jedná se o hlavní část aplikace, která bude využívána zákazníky. Priorita VYSOKÁ

### 3.1.2 Události a odpovědi
Uživatel bude moci nastavit body trasy, po vytvoření se uživateli zobrazí informace o zvolené trase; pokud bude trasa kolidovat s neletovými zónami, uživatel bude vyzván k přeplánování trasy.

### 3.1.3 Funkční požadavky
* POŽADAVEK-1:	braní neletových zón v potaz
* POŽADAVEK-2:	zadávání bodů trasy nad mapou
* POŽADAVEK-3:	možný výběr z předdefinovaných tras
* POŽADAVEK-4:	výběr letadel, letišť
* POŽADAVEK-5:	zobrazení ceny, doby, délky letu

## 3.2 Tvorba objednávek
### 3.2.1 Popis a priorita
Tato část aplikace má na starost tvorbu objednávek: Priorita VYSOKÁ

### 3.2.2 Události a odpovědi
Zákazník vytvoří objednávku, obsahující předem vytvořenou trasu letu, po doplněních osobních údajů bude objednávka odeslána ke zpracování a zákazníkovi bude poskytnuta možnost vytisknout si kupón s unikátním klíčem objednávky.

### 3.2.3 Funkční požadavky
* POŽADAVEK-1:	validace dat
* POŽADAVEK-2:	možnost tisku kupónu
* POŽADAVEK-3:	captcha

## 3.3 Správa obsahu
### 3.3.1 Popis a priorita
Tato část aplikace bude využívána majitelem. Slouží k správě a definování obsahu webové aplikace: Priorita VYSOKÁ

### 3.3.2 Události a odpovědi
Majitel bude mít možnost spravovat letadla, letiště a objednávky.

### 3.3.3 Funkční požadavky
* POŽADAVEK-1:	správa letadel, letišť
* POŽADAVEK-2:	potvrzování objednávek
* POŽADAVEK-3:	tvorba předdefinovaných tras

# 4. Požadavky na vnější rozhraní
## 4.1 Uživatelská rozhraní
Požadavky na uživatelská rozhraní:
* responzivní a moderní design
* uživatelská přívětivost
* mapa s možností plánování tras
* jasně znázorněné neletové zóny

## 4.2 Hardwarová rozhraní
* žádná

## 4.3 Softwarová rozhraní
* PHP 7.0.0
* Framework Laravel 5.5

## 4.4 Komunikační rozhraní
* HTTP
* kupón vyhlídkového letu ve formátu .pdf

# 5. Další parametrické (mimofunkční) požadavky
## 5.1 Výkonnostní požadavky
* Zatím neomezeno.

## 5.2 Bezpečnostní požadavky
* ochrana proti běžným útokům, tj. XSS, SQL injection, CSRF password hashing, captcha

## 5.3 Kvalitativní parametry
* snadné použití
* robustnost aplikace, tj. odolnost vůči nevalidním vstupům

# 6. Ostatní požadavky
## Dodatek A: Slovníček
* XSS: Cross site scripting je útok, pří kterém útočník díky neošetřeným vstupům podstrčí na stránku vlastní kód
* SQL injection: Útok při neošetřené komunikaci s databází. Útočník může neopravněně manipulovat s daty.
* CSRF: Útočník zneužije přihlášeného uživatele k provedení vlastní akce.

## Dodatek B: Analytické modely
* Zatím žádné.

## Dodatek C: Seznam úkolů
* Zatím žádné.