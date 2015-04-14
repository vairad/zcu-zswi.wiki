# Cíle testování
Cíle testování – definice toho, co očekáváme přesně od provedení testů nad softwarem. Někdy to může být jen ověření nové funkčnosti, jindy naopak kompletní otestování celé aplikace.

 * ověření funkčnosti aplikace
 * testování ovladatelnosti GUI aplikace
 * odhalení špatné práce s pamětí, případně její optimalizace

# Seznam testovaných oblastí
Za každou částí je uvedena priorita a důkladnost prováděných testů oblasti (1 = nejvyšší).

 * Arduino
   * kvantita přenášených dat (1)
   * reakce na zprávy z PC (2)
 * GUI
   * kontrola reakce všech komponentů GUI viz dokument Testování GUI (2)
   * "zamrzání" aplikace (1)
   * správné zobrazení textů (kódování) (1)
 * core
   * správné přiřazení odposlechu senzorů (senzor je posluchač dat z DataManageru) (1)
   * správná interpretace poškozených dat (zahození) (1)
 * celek
   * analýza paměťové náročnosti programu (3)

# Způsob testování

Testování této malé aplikace bude prováděno převážně manuálně s využitím patřičného software.

# Testovací data
    * soubory s poškozenými daty ze snímání
    * soubory s korektními daty
    * různí metauživatelé

# Harmonogram testování
