#OBJEKTOVÝ NÁVRH APLIKACE

#Obsah

* [[1 Úvod|Objektově-orientovaný-návrh#1----Úvod]]
* [[2 Kontext a architektura systému|Objektově-orientovaný-návrh#2----Kontext-a-architektura-systému]]
* [[3 Typy informací zpracovávané systémem|Objektově-orientovaný-návrh#3----Typy-informací-zpracovávané-systémem]]
* [[4 Podsystémy|Objektově-orientovaný-návrh#4----Podsystémy]]
* [[5 Přiřazení tříd/modulů programátorům|Objektově-orientovaný-návrh#5]]

#1. Úvod 

Zde krátce popište účel tohoto dokumentu a jeho strukturu.

Tento dokument má popisovat návrh softwarového systému. Nejprve bude popsán kontext systému a celková architektura systému. Poté následuje návrh jednotlivých podsystémů. Poslední oddíl dokumentu obsahuje přidělení jednotlivých částí (tříd nebo modulů) programátorům.

Návrh systému slouží jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu.

##1.1 Účel systému 

Tento systém bude využívat platformu Arduino s e-Health senzorem k získání dat a desktopovou aplikaci, pomocí které se bude ovládat hardware a zpracovávat přijatá data. Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.

##1.2 Slovníček definic, pojmů a zkratek

* Arduino: v tomto projek tu je uvažována kombinace Arduino UNO s E-health senzor platformou. 
* Charakteristické podřetězce: jednotlivé úseky křivky EKG budou označeny písmeny, tato písmena tvoří v chronologickém pořadí charakteristické podřetězce signálu.
* EKG: elektrokardiogram - záznam časové změny elektrického potenciálu způsobeného srdeční aktivitou.

##1.3 Odkazy na další dokumenty 

Dokument specifikace požadavků - [[Github WIKI|DOKUMENT-SPECIFIKACE-POŽADAVKŮ]]

#2. Kontext a architektura systému
##2.1 Kontext systému

USE CASE DIAGRAM###################################################################################x

##2.2 Architektura systému, přehled podsystémů

KOMPONENTOVÝ DIAGRAM####################################################################################

Systém je rozdělen do dvou podsystémů.
* První podsystém je aplikace pro platformu Arduino
* Druhý podsystém je GUI aplikace pro desktop

##2.3 Zvolená technologie

* Arduino:
 * C - uživatelsky jednoduchý jazyk pro programování platformy Arduino
 * knihovna ArduPi (Cooking Hacks) - [[online | http://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge?utm_source=banner_raspberry&utm_medium=banner#step4]]

* Desktop:
 * framework QT - podpora mnoha systémy (snadná přenositelnost)
 * C/C++ - vychází z použití Qt

#3. Typy informací zpracovávané systémem

##3.1 Formát komunikace Arduino - Desktop

##3.2 Formát výstupních souborů

#4. Podsystémy

Systém se skládá ze dvou podsystémů.

##4.1 Arduino

Tento podsystém má za úkol odečíst data ze senzorů a odeslat je pomocí Bluetooth do počítače s aplikací.

###4.1.1 Přehled modulů

Aplikace na Arduino obsahuje pouze jediný modul, který se stará o obsluhu smyčky.

###4.1.2 Modul smyčka

Zde popište účel třídy nebo modulu.

####4.1.2.1 Funkce
Zde popište veřejné metody třídy ve formě deklarace a popisu činnosti. Prosím nepopisujte metody, které nejsou nebo nemají být navenek viditelné.

Pokud již znáte typ parametrů, v deklaraci ho uveďte; pokud typ parametrů ještě neznáte, použijte pseudokód. Popis činnosti metody, způsob využití parametrů a význam návratové hodnoty uveďte slovně.

Pokud je pro uživatele metody zajímavý algoritmus, můžete ho také uvést (popřípadě ve formě stavového diagramu apod.)

Pokud je to zapotřebí, je možné metody rozdělit do skupin podle účelu do samostatných podsekcí. Pokud má třída veřejné atributy, je možné je popsat v samostatné sekci.

##4.2 Desktop

Tento podsystém má za úkol:
* přijmout, zpracovat, zobrazit a případně uložit data ze senzorů 
* zpracovávat uživateli zadaná metadata.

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
