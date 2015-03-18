# Zapojení senzorů na desku
![Zapojení senzorů přední strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-Health_top_small.png)
![Zapojení senzorů zadní strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-health_diagram_bottom_small.png)

# Přenos hodnot mezi Arduinem a desktopem
## Odesílání hodnot z Arduina
Arduino po spuštění čte hodnoty ze senzorů a následně je odesílá ve formátu:

`[(T&<float>(\tP&<int>)(\tO&<int>)(\tV&<float>)(\tR&<float>)(\tH&<float>)(\tA&<int>)]\n`

Kde každá značka označuje senzorovou hodnotu podle následující tabulky. Kulaté závorky se ve skutečnosti neodesílají ale zde označují, že se (uzavřený celek) odesílá nebo neodesílá podle nastavení.

Značka | Senzor                  | Bitová vlajka
--- | ---                        | ---
T&  | Teplota                    | 00000001 / 1
P&  | Puls                       | 00010000 / 16
O&  | Okysličení                 | 00100000 / 32
V&  | Vodivost pokožky ( GSR )   | 00000010 / 2
R&  | Odpor pokožky ( GRS )      | 00000100 / 4
H&  | Elektrokardiograf          | 00001000 / 8
A&  | Poloha / akcelerometr      | 01000000 / 64

Toto odesílání je značně redundantní a má sloužit pro vyzkoušení komunikace a jednoduché rozlišení zpracovaných hodnot. Lze jej vylepšit prvotním odesláním pořadí značek a následným odesíláním holých hodnot a je třeba jej dále rozšířit o možnost výběru senzorů.