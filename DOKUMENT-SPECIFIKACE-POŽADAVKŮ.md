# 1.	Úvod
## 1.1	Předmět specifikace
Jedná se o nový program pro získání, zpracování, ukládání a vizualizaci dat získaných pomocí E-health senzoru pro platformu Arduino.

Popište softwarový produkt, jehož požadavky se tato specifikace zabývá. Uveďte číslo verze. Pokud se specifikace týká jen části systému, tuto část zřetelně vymezte.
## 1.2	Typografické konvence
Dále v textu bude pro kombinaci Arduina s E-health senzorem používáno pouze označení Arduino.

Popište textové styly, způsob vyznačování nebo důležitější notace. Uveďte například, jestli se priorita obecných požadavků vztahuje i na všechny odvozené podrobné požadavky, nebo jestli má mít každý funkční požadavek svou vlastní prioritu.
## 1.3	Cílové publikum, návod ke čtení
tým, zadavatel, správce laboratoře, cvičící, přednášející

Uveďte seznam čtenářů, pro které je specifikace určena. Popište rozdělení zbytku specifikace.
## 1.4	Rozsah projektu
Aplikace bude sloužit jako demonstrace využití informatiky v medicíně např. při Dni otevřených dveří na FAV. Dále umožní pohodlně zaznamenávat naměřená data např. k vědeckým účelům.

Stručně popište specifikovaný software a jeho účel. Popište vztah systému k firemním cílům, podnikatelským strategiím. Jestliže máte vizi a rozsah projektu popsané jiným dokumentem, pouze se na něj odkažte. Pokud se jedná o specifikaci další verze inkrementálně vyvíjeného systému, popište také konkrétní rozsah této verze (podmnožiny dlouhodobé strategické vize dokumentu).
## 1.5	Odkazy

Zde uveďte úplný seznam dokumentů citovaných nebo odkazovaných v tomto DSP. Anotace všech dokumentů by měla být ve standardním formátu. Jedna možnost: Autoři (pokud jsou v dokumentu uvedeni), název, datum vydání a vydavatel. Pokud to není zřejmé, je třeba také uvést, odkud lze dokument získat (nejlépe URL). Pokud je odkazů velké množství, lze je uvést v příloze.
 
# 2.	Obecný popis
## 2.1	Kontext systému
Jedná se o nový systém, který bude využívat Arduino pro práci na osobním počítači. Existuje aplikace pro Android, která je pro potřeby analýzy dat příliš jednoduchá.

* Základní diagram komponent

Popište původ systému a jeho kontext.  Například jestli jde o dalšího člena rodiny produktů, náhradu existující aplikace, či úplně nový produkt. Pokud specifikace popisuje komponentu většího systému, jak tato komponenta do celkového systému zapadá. Nakreslete jednoduchý diagram znárodňující hlavní komponenty systému, vztahy mezi podsystémy a externí rozhraní. 
## 2.2	Funkce produktu
Bezdrátové získání dat z Arduina, jejich vizualizace a zaznamenání. Klasifikace EKG signálu.

Popište hlavní funkce softwarového produktu (stačí obecný přehled např. „příprava a tisk faktur“). Uveďte funkce tak, aby jejich soupis byl přehledný pro každého čtenáře dokumentu. Připojte obrázek hlavních skupin požadavků a vztahů mezi nimi (diagram datových toků, diagram případů užití, diagram tříd).
## 2.3	Třídy uživatelů
* PACIENT - osoba, na které jsou umístěny měřící přístroje.
* LAIK - osoba, která nemusí zcela rozumět problematice, ale z aplikace pochopí výsledky dat s jednoduchou nápovědou dokáže pacientovi nasadit senzory
* ODBORNÍK - osoba, která rozumí problematice a využije podrobného zobrazení zaznamenaných dat, nebo aplikaci využije pouze pro zaznamenání dat, dokáže nasadit pacientovi senzory

Popište třídy uživatelů, které budou produkt používat, a jejich hlavní vlastnosti.
## 2.4	Provozní prostředí
* QT, C/C++, Arduino, E-health senzory, soubory -> tabulkový editor,...
* ZČU (Den otevřených dveří, laboratoř)

Popište prostředí, ve kterém systém poběží – včetně hardwaru, typu a verze operačního systému, zeměpisného umístění uživatelů, serverů a databází. Uveďte seznam všech softwarových komponent a systémů, se kterými musí systém spolupracovat.
## 2.5	Omezení návrhu a implementace
Aplikace pro komponentu Arduino je omezena velikostí programové paměti zařízení (32Kb). 


Popište libovolné faktory, které omezují možnosti vývojářů, a důvody těchto omezení (konkrétní technologie, programovací jazyky, typy webových prohlížečů, formáty pro výměnu dat apod.)
## 2.6	Uživatelská dokumentace 
Uživatelské dokumentace bude obsahovat:
* Návod k použití systému
* Návod k správnému umístění senzorů
* API k použití aplikace pro Arduino ??????????????????????????????????????????????


