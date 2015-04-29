#Výsledky testování k 29. 4. 2015

## Způsob testování
Manuálně byly provedeny kompletní testy funkčnosti komponent a akcí v GUI viz dokument Testování GUI. Každá metoda byla testována metodicky, a tedy byly vyzkoušeny krajní meze vstupu (validní i nevalidní), poté byla vyzkoušena změna velikosti komponenty. 

Pro ověření jádra senzoru byly vytvořeny soubory se speciálními daty, které prověřují správnou interpretaci validování dat v aplikaci.

Další manuální testy byly prováděny v části systému komunikace Arduino > Desktop.

## GUI Výsledky
Bylo provedeno testování 30 případů užití (možných interakcí uživatele) aplikace. Během tohoto testování byly objeveny a odstraněny 4 závažné chyby. A vzniklo 10 požadavků na ergonomické parametry aplikace.

## Jádro Výsledky
Prostřednictvím GUI byla ověřena funkčnost metod pro validaci přijatých dat.

## Arduino Výsledky
Během testování přenosu dat byla odhalena špatná analýza technologie. Arduino není schopné v reálném čase zpracovávat data dostatečně rychle (50 záznamů/s). A vzešel popud pro přepracování této části systému.

# Závěr testování
Aplikace v tomto stavu není připravena na předání zadavateli.