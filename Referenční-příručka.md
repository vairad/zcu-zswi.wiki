# Zapojení senzorů na desku
![Zapojení senzorů přední strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-Health_top_small.png)
![Zapojení senzorů zadní strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-health_diagram_bottom_small.png)

# Přenos hodnot mezi Arduinem a desktopem
## Odesílání hodnot z Arduina
Arduino po spuštění čte hodnoty ze senzorů a následně je odesílá ve formátu:

`[(T&<float>(\tP&<int>)(\tO&<int>)(\tV&<float>)(\tR&<float>)(\tH&<float>)(\tA&<int>)]\n`

Kde každá značka označuje senzorovou hodnotu podle následující tabulky. Kulaté závorky se ve skutečnosti neodesílají ale zde označují, že se (uzavřený celek) odesílá nebo neodesílá podle nastavení.

Značka | Senzor
--- | ---
T& | Teplota
P& | Puls
O& | Okysličení
V& | Vodivost pokožky ( GSR )
R& | Odpor pokožky ( GRS )
H& | Elektrokardiograf
A& | Poloha / akcelerometr

Toto odesílání je značně redundantní a má sloužit pro vyzkoušení komunikace a jednoduché rozlišení zpracovaných hodnot. Lze jej vylepšit prvotním odesláním pořadí značek a následným odesíláním holých hodnot a je třeba jej dále rozšířit o možnost výběru senzorů.