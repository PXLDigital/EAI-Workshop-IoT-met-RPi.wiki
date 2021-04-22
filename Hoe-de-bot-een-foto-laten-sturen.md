Eerst zullen we uitleggen hoe een foto gemaakt wordt.

Voor we beginnen als eerste via het toevoegen van een library. 
```python
from picamera import PiCamera, Color
```
Daarna gaan we de resolutie van de camera instellen:
```python
camera = PiCamera()
camera.resolution = (640,480)
```
Hierna kunnen we beginnen met de code voor een foto. 
```python
camera.capture('/home/pi/Desktop/IOT_Workshop/image.jpg')
await ctx.send(file=discord.File('/home/pi/Desktop/IOT_Workshop/image.jpg'))
```
Als deze rij code wordt uitgevoerd, wordt er een foto gemaakt en opgeslagen in bovenstaande map.
Elke keer wordt hetzelfde bestand overschreven zodat er nooit teveel foto's moeten worden opgeslagen. 
Dit was de enige code voor een foto te maken. 




