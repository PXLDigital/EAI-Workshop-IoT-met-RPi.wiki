Hier moeten we opnieuw een aantal basic dingen doen voordat we met de video kunnen beginnen. Deze library's en stukjes code worden al bij het stukje over de foto uitgelegd maar zullen we hier kort overlopen.

Voor we beginnen als eerste via het toevoegen van een library. 
```python
from picamera import PiCamera, Color
```
Daarna gaan we de resolutie van de camera instellen:
```python
camera = PiCamera()
camera.resolution = (640,480)
```

Als eerste hebben we een extra functie nodig om het type bestand aan te passen. Standaard wordt een video gemaakt in een .h264 bestand. Dit soort bestand kan niet worden doorgestuurd via de Discord bot. Dus moest deze eerst worden opgezet naar een .mp4 bestand.
```python
def convert_video(file_h264, file_mp4):
    # Record a 5 seconds video.
    camera.start_recording(file_h264)
    time.sleep(5)
    camera.stop_recording()
    # Convert the h264 format to the mp4 format.
    command = "MP4Box -add " + file_h264 + " " + file_mp4
    call([command], shell=True)
```
In bovenstaande functie staat zowel de code voor een video te maken als het omzetten naar een .mp4 bestand. 

In de code hieronder wordt de functie opgeroepen op de juiste manier. De functie moet worden opgeroepen met 2 locaties waar de bestanden moeten worden opgeslagen. 
```python
convert_video('/home/pi/Desktop/IOT_Workshop/video.h264', '/home/pi/Desktop/IOT_Workshop/video.mp4')
await ctx.send(file=discord.File('/home/pi/Desktop/IOT_Workshop/video.mp4'))
```
Als laatste moeten we het .mp4 bestand terug verwijderen. Indien we dit bestand niet verwijderen, kan dit later errors geven waardoor er verkeerde video's gestuurd worden.
Dit stuk code wordt toegevoegd onder het oproepen van de bovenstaande funtie.
```python
commando = "rm " +"/home/pi/Desktop/IOT_Workshop/video.mp4"
                    call([commando], shell=True)
```
