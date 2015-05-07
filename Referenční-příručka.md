# Zapojení senzorů na desku
![Zapojení senzorů přední strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-Health_top_small.png)
![Zapojení senzorů zadní strana](http://skin.cdn-libelium.com/frontend/default/cooking/images/catalog/documentation/e_health_v2/e-health_diagram_bottom_small.png)

# Přenos hodnot mezi Arduinem a desktopem

Mezi Arduinem a Desktopem probíhá přenos zpráv po sériovém portu, který je implementován kabelově anebo synchronizovaným zařízením typu bluetooth. Komunikace probíhá obousměrně, tedy arduino vysílá měřené hodnoty a desktop vysílá správní zprávy.

## Zprávy odesílané Arduinem
Arduino po spuštění čte hodnoty ze senzorů a následně je odesílá v jednom z následujících formátů:

  * `[X.XXXXXX]\n`
  * `[X.XXXXXX\tA####]\n`

U těchto formátů formu udržují hranaté závorky ohraničující kažkou zprávu z obou stran. Všechny zprávy obsahují část 'X.XXXXXX', která odpovídá hodnotě naměřené na senzoru EKG.
Mimo tohoto formátu mohou zprávy také přicházet v podobném formátu, kde za hodnotou senzoru EKG je ještě znak odsazení '\t', písmeno (v druhém formátu označeno jako A) značící druhý senzor a hodnota (####) měřeného senzoru.

## Tabulka senzorů

Podle této tabulky lze rozpoznat, jaké hodnoty jakých senzorů přichází po komunikačním rozhraní. Pro přijímací zařízení je z této tabulky důležitá značka senzoru, název odpovídajícího senzoru a počet desetinných míst.
Identifikace senzoru je zde zahrnuta pouze z programátorského hlediska.

Značka | Senzor                     | Počet desetinných míst | Identifikace senzoru
---    | ---                        | ---                    | ---
-      | Elektrokardiograf          | 6                      | 0 / S_EKG
F      | Airflow / proudění vzduchu | 0                      | 1 / S_AIRF
C      | Vodivost pokožky ( GSR )   | 2                      | 2 / S_COND
R      | Odpor pokožky ( GRS )      | 2                      | 3 / S_RESI
P      | Puls                       | 0                      | 4 / S_BPM
O      | Okysličení                 | 0                      | 5 / S_SPO2
T      | Teplota                    | 0                      | 6 / S_TEMP
A      | Poloha / akcelerometr      | 0                      | 7 / S_ACCE
