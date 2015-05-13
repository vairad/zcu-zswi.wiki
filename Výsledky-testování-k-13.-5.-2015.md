## Způsob testování
Manuálně byly provedeny kompletní testy funkčnosti komponent a akcí v GUI viz dokument Testování GUI. U každé metody byly vyzkoušeny krajní meze vstupu (validní i nevalidní), poté byla vyzkoušena změna velikosti komponenty. 

Pro ověření jádra senzoru byly vytvořeny soubory se speciálními daty, které prověřují správnou interpretaci validování dat v aplikaci.

Další manuální testy byly prováděny v části systému komunikace Arduino > Desktop.

## GUI Výsledky
* Bylo provedeno testování 60 případů užití (možných interakcí uživatele) aplikace. 
* Během tohoto testování bylo objeveno 8 nedostatků, které znepříjemňovali práci s uživatelským prostředím.
* U méně výkonných počítačů jsme narazili na problém s vykreslováním grafů, tento problém se netýká laboratorních strojů.

## Jádro Výsledky
* Prostřednictvím GUI byla ověřena funkčnost metod pro validaci přijatých dat. 
* Metody analyzátoru dat byly ověřeny na předpřipravených datech. 

## Arduino Výsledky
* Nová smyčka pro odesílání dat do PC distribuuje data spolehlivě přes kabel. 
* V konfiguraci bluetooth modulu byla nalezena inkonzistence. Z tohoto důvodu byla vymyšlena procedura, obcházející tuto inkonzistenci. Proto nebylo možné provést kompletní testování bezdrátové komunikace. 
* Dále byla nalezena a odstraněna chyba ve veřejné knihovně pro e-health sensor shield, kde nebylo možné číst hodnoty z jednoho ze senzorů.

# Závěr testování
Aplikace je v tomto stavu připravena k předání zadavateli.