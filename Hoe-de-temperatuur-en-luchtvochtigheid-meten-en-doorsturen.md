# Hoe de temperatuur en luchtvochtigheid meten en doorsturen?
Probeer eerst een commando te maken genaamd 'meting'. Volg de uitleg "Hoe een bot commando aanmaken voor Discord?" om dit te doen.
Als dit gedaan is kunnen we binnen dit commando de meting uitvoeren en het resultaat doorsturen. Om de metingen uit te voeren maken we gebruik van een DHT11 sensor. Deze sensor kan zowel de temperatuur als de luchtvochtigheid meten.

Merk op dat vanboven in de start code de declaratie van de DHT sensor reeds gedeclareerd is op pin 18 (pin 18 is waar de sensor op het PCB aangesloten is):
```python
#DHT declareren
dht_sensor = Adafruit_DHT.DHT11
gpio = 18 #GPIO voor dht sensor
```

Hieronder wordt een stuk voorbeeld code gegeven dat de temperatuur en de luchtvochtigheid opmeet met de sensor. Dit is echter een stuk voorbeeld code dat nog niet volledig af is. Probeer dit stuk code aan te passen en toe te voegen aan een bot commando 'meting' zodat dit werkt:
```python
print('De temperatuur en luchtvochtigheid worden gemeten, even geduld. De resultaten worden zodadelijk verstuurd.')
humidity, temperature = Adafruit_DHT.read_retry(dht_sensor, 'PlaatsPinHier')    
print('Temp={0:0.1f}*C  Humidity={1:0.1f}%'.format(temperature, humidity))
```

**💡 Tips**
* In deze code wordt print gebruikt op de eerste en derde regel. Dit zal de output weergeven in de terminal. Probeer het commando print aan te passen zodat de meting weergegeven wordt in het Discord kanaal.
* Op de tweede regel staat tussen de haakjes dht_sensor (deze verwijst naar Adafruit_DHT.DHT11). Na de komma staat "'PlaatsPinHier'", pas dit aan naar de juiste variabele naam zodat de sensor op de juiste pin gevonden kan worden.

**📙 Uitbreiding**
* De functie op de tweede regel heeft de naam "Adafruit_DHT.read_retry". Dit betekent dat wanneer de meting niet geluk is de meting meerderen keren uitgevoerd wordt. Als na 15 pogingen de metingen nog niet gelukt is zal de functie een "none" teruggeven als waarde voor de variabele temperatuur en/of luchtvochtigheid. Kan je de code nu zo aanpassen dat de meting enkel geprint wordt als zowel de temperatuur en luchtvochtigheid correct gemeten zijn. Als de meting niet correct is print je het volgende: 'Ai, er ging iets mis bij het uitvoeren van de meting. Probeer het even opnieuw.'. Om dit te controleren kan je volgende code gebruiken ```humidity is not None and temperature is not None```. Je kan bijvoorbeeld werken met een If ... Else.


