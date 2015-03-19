# Obsah
* [[1 Úvod|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#1----Úvod]]
* [[2 Obecný popis|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#2----obecný-popis]]
* [[3 Funkce systému|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#3----funkce-systému]]
* [[4 Požadavky na vnější rozhraní|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#4----požadavky-na-vnější-rozhraní]]
* [[5 Další parametrické (mimofunkční) požadavky|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#5----další-parametrické-mimofunkční-požadavky]]
* [[6 Ostatní požadavky|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#6----ostatní-požadavky]]

**Verze dokumentu 1.1**

# 1.	Úvod
## 1.1	Předmět specifikace
Předmětem specifikace je nový systém pro získání biologických dat od pacienta. Tento systém bude využívat platformu Arduino s e-Health senzorem k získání dat a desktopovou aplikaci, pomocí které se bude ovládat hardware a zpracovávat přijatá data. Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.
## 1.2	Typografické konvence
* Dále v textu bude pro kombinaci Arduina s e-Health senzorem používáno pouze označení Arduino.
* Funkce s vysokou prioritou: Základní funkce, na kterých aplikace stojí. Jsou nutnou součástí systému.
* Funkce se střední prioritou: Nemají velký vliv na funkčnost aplikace, zajistí však její uživatelskou přívětivost.

## 1.3	Cílové publikum, návod ke čtení
Tato specifikace slouží k popisu celého projektu. Primárně slouží jako dohoda mezi zadavatelem Ing. Pavlem  Mautnerem, Ph.D. a týmem. Další osobou, které je tento dokument určen, je přednášející a cvičící předmětu KIV/ZSWI Ing. Roman  Mouček, Ph.D. 

## 1.4	Rozsah projektu
Naším úkolem bude upravit smyčku pro odesílání dat z Arduina do počítače tak, aby šlo nastavit, které senzory se mají začít vysílat, a vytvořit desktopovou aplikaci, která tato data vizualizuje a případně uloží. Aplikace bude také umět analyzovat a klasifikovat přijatý EKG signál.

## 1.5	Odkazy
 
* Arduino http://arduino.cc/en/Main/ArduinoBoardUno
* eHealth http://www.cooking-hacks.com/documentation/tutorials/ehealth-biometric-sensor-platform-arduino-raspberry-pi-medical
* Bluetooth http://arduino.cc/en/Main/ArduinoBoardBT
* Qt http://www.qt.io/qt5-4/

# 2.	Obecný popis
## 2.1	Kontext systému
Jedná se o nový systém. Již existuje jednoduchá aplikace pro Android, ta však postrádá možnost zpracovávat data a podrobnost zobrazení je nedostačující. V našem systému nahradíme zařízení s OS Android standardním počítačem, pro nějž připravíme vhodnější aplikaci. Kromě toho upravíme standardní program pro odesílání dat z Arduina. 

![Základní diagram použití](https://cloud.githubusercontent.com/assets/8919044/6547943/ab1607ca-c5e8-11e4-9d5d-d39dd32174ee.png)

## 2.2	Funkce produktu
* bezdrátové získání dat z Arduina
* vizualizace dat
* zaznamenání dat
* klasifikace EKG signálu

## 2.3	Třídy uživatelů
* PACIENT - osoba, na které jsou umístěny měřicí přístroje. Může hrát zároveň roli LAIKA, nebo ODBORNÍKA.
* LAIK - osoba, jež nemusí zcela rozumět problematice, ale z aplikace pochopí výsledky dat. S jednoduchou nápovědou dokáže pacientovi nasadit senzory.
* ODBORNÍK - osoba, která rozumí problematice a využije podrobného zobrazení zaznamenaných dat, případně data pomocí aplikace pouze zaznamená. Dokáže nasadit pacientovi senzory.

## 2.4	Provozní prostředí
Provozní prostředí se liší pro platformu s GUI aplikací a Arduino.
Na Arduino jsou následující požadavky:
* Arduino UNO
* E-health senzor v 2.0
* Bluetooth

Na desktop jsou následující požadavky:
* Bluetooth
* podpora frameworku Qt
* možnost zápisu na lokální disk
* nezávislý na operačním systému

Aplikace je primárně vyvíjena pro prezentaci práce na FAV.

## 2.5	Omezení návrhu a implementace
Aplikace pro komponentu Arduino je omezena velikostí programové paměti zařízení (32kB). 

## 2.6	Uživatelská dokumentace 
Uživatelská dokumentace bude obsahovat:
* návod k použití systému
* návod k správnému umístění senzorů
* návod k instalaci jednotlivých částí systému
* popis API k použití aplikace pro Arduino

## 2.7	Předpoklady a závislosti
Nezávislost na operačním systému je předpokládána z použití frameworku Qt, je ale možné, že díky využití specifických funkcí a konstrukcí se systém vyhraní pouze k provozu na OS Windows.

# 3.	Funkce systému

## 3.1	Odesílání dat z Arduina
### 3.1.1	Popis a priorita
Jedná se o část systému, která bude zajišťovat přenos dat směrem do PC.
Priorita VYSOKÁ

### 3.1.2	Události a odpovědi
Tato funkce bude reagovat na požadavek z aplikace, které senzory má začít vysílat.

### 3.1.3	 Funkční požadavky
* POŽADAVEK-1: komunikace pomocí Bluetooth	
* POŽADAVEK-2: získání dat ze senzorů
* POŽADAVEK-3: ovládání začátku a konce snímání (zpráva z PC)
* POŽADAVEK-4: ovládání právě snímaných dat (zpráva z PC)
	
## 3.2	Příjem naměřených dat
### 3.2.1	Popis a priorita
Tato část systému se stará o příjem naměřených dat.
Priorita VYSOKÁ
### 3.2.2	Události a odpovědi
Uživatel bude moci nastavit, které senzory bude aplikace přijímat, a začátek a konec snímání.
### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: příjem dat z Arduina pomocí Bluetooth
* POŽADAVEK-2: ovládání právě snímaných dat (zpráva do Arduina)
* POŽADAVEK-3: ovládání začátku a konce snímání (zpráva do Arduina)

## 3.2	Vizualizace přijatých dat
### 3.2.1	Popis a priorita
Tato část systému má na starost vizualizaci přijatých dat.
Priorita VYSOKÁ
### 3.2.2	Události a odpovědi
Přijatá data aplikace vizualizuje.
### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat

## 3.2	Uložení přijatých dat
### 3.2.1	Popis a priorita
Aplikace bude umět přijatá data uložit.
Priorita VYSOKÁ
### 3.2.2	Události a odpovědi
Aplikace uživateli umožní uložení přijatých dat do formátu .csv.
### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: uložení získaných dat
* POŽADAVEK-2: formát uložených dat umožní jejich další zpracování

## 3.3	MODUL PROMOTION
### 3.3.1	Popis a priorita
Jedná se o šablonu uživatelského rozhraní vhodnou pro prezentaci systému široké veřejnosti.
Priorita STŘEDNÍ
### 3.3.2	Události a odpovědi
Vizualizace přijatých dat z Arduina.
### 3.3.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné ovládání právě snímaných dat uživatelem
* POŽADAVEK-3: snadné ovládání začátku a konce snímání uživatelem

## 3.4	Modul SCIENCE
### 3.4.1	Popis a priorita
Modul "Science" je šablona uživatelského rozhraní vhodná pro záznam a detailní zobrazení naměřených hodnot.
Priorita STŘEDNÍ
### 3.4.2	Události a odpovědi

### 3.4.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné uživatelské ovládání právě snímaných dat
* POŽADAVEK-3: snadné uživatelské ovládání začátku a konce snímání
* POŽADAVEK-4: detail konkrétního senzoru
* POŽADAVEK-5: přehledné uložení naměřených dat do formátu .csv pro další zpracování

## 3.5 	Rozpoznávání EKG
### 3.5.1	Popis a priorita
Tato část systému se stará o vyhodnocování přijímaného srdečního signálu.
Priorita VYSOKÁ

### 3.5.2	Události a odpovědi
Po zapojení senzoru pro snímání EKG a přijetí signálu aplikace vyhodnotí získaná data a zobrazí nebo je zaznamená do souboru.
### 3.5.3	Funkční požadavky
* POŽADAVEK-1: Analyzování přijímaného signálu, hledání charakteristických podřetězců v srdečním rytmu
* POŽADAVEK-2: Jednoznačné a přehledné zobrazování vyhodnocení signálu
* POŽADAVEK-3: Možnost ukládání dat do formátu .csv


# 4.	Požadavky na vnější rozhraní
## 4.1	Uživatelská rozhraní
Více oken
* hlavní okno správa systému
 - zjednodušené informace o senzorech ("dlaždicové zobrazení")
 - stavová řádka
* speciální pro konkrétní senzor
* 2 možnosti zobrazení - pro demonstraci a pro záznam naměřených dat viz Funkce programu [[3.3|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#33--modul-promotion]] a [[3.4|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#34--modul-science]]
* Možnost nastavení snímání po určitý čas (např. 2 minuty)

## 4.2	Hardwarová rozhraní
* E-health version 2.0 - senzory: EKG, GSR, teplota, akcelerometr, okysličení a puls
* Arduino UNO

## 4.3	Softwarová rozhraní
* C/C++
* Knihovna Qt
* Knihovna e-Health senzoru

## 4.4	Komunikační rozhraní
* Bluetooth
* ukládané soubory ve formátu .csv

# 5.	Další parametrické (mimofunkční) požadavky
## 5.1	Výkonnostní požadavky
Zatím neomezeno.
 
## 5.2	Bezpečnostní požadavky
Systém neohrožuje zdraví uživatele.

Zabezpečení dat a přístupu aplikace bude realizováno na úrovni přístupu k zařízení. Nebude zpracováno žádné softwarové zabezpečení.

## 5.3 	Kvalitativní parametry

* snadné použití a intuitivní ovládání
* nápovědy v režimu zobrazení pro demonstraci
* snadné pořízení záznamu ze senzorů v režimu vědy
* odolnost vůči špatným vstupům, "blbuvzdornost"
* průběžné ukládání dat

# 6.	Ostatní požadavky
## Dodatek A: Slovníček
* Charakteristické podřetězce: jednotlivé úseky křivky EKG budou označeny písmeny, tato písmena tvoří v chronologickém pořadí charakteristické podřetězce signálu.
* EKG: elektrokardiogram - záznam časové změny elektrického potenciálu způsobeného srdeční aktivitou. 

## Dodatek B: Analytické modely
Zatím není relevantní.

## Dodatek C: Návrh GUI
### Modul PROMOTION
![obrázek GUI](https://camo.githubusercontent.com/1c81e2c5d80d3e7bd253aaa01dd5e587a0649a1f/687474703a2f2f65666c7961782e636f6d2f6170702f7a7377692f6775692f654865616c74682e706e67)