Uveďte seznam všech součástí uživatelské dokumentace, která se bude se systémem dodávat (uživatelské manuály, online nápověda, průvodci, atd.)
## 2.7	Předpoklady a závislosti


Uveďte všechny známé předpoklady, které mohou ovlivnit požadavky v tomto dokumentu (např. plánované komponenty získané od jiných dodavatelů). Pokud jsou tyto předpoklady nepravdivé (nesdílené, či mění se), dojde k problémům, některé předpoklady mohou být pro projekt rizikové. Popište také všechny závislosti projektu na vnějších okolnostech, na které nemáte přímý vliv.
# 3.	Funkce systému

Tato šablona je uspořádána podle funkcí sytému, funkční požadavky však můžete třídit i jiným způsobem. Popis funkčních požadavků bude tvořit většinu DSP. Požadavky specifikujte tak podrobně, aby jejich popis postačoval jak pro návrh systému, tak pro otestování systému na shodu s požadavkem.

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
Jedná se o část systému, která se stará o příjem dat naměřených .
priorita VYSOKÁ
### 3.2.2	Události a odpovědi

### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: příjem dat z Arduina pomocí BT.
* POŽADAVEK-2: základní zobrazení/uložení získaných dat
* POŽADAVEK-3: ovládání právě snímaných dat (zpráva do Arduina)
* POŽADAVEK-4: ovládání začátku a konce snímání (zpráva do Arduina)

## 3.2	Modul PROMOTION
### 3.2.1	Popis a priorita
Jedná se o šablonu uživatelského rozhraní vhodnou pro prezentaci systému široké veřejnosti.
priorita STŘEDNÍ
### 3.2.2	Události a odpovědi

### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné a intuitivní uživatelské ovládání právě snímaných dat
* POŽADAVEK-3: snadné a intuitivní uživatelské ovládání začátku a konce snímání
* POŽADAVEK-4: robustnost aplikace

## 3.2	Modul SCIENCE
### 3.2.1	Popis a priorita
Jedná se o šablonu uživatelského rozhraní vhodnou pro záznam a detailní zobrazení naměřených hodnot.
priorita STŘEDNÍ
### 3.2.2	Události a odpovědi

### 3.2.3	 Funkční požadavky
* POŽADAVEK-1: základní zobrazení získaných dat
* POŽADAVEK-2: snadné a intuitivní uživatelské ovládání právě snímaných dat
* POŽADAVEK-3: snadné a intuitivní uživatelské ovládání začátku a konce snímání
* POŽADAVEK-4: robustnost aplikace
* POŽADAVEK-4: detail konkrétního senzoru

# 4.	Požadavky na vnější rozhraní
## 4.1	Uživatelská rozhraní
Víc oken
* hlavní okno správa systému
 - zjednodušené informace o senzorech (dlaždice)
 - stavová řádka
* speciální pro konkrétní senzor
* 2 možnosti zobrazení - pro demonstraci a pro záznam naměřených dat
* Možnost nastavení snímání po určitý čas (např. 2 minuty)

Popište logické vlastnosti každého z uživatelských rozhraní, které systém potřebuje (např. odkazy na GUI standardy; standardy týkající se fontů, obrázků, ovládacích prvků; možnosti rozlišení obrazovky, standardní tlačítka, která se mají objevit na každé obrazovce; klávesové zkratky; pravidla pro zobrazení zpráv; pravidla ohledně lokalizace softwaru; pomůcky pro postižené apod.)
## 4.2	Hardwarová rozhraní
* E-health version 2.0 - senzory: EKG, GSR, teplota, akcelerometr, okysličení a puls
* Arduino UNO

Popište vlastnosti každého hardwarového rozhraní mezi softwarovými a hardwarovými komponentami systému (např. seznam podporovaných zařízení, datová a řídící rozhraní, použité komunikační protokoly apod.)
## 4.3	Softwarová rozhraní
* C/C++ (Qt) - "libovolný" operační systém
* Knihovna E-health senzoru

Popište rozhraní mezi vyvíjeným softwarem a konkrétními verzemi dalších softwarových komponent, například databází, OS, knihoven, integrovaných komponent, ad. Popište princip komunikace, zprávy, data a řídící signály, které si systém s těmito komponentami vyměňuje. Popište sdílená data. Uveďte služby, na kterých závisí externí softwarové komponenty.
## 4.4	Komunikační rozhraní
BT, ukládané soubory

Popište požadavky na všechny komunikační funkce, které bude systém používat (e-mail, webový prohlížeč, protokoly, elektronické formuláře, ad.). Popište formát pro výměnu zpráv, zabezpečení komunikačních kanálů, šifrování, přenosové rychlosti, synchronizační mechanismy.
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