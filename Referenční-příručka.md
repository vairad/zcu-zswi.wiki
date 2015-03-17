#Přenos hodnot mezi Arduinem a desktopem
## Odesílání hodnot z Arduina
Arduino po spuštění čte hodnoty ze senzorů a následně je odesílá ve formátu:

`T&<float>#P&<int>#O&<int>#V&<float>#R&<float>#H&<float>#A&<int>\n`

Kde každá značka označuje senzorovou hodnotu podle následující tabulky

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