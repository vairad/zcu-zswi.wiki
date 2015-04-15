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
   * správný přepis EKG na řetězec (1)
 * celek
   * analýza paměťové náročnosti programu (3)

# Způsob testování
Testování této malé aplikace bude prováděno manuálně s využitím patřičného software (porovnání souborů atp.). Každý provedený test bude zaznamenán do dokumentu Testování xxx (xxx = testovaná část systému), pro možnost jeho snadného zopakování.
Aby bylo možné testování označit za hotové, musí projít všechny testy nad poslední verzí programu.

# Testovací data
Jde o data nutné k snadnému testování aplikace. Převážně se jedná o uměle vytvořená data.

* soubory s korektními daty
* soubory s poškozenými daty ze snímání (simuluje špatné odeslání zprávy)
* metadata několika uživatelů (pro ověření možnosti přepínat snímanou osobu)
* soubory s daty v mezních hodnotách (pro ověření korektního zobrazování grafů senzorů)

# Harmonogram testování
* testování jádra systému (18.-20.4.2015) Radek Vais
* testování Arduina (18.-23.4.2015) Štěpán Ševčík
* testování GUI PROMOTION (20.-25.4.2015) Radek Vais
* testování analýzy EKG (24.-29.4.2015) Denisa Tarantíková
* testování GUI SCIENCE (26.-29.4.2015) Radek Vais, David Jaroš
* testování paměťové náročnosti (29.4.-3.5.2015) Radek Vais, David Jaroš
* akceptační testování - testy pro kontrolu aplikace před odevzdáním (29.-30.4.)
