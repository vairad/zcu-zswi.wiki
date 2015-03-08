#Obsah
* [[1 Úvod|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#1----Úvod]]
* [[2 Obecný popis|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#2----obecný-popis]]
* [[3 Funkce systému|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#3----funkce-systému]]
* [[4 Požadavky na vnější rozhraní|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#4----požadavky-na-vnější-rozhraní]]
* [[5 Další parametrické (mimofunkční) požadavky|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#5----další-parametrické-mimofunkční-požadavky]]
* [[6 Ostatní požadavky|DOKUMENT-SPECIFIKACE-POŽADAVKŮ#6----ostatní-požadavky]]


# 1.	Úvod
## 1.1	Předmět specifikace
Předmětem specifikace je nový systém pro získání biologických dat od pacienta. Tento systém bude využívat platformu Arduino s e-Health senzorem k získání dat a desktopovou aplikaci, pomocí které se bude ovládat hardware a zpracovávat přijatá data.

## 1.2	Typografické konvence
Dále v textu bude pro kombinaci Arduina s e-Health senzorem používáno pouze označení Arduino.

## 1.3	Cílové publikum, návod ke čtení
Tato specifikace slouží k popisu celého projektu. Primárně slouží jako dohoda mezi zadavatelem Ing. Pavlem  Mautnerem, Ph.D. a týmem. Další osobou, které je tento dokument určen, je přednášející a cvičící předmětu KIV/ZSWI Ing. Roman  Mouček, Ph.D. 

## 1.4	Rozsah projektu
Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.

## 1.5	Odkazy
 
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
* PACIENT - osoba, na které jsou umístěny měřící přístroje. Může hrát zároveň roli LAIKA, nebo ODBORNÍKA.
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
* nezávislý na platformě

Aplikace je primárně vyvíjena pro prezentaci práce na FAV.

## 2.5	Omezení návrhu a implementace
Aplikace pro komponentu Arduino je omezena velikostí programové paměti zařízení (32kB). 

## 2.6	Uživatelská dokumentace 
Uživatelská dokumentace bude obsahovat:
* návod k použití systému
* návod k správnému umístění senzorů
* návod k instalaci jednotlivých částí systému
* popis API k použití aplikace pro Arduino ??????????????????????????????????????????????

## 2.7	Předpoklady a závislosti
Nezávislost na platformě je předpokládána z použití frameworku Qt, je ale možné, že díky využití specifických funkcí a konstrukcí se systém vyhraní pouze k provozu na OS Windows.

# 3.	Funkce systému

## 3.1	Odesílání dat z Arduina
### 3.1.1	Popis a priorita
Jedná se o část systému, která bude zajišťovat přenos dat směrem do PC.
priorita VYSOKÁ

### 3.1.2	Události a odpovědi
Tato funkce bude reagovat na požadavek z aplikace, které senzory má začít vysílat.

### 3.1.3	 Funkční požadavky
* POŽADAVEK-1: komunikace pomocí BT	
* POŽADAVEK-2: ovládání právě snímaných dat (zpráva z PC)
* POŽADAVEK-3: ovládání začátku a konce snímání (zpráva z PC)
	
## 3.2	Příjem naměřených dat
### 3.2.1	Popis a priorita
Jedná se o část systému, která se stará o příjem naměřených dat.
priorita VYSOKÁ
### 3.2.2	Události a odpovědi
Přijatá data aplikace vizualizuje nebo umožní jejich uložení. Uživatel bude moci nastavit, které senzory bude aplikace přijímat, a začátek a konec snímání.
### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: příjem dat z Arduina pomocí BT.
* POŽADAVEK-2: základní zobrazení/uložení získaných dat
* POŽADAVEK-3: ovládání právě snímaných dat (zpráva do Arduina)
* POŽADAVEK-4: ovládání začátku a konce snímání (zpráva do Arduina)

## 3.3	Modul PROMOTION
### 3.3.1	Popis a priorita
Jedná se o šablonu uživatelského rozhraní vhodnou pro prezentaci systému široké veřejnosti.
priorita STŘEDNÍ
### 3.3.2	Události a odpovědi
Vizualizace přijatých dat z Arduina.
### 3.3.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné a intuitivní uživatelské ovládání právě snímaných dat
* POŽADAVEK-3: snadné a intuitivní uživatelské ovládání začátku a konce snímání
* POŽADAVEK-4: robustnost aplikace

## 3.4	Modul SCIENCE
### 3.4.1	Popis a priorita
Jedná se o šablonu uživatelského rozhraní vhodnou pro záznam a detailní zobrazení naměřených hodnot.
priorita STŘEDNÍ
### 3.4.2	Události a odpovědi

### 3.4.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné a intuitivní uživatelské ovládání právě snímaných dat
* POŽADAVEK-3: snadné a intuitivní uživatelské ovládání začátku a konce snímání
* POŽADAVEK-4: robustnost aplikace
* POŽADAVEK-5: detail konkrétního senzoru
* POŽADAVEK-6: přehledné uložení naměřených dat do formátu .csv pro další zpracování

## 3.5 	Rozpoznávání EKG
### 3.5.1	Popis a priorita
Jedná se o část systému, která se stará o vyhodnocování přijímaného srdečního signálu a o upozorňování na případné anomálie
priorita VYSOKÁ

### 3.5.2	Události a odpovědi
Po zapojení senzoru pro snímání EKG a přijetí signálu aplikace vyhodnotí získaná data a zobrazí nebo je zaznamená do souboru.
### 3.5.3	Funkční požadavky
* POŽADAVEK-1: Analyzování přijímaného signálu a vyhodnocování anomálií
* POŽADAVEK-2: Jednoznačné a přehledné zobrazování vyhodnocení signálu
* POŽADAVEK-3: Možnost ukládání dat do formátu .csv


# 4.	Požadavky na vnější rozhraní
## 4.1	Uživatelská rozhraní
Více oken
* hlavní okno správa systému
 - zjednodušené informace o senzorech (dlaždice)
 - stavová řádka
* speciální pro konkrétní senzor
* 2 možnosti zobrazení - pro demonstraci a pro záznam naměřených dat
* Možnost nastavení snímání po určitý čas (např. 2 minuty)

## 4.2	Hardwarová rozhraní
* E-health version 2.0 - senzory: EKG, GSR, teplota, akcelerometr, okysličení a puls
* Arduino UNO

## 4.3	Softwarová rozhraní
* C/C++ (Qt) - "libovolný" operační systém
* Knihovna E-health senzoru

## 4.4	Komunikační rozhraní
Bluetooth, ukládané soubory ve formátu .csv

# 5.	Další parametrické (mimofunkční) požadavky
## 5.1	Výkonnostní požadavky
Uveďte konkrétní požadavky na výkon jednotlivých funkcí systému a vysvětlete důvody, které k nim vedly. Buďte co nejpřesnější (např. „na jednouživatelském PC s procesorem Intel Pentium Core 2 Duo o taktovací frekvenci 3,16 GHz a OS Windows XP s alespoň 60% volných systémových prostředků bude 95% databázových dotazů do registru vyřízeno do dvou sekund) 
## 5.2	Bezpečnostní požadavky
Popište požadavky, které se zabývají možnými ztrátami, škodami anebo zraněními, k nimž by používáním systému mohlo dojít. Uveďte všechna bezpečnostní opatření nebo akce, jež je třeba provést, a všechny potenciálně nebezpečné akce, kterým je třeba zabránit. Uveďte seznam bezpečnostních certifikací, předpisů a nařízení, kterým musí systém odpovídat. (příklad bezpečnostního požadavku:“ pokud teplota přesáhne 80 C, systém spustí záložní chlazení“).
Popište všechny požadavky na bezpečnost, integritu, a důvěrnost přístupu k systému datům, která systém zpracovává nebo vytváří (např.: „každý uživatel si hned po přihlášení musí změnit heslo“). 
## 5.3	Kvalitativní parametry

* snadné použití a intuitivní ovládání v režimu zobrazení pro demonstraci

Popište jakékoli kvalitativní požadavky, na kterých zákazníkům záleží. Požadavky musí být konkrétní, měřitelné a ověřitelné. Všechny parametry rozdělte podle priority.
*	požadavky na snadnost používání -  např. doba potřebná pro zaškolení obyčejného uživatele, doba trvání konkrétní úlohy apod.
*	požadavky na spolehlivost - průměrná doba mezi haváriemi apod.)
*	požadavky na robustnost (doba opravy po havárii apod.
*	požadavky na udržovatelnost - snadnosti údržby systému po jeho uvedení do provozu. – např. programátorská konvence (odsazování, způsob pojmenování tříd a metod), programy pro údržbu, verzování apod.

# 6.	Ostatní požadavky
Popište libovolné další požadavky, na které v ostatních částech specifikace nezbylo místo, např. právní požadavky, požadavky na lokalizaci, provoz, správa a údržba systému,…
## Dodatek A: Slovníček
Zde uveďte a vysvětlete všechny termíny, zkratky atd., které jsou zapotřebí pro správnou interpretaci DSP.
## Dodatek B: Analytické modely
Zde dle okolností uveďte nebo odkazujte na související analytické modely (diagramy datových toků, diagramy tříd, ERA digramy ad.)