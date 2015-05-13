Před zprovozněním arduinové smyčky je třeba obstarat několik málo maličkostí popsaných v následujícím návodu:

## Instalace Arduino IDE

Oficiální prostředí Arduino IDE je potřeba pro nahrávání programu na desku Arduino a pro umožnění sériové komunikace pomocí kabelového spojení.
Toto prostředí lze stáhnout na [oficiálních stránkách](http://www.arduino.cc/en/Main/Software).

## Konfigurace desky Arduino

Je třeba nejdříve nahrát funkčnost na desku, to se provede tak, že se ve vývojovém prostředí Arduino otevře zdrojový kód a stisknutím tlačítka, které je na následujícím obrázku označeno červeným kroužkem, nahraje na desku. 
![Prostředí po otevření zdrojového kódu](https://raw.githubusercontent.com/vairad/zcu-zswi/master/resources/repo_img/arduino_ide_01.png)

### Kabelové rozhraní

Pokud se mají měření přenášet pomocí kabelu, je třeba před nahráním kódu na desku zkontrolovat si, že je řádek, zeleně podtržený na předchozím obrázku, zakomentovaný (je zašedlý a na začátku jsou dvě lomítka).


Po úspěšném nahrání kódu na desku by se měla ve spodní části okna měla objevit následující hláška: 

![Hláška potvrzující nahrání kódu](https://github.com/vairad/zcu-zswi/blob/master/resources/repo_img/arduino_ide_02.png)

### Bluetoothové rozhraní
tba 
