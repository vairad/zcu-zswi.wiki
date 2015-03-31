# Zapojení senzorů na desku
![Zapojení senzorů přední strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-Health_top_small.png)
![Zapojení senzorů zadní strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-health_diagram_bottom_small.png)

# Přenos hodnot mezi Arduinem a desktopem

Mezi Arduinem a Desktopem probíhá přenos zpráv po sériovém portu, který je implementován kabelově anebo synchronizovaným zařízením typu bluetooth. Komunikace probíhá obousměrně, tedy arduino vysílá měřené hodnoty a desktop vysílá správní zprávy.

## Odesílání hodnot z Arduina
Arduino po spuštění čte hodnoty ze senzorů a následně je odesílá ve formátu:

`[<1. značka>&<1. hodnota>\t<2. značka>&<2. hodnota>\t ... \t<n-tá značka>&<n-tá hodnota>]\n`

Kde každá značka označuje senzorovou hodnotu podle následující tabulky. Kulaté závorky se ve skutečnosti neodesílají ale zde označují, že se (uzavřený celek) odesílá nebo neodesílá podle nastavení.

Značka | Senzor                     | Bitové odsazení | Datový typ
---    | ---                        | ---             | ---
T&     | Teplota                    | 0 / 10000000    | float
P&     | Puls                       | 4 / 00001000    | int
O&     | Okysličení                 | 5 / 00000100    | int
V&     | Vodivost pokožky ( GSR )   | 1 / 01000000    | float
R&     | Odpor pokožky ( GRS )      | 2 / 00100000    | float
H&     | Elektrokardiograf          | 3 / 00010000    | float
A&     | Poloha / akcelerometr      | 6 / 00000010    | unsigned int
F&     | Airflow / proudění vzduchu | 7 / 00000001    | int

Toto odesílání je značně redundantní a má sloužit pro vyzkoušení komunikace a jednoduché rozlišení zpracovaných hodnot. Lze jej vylepšit prvotním odesláním pořadí značek a následným odesíláním holých hodnot a je třeba jej dále rozšířit o možnost výběru senzorů.

## Odesílání příkazů Arduinu desktopem

Arduino reaguje na příkazy složené ze dvou slov, nejprve zjišťuje správný počet částí a pak zjišťuje validitu příkazového slova. Pokud byl zadán validní příkaz, ověří správnost poskytnutého parametru (druhé části) a následně příkaz vykoná. Všechny příkazy jsou nezávislé na velikosti písmen. S výjimkou příkazu SET záleží pouze na prvním písmenu příkazu i argumentu.

### Příkaz SET xxxxxxx

Nastaví zapnutí senzorů podle odsazení bitů podle výše uvedené tabulky. Pokud je ale příkaz přijat s argumentem délky různé od počtu senzorů, neprovádí nic.

### Příkazy *E x* a *D x*

Příkazy Enable a Disable zjišťují, zda značka *x* odpovídá jedné ze značek senzorů vypsaných v tabulce výše. Pokud ano, příslušící senzor zapne nebo vypne, jinak neeprovádí nic.