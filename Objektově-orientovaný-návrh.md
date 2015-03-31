#OBJEKTOVÝ NÁVRH APLIKACE

#Obsah

* [[1 Úvod|Objektově-orientovaný-návrh#1-Úvod]]
* [[2 Kontext a architektura systému|Objektově-orientovaný-návrh#2-kontext-a-architektura-systému]]
* [[3 Typy informací zpracovávané systémem|Objektově-orientovaný-návrh#3-typy-informací-zpracovávané-systémem]]
* [[4 Podsystémy|Objektově-orientovaný-návrh#4-podsystémy]]
* [[5 Přiřazení programátorů|Objektově-orientovaný-návrh#5-Přiřazení-programátorů]]

#1 Úvod 

Tento dokument slouží jako návod pro tvorbu a využití částí systému. V dalších kapitolách bude podrobně popsán kontext, smysl a součinnost jednotlivých podsystémů a jejich komponent.

##1.1 Účel systému 

Tento systém bude využívat platformu Arduino s e-Health senzorem k získání dat a desktopovou aplikaci, pomocí které se bude ovládat hardware a zpracovávat přijatá data. Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.

##1.2 Slovníček definic, pojmů a zkratek

* Arduino: v tomto projektu je uvažována kombinace Arduino UNO s E-health senzor platformou. 
* Charakteristické podřetězce: jednotlivé úseky křivky EKG budou označeny písmeny, tato písmena tvoří v chronologickém pořadí charakteristické podřetězce signálu.
* EKG: elektrokardiogram - záznam časové změny elektrického potenciálu způsobeného srdeční aktivitou.

##1.3 Odkazy na další dokumenty 

* Dokument specifikace požadavků - [[Github WIKI|DOKUMENT-SPECIFIKACE-POŽADAVKŮ]]
* knihovna ArduPi (Cooking Hacks) - [[online | http://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge?utm_source=banner_raspberry&utm_medium=banner#step4]]
* Referenční příručka Arduino [[Github WIKI|Referenční-příručka]]

#2 Kontext a architektura systému
##2.1 Kontext systému
![Diagram případů užití](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/use_case.png)

##2.2 Architektura systému, přehled podsystémů
![Diagram komponent systému](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/soucinnost_komponent.png)

Systém je rozdělen do dvou podsystémů.
* První podsystém je aplikace pro platformu Arduino
* Druhý podsystém je GUI aplikace pro desktop

##2.3 Zvolená technologie

* Arduino:
 * C/C++ - jazyk pro programování platformy Arduino
 * knihovna ArduPi Cooking Hacks) - [[online | http://www.cooking-hacks.com/documentation/tutorials/raspberry-pi-to-arduino-shields-connection-bridge?utm_source=banner_raspberry&utm_medium=banner#step4]]

* Desktop:
 * framework QT - podpora mnoha operačními systémy (snadná přenositelnost)
 * C/C++ - vychází z volby použití frameworku Qt

#3 Typy informací zpracovávané systémem

##3.1 Formát komunikace Arduino - Desktop

Pro komunikaci mezi Arduinem a Desktopem je použita sériová linka, zprostředkovaná technologií Bluetooth nakonfigurovaná na rychlost 115200 Baud.

Arduino bude posílat a reagovat na ASCII znaky s jasně interpretovanou hodnotou viz Referenční příručka Arduino ([[Github WIKI|Referenční-příručka]])

##3.2 Formát výstupních souborů

Jako výstup záznamu signálu bude vytvoření složky dle jména měřeného pacienta, ve které budou umístěny soubory z jednotlivých měření s názvy dle data a času provádění měření. Každý soubor bude obsahovat časový záznam měření (jeden řádek souboru = naměřené hodnoty během jednoho měření). První řádek souboru bude vždy záhlaví tabulky s informacemi o datech (zvolených senzorech). Půjde o soubory formátu .csv a každý senzor (sloupec) bude oddělen znakem '**_;_**'. Ve složce pacienta bude taktéž umístěn soubor s metadaty pacienta.

#4 Podsystémy

Systém se skládá ze dvou podsystémů: Jauvajs Desktop, systém zpracovávající naměřené hodnoty, a Jauvajs Ino, systém zajišťující čtení hodnot na senzorech a jejich následné odesílání.

##4.1 Jauvajs Ino

Tento podsystém běží na platformě Arduino. Má za úkol odečíst data ze senzorů a odeslat je pomocí Bluetooth do počítače s aplikací.

Aplikace na Arduino je strukturovaně rozdělená na dva uzavřené moduly: **setup()** (příprava) a **loop()** (smyčka). Po spuštění se jednou provede výkonná část modulu příprava a poté se do nekonečna (respektive do ukončení napájení) provádí výkonná část modulu smyčka.

Komunikace s aplikací Desktop probíhá po sériovém portu, jež primárně představuje rozhraní technologie bluetooth ale také může být zprostředkováno přes USB kabel. Je doporučeno nezapínat zařízení s oběma rozhraními souběžně, protože implementace komunikace nelze rozlišit.

###4.1.2 Modul příprava

Prvotně nastaví komunikační rychlost a provede inicializaci rozhraní bluetooth pomocí série příkazů, dále inicializuje senzor pro měření pulzu a okysličení a senzor zkoumající polohu (akcelerometr). Nakonec už jen nastaví signál přerušení měřiči pulsu a okysličení. Ostatní senzory měří hodnoty bez dalších inicializací.

Po provedení inicializací zahájí smyčku, ve které vysílá informační zprávu aby aplikace prohledávající porty mohla zjistit, na kterém portu Jauvajs Ino vysílá. Tuto zprávu opakuje, dokud neobdrží požadovanou značku. Po obdržení specifikované značky se dostane do modulu smyčka.

###4.1.3 Modul smyčka

Pravidelně snímá hodnoty soustavně měřené senzory pomocí funkcí poskytnutých knihovnou e-Health Sensor Platform. Tyto hodnoty pak ve formátu uvedeném v [[Referenční příručce|Referenční-příručka]] odesílá na sériový port. Mimo čtení a odesílání hodnot se také ve smyčce pravidelně čte vstup ze sériového portu a pokud je zjištěn validní příkaz, provede se příslušná aktivace nebo deaktivace senzorů. Tyto příkazy jsou také popsány v [[Referenční Příručce|Referenční-příručka]].

##4.2 Jauvajs Desktop

Tento podsystém má za úkol:
* přijmout, zpracovat, zobrazit a případně uložit data ze senzorů 
* zpracovávat uživateli zadaná metadata.

Základní funkcionalita a mechanismus systému:
![Sekvenční diagram](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/sekvencni_diagram.png)

###4.2.1 Přehled tříd

![Class diagram](https://github.com/vairad/zcu-zswi/blob/master/dokumentace/class.png)

####4.2.1.2 Interface IMiner

Jde o rozhraní deklarující požadavky na získávání dat z aplikace. Implementací tohoto deklaruje využití formátu komunikace (viz [[Referenční příručka|Referenční-příručka]])

##### Metody

* void **sendMessage(char* s)**;
 * Tato metoda je odpovědná za korektní odeslání dat směrem do Arduina.
* char* **getLastIncoming()**;
 * Tato metoda navrací řetězec poslední zprávy, pokud už byla poslední zpráva předána vrací _null_.

#### 4.2.1.3 Interface IAnalyzovatelny

Rozhraní zaručuje podporu pro analýzu přijatých dat ze senzoru

##### Metody
* int **getVysledekAnalyzy()**;
 * Tato metoda vrací číselnou hodnotu ze stupnice semaforu zdánlivé "zdravosti" pacienta.
* void **analyzuj(_DataSenzoru_)**;
 * Tato metoda je zodpovědná za zpracování dat.
* char* **getZprava()**;
 * Tato metoda vrací textovou zprávu o výsledku analýzy.

#### 4.2.1.4 Interface IPracujici

Rozhraní, které umožňuje předat poslední příchozí data ze senzoru.

##### Metody

* void **předejData(float ...)**
 * Tato metoda zaručuje předání poslední příchozí hodnoty konkrétnímu senzoru. 

####4.2.1.4 Interface IZobrazitelny

Toto rozhraní zaručuje možnost vykreslit výsledky, respektive data senzoru.

##### Metody
* boolean **validujData()**;
 * Metoda, která rámcově zkontroluje, zda uložená data mohou být daty ze senzoru.
* QScene **getSceneGraf()**;
 * Metoda vrací QScene grafu k zobrazení
* QScene **getSceneAnalyza()**;
 * Metoda vrací QScene semaforu výsledku. Pokud senzor nebyl analyzován, vrací prázdnou scénu.

####4.2.1.4 Třída DataManager

Tato třída je zodpovědná za získání dat pomocí IMiner a předání konkrétních hodnot konkrétním objektům IPracujici.

##### Konstruktor

* **DataManager(IMiner)**
 * V konstruktoru této třídy je třeba předat instanci IUlozitelny a IMiner, pomocí které bude možné získat data do aplikace. 

##### Metody
* **void predejData()**
 * Metoda která získá záznam z IMiner, rozdělí ho na konkrétní hodnoty a ty následně předá zaregistrovaným senzorům.
* **boolean zaregistrujSenzor(IPracujici senzor, char typSenzoru)**
 * Metoda, která registruje senzor ke specifickému typu dat. Návratová hodnota signalizuje úspěch.
* **boolean odeberSenzor(IPracujici)**
 * Metoda, která vyřadí senzor z odběru dat. Návratová hodnota signalizuje úspěch.

####4.2.1.5 Třída ArduinoMiner

Tato třída implementuje rozhraní IMiner. K získání dat využívá Bluetooth komunikaci s fyzickým zařízením Arduino.

####4.2.1.6 Třídy Senzorů

Tyto třídy implementují rozhraní IPracujici a IZobrazitelny (případně i IAnalyzovatelny). Každá třída si musí interně uchovávat historii zobrazovaných dat.

##### Třída EKGSenzor

Tato třída implementuje rozhraní IAnalyzovatelny. K analýze využívá třídy PrepisovacEKG a AnalyzatorEKG.

####4.2.1.7 Třída PrepisovacEKG

Tato třída obsahuje algoritmus přepisu EKG signálu na řetězec a všechny konstanty spojené s nastavením samotného přepisu. Výsledky se získají pomocí statických metod.

##### Metody

* boolean **nastavData(float[])**
 * Metoda, která zajistí předání odkazu na pole dat ke zpracování.
* int **prepišData()**
 * Metoda, která provede přepsání, respektive vytvoření charakteristického řetězce signálu. Vrací chybovou hodnotu procesu nebo 0, pokud vše proběhlo bez komplikací.
* char* **getRetezec()**
 * Metoda, která vrátí odkaz na vygenerovaný řetězec.

####4.2.1.8 Třída AnalyzatorEKG

Tato třída se stará o statickou analýzu charakteristického řetězce signálu EKG. 

##### Metody
* boolean **nastavPriznak(char[] podretezec)**
 * Metoda která nastaví právě zpracovávaný příznak.
* int **sledujCetnost()**
 * Metoda, která spočte výskyt podřetězců s maximální vzdáleností n. (Vzdálenost n závisí na dalším zkoumání a testování) 
* int **urciOdchylkuOdPriznaku()**
 * Metoda, která určí průměrnou odchylku nalezených podřetězců.

####4.2.1.9 Interface IUlozitelny
Obstarává meziplatformní ukládání dat 

##### Metody
* boolean **ulozMetaData()**;
 * Uloží seznam metadat do datového úložiště

* QScene **ulozZaznam()**;
 * Uloží nahraný záznam do souboru

* QScene **pridejRadek()**;
 * Ukládá do paměti jednotlivá data ze senzorů, která se později uloží do souboru

####4.2.1.10 Třída FileMiner
Implementuje rozhraní IMiner, jejím úkolem je v co nejkratším čase načíst data ze souboru a odeslat je.

####4.2.1.11 Třída TestMiner
Generuje provoz dle specifikace Arduina, nahrazuje jeho fyzickou přítomnost. 

####4.2.1.12 Třída MainWindow
Hlavní okno aplikace, které zodpovídá za zobrazování senzorů. Dědí od třídy QWindow a zprostředkovává otevírání dalších oken aplikace.

####4.2.1.12 Třída SenzorDialog
Zodpovídá za aktivaci a deaktivaci jednotlivých senzorů.

####4.2.1.12 Třída MetaDialog
Slouží k úpravě metadat, které předává třídě Datamager.

####4.2.1.13 Třída DetailedWindow
Obstarává detailní vizualizaci naměřených dat ze senzoru (EKG).

####4.2.1.14 Třída SenzorWidget
Má za úkol zobrazit jeden konkrétní senzor IZobrazitelny ve widgetu.

#5 Přiřazení programátorů
* Modul Arduino - Štěpán Ševčík
* Klasifikační třídy a třída EKG - Denisa Tarantíková
* Třídy z user interface a implementace rozhraní IZobrazitelny - David Jaroš, Radek Vais
* Třída ArduMiner a DataManager a implementace IPracujici - Jakub Záruba