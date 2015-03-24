#OBJEKTOVÝ NÁVRH APLIKACE

#Obsah

* [[1 Úvod|Objektově-orientovaný-návrh#1-Úvod]]
* [[2 Kontext a architektura systému|Objektově-orientovaný-návrh#2-kontext-a-architektura-systému]]
* [[3 Typy informací zpracovávané systémem|Objektově-orientovaný-návrh#3-typy-informací-zpracovávané-systémem]]
* [[4 Podsystémy|Objektově-orientovaný-návrh#4-podsystémy]]
* [[5 Přiřazení tříd/modulů programátorům|Osdjgpvwipendvpasnvqponaspovnpoewn]]

#1. Úvod 

Tento dokument slouží jako návod pro tvorbu a využití částí systému. V dalších kapitolách bude podrobně popsán kontext, smysl a součinnost jednotlivých podsystémů a jejich komponent.

##1.1 Účel systému 

Tento systém bude využívat platformu Arduino s e-Health senzorem k získání dat a desktopovou aplikaci, pomocí které se bude ovládat hardware a zpracovávat přijatá data. Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.

##1.2 Slovníček definic, pojmů a zkratek

* Arduino: v tomto projek tu je uvažována kombinace Arduino UNO s E-health senzor platformou. 
* Charakteristické podřetězce: jednotlivé úseky křivky EKG budou označeny písmeny, tato písmena tvoří v chronologickém pořadí charakteristické podřetězce signálu.
* EKG: elektrokardiogram - záznam časové změny elektrického potenciálu způsobeného srdeční aktivitou.

##1.3 Odkazy na další dokumenty 

* Dokument specifikace požadavků - [[Github WIKI|DOKUMENT-SPECIFIKACE-POŽADAVKŮ]]
* knihovna ArduPi (Cooking Hacks) - [[online | http://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge?utm_source=banner_raspberry&utm_medium=banner#step4]]
* Referenční příručka Arduino ([[Github WIKI|Referenční-příručka]]

#2. Kontext a architektura systému
##2.1 Kontext systému
![Diagram případů užití](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/use_case.png)

##2.2 Architektura systému, přehled podsystémů
![Diagram komponent systému](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/soucinnost_komponent.png)

Systém je rozdělen do dvou podsystémů.
* První podsystém je aplikace pro platformu Arduino
* Druhý podsystém je GUI aplikace pro desktop

##2.3 Zvolená technologie

* Arduino:
 * C/C++ - uživatelsky jednoduchý jazyk pro programování platformy Arduino
 * knihovna ArduPi (Cooking Hacks) - [[online | http://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge?utm_source=banner_raspberry&utm_medium=banner#step4]]

* Desktop:
 * framework QT - podpora mnoha operačními systémy (snadná přenositelnost)
 * C/C++ - vychází z volby použití frameworku Qt

#3. Typy informací zpracovávané systémem

##3.1 Formát komunikace Arduino - Desktop

Pro komunikaci mezi Arduinem a Desktopem je použita sériová linka, zprostředkovaná technologií Bluetooth.

Arduino bude posílat a reagovat na ASCII znaky s jasně interpretovanou hodnotou viz Referenční příručka Arduino ([[Github WIKI|Referenční-příručka]])

##3.2 Formát výstupních souborů

Jako výstup záznamu signálu bude vytvoření složky dle jména měřeného pacienta, ve které budou umístěny soubory z jednotlivých měření s názvy dle data a času provádění měření. Každý soubor bude obsahovat časový záznam měření tedy, co jeden řádek souboru to jedna naměřená hodnota. První řádek souboru bude vždy záhlaví tabulky s informacemi o datech (zvolených senzorech). Půjde o soubory formátu .csv a každý senzor (sloupec) bude oddělen znakem '**_;_**'. Ve složce pacienta bude taktéž umístěn soubor s metadaty pacienta.

#4. Podsystémy

Systém se skládá ze dvou podsystémů: Jauvajs Desktop, systém zpracovávající naměřené hodnoty, a Jauvajs Ino, systém zajišťující čtení hodnot na senzorech a jejich následné odesílání.

##4.1 Jauvajs Ino

Tento podsystém běží na platformě Arduino. Má za úkol odečíst data ze senzorů a odeslat je pomocí Bluetooth do počítače s aplikací.

###4.1.1 Přehled modulů

Aplikace na Arduino je strukturově rozdělená na dva uzavřené moduly: **setup()** (příprava) a **loop()** (smyčka). Po spuštění se jednou provede výkonná část modulu příprava a poté se do nekonečna (respektive do ukončení napájení) provádí výkonná část modulu smyčka.

###4.1.2 Modul příprava

Prvotně nastaví jednotku modulační rychlosti na 9600 Baudů a inicializuje senzor pro měření pulzu a okysličení a senzor zkoumající polohu (akcelerometr). Dále už jen nastaví signál přerušení měřiči pulsu a okysličení.

###4.1.3 Modul smyčka

Pravidelně snímá hodnoty soustavně měřené senzory pomocí funkcí poskytnutých knihovnou eHealth Sensor Platform. Tyto hodnoty pak ve formátu uvedeném v [[Referenční Příručce|Referenční-příručka]] odesílá na sériový port. Mimo čtení a odesílání hodnot se také ve smyčce pravidelně čte vstup ze sériového portu a pokud je zjištěn validní příkaz, provede se příslušná aktivace nebo deaktivace senzorů. Tyto příkazy jsou také popsány v [[Referenční Příručce|Referenční-příručka]].

##4.2 Jauvajs Desktop

Tento podsystém má za úkol:
* přijmout, zpracovat, zobrazit a případně uložit data ze senzorů 
* zpracovávat uživateli zadaná metadata.

Základní funkcionalita a mechanismus systému:
![Sekvenční diagram](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/sekvencni_diagram.png)

###4.1.1 Přehled tříd

Zde bude uveden přehled tříd (modulů), tvořících podsystém.

Každá třída by měla být popsána níže v samostatně očíslované sekci. Na další úrovni číslování mohou být jednotlivé podsekce (účel třídy, popis rozhraní apod.).

###4.1.2 Třída <název třídy>

Zde popište účel třídy nebo modulu.
####4.1.1.2 Konstruktory
Zde popište konstruktory.
####4.1.1.3 Metody
Zde popište veřejné metody třídy ve formě deklarace a popisu činnosti. Prosím nepopisujte metody, které nejsou nebo nemají být navenek viditelné.

Pokud již znáte typ parametrů, v deklaraci ho uveďte; pokud typ parametrů ještě neznáte, použijte pseudokód. Popis činnosti metody, způsob využití parametrů a význam návratové hodnoty uveďte slovně.

Pokud je pro uživatele metody zajímavý algoritmus, můžete ho také uvést (popřípadě ve formě stavového diagramu apod.)

Pokud je to zapotřebí, je možné metody rozdělit do skupin podle účelu do samostatných podsekcí. Pokud má třída veřejné atributy, je možné je popsat v samostatné sekci.

#5. Přiřazení tříd/modulů programátorům