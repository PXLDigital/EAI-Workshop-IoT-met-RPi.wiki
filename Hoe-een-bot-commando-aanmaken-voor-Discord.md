# Hoe een bot commando aanmaken voor Discord?

Om te beginnen met de communicatie tussen de Raspberry en Discord moet in de python code eerst de TOKEN en het kanaal ID aangepast worden in de code. 
```python
#Variabele voor token en channel_ID
TOKEN = 'PlaatsTokenHier'
CHANNEL_ID = PlaatsChannel_IdHier
```
Als deze waardes aangepast zijn in de code kan er gestart worden met het ontvangen en versturen van commando's. Als je in de code kijkt naar de regels vlak onder te token en channel_id zie je nog 2 regels code, in de eerste regel kan je een beschrijving meegeven voor de bot en op de tweede regel wordt een prefix meegegeven (in dit geval ?). Dit wil zeggen dat de code enkel zal reageren om commando's die beginnen met een ?.
```python
#Toegang token voor discord server
description = '''IOT Workshop - Discord Bot'''
bot = commands.Bot(command_prefix='?', description=description)
```

Om nu te kunnen reageren op een bericht dat je stuurt op het Discord kanaal moet je in de code een bot.command aanmaken die er voor zorgt dat je een bericht kan ontvangen en sturen. Kopieer daarvoor onderstaand stuk in de code. 
```python
@bot.command()
async def hello(ctx):
    """Says world"""
    await ctx.send("world")
```
Wanneer we nu onderstaand stuk code opslaan en uitvoeren op de raspberry **README TOEVOGEN OVER HOE CODE UPLOADEN EN COMPILEREN** kunnen we in de Discord sever ```?hello``` sturen. Als alles goed gaat antwoord de bot in je kanaal nu met ```world```. Als dit het geval is heb je het commando succesvol toegevoegd 🥳

We bekijken de code nu iets gedetailleerder:
- ```@bot.command()```: Geeft aan dat de code uitgevoerd moet worden als er een commando gestuurd wordt. Alle berichten die verstuurd worden vanaf je kanaal met de juist prefix (in dit geval ?) zullen dan behandeld worden. Let goed op dat wanneer je een commando stuurt je dit altijd direct achter de prefix zet zonder spatie.
- ```async def hello(ctx):```: De volgende regel code geeft het begin aan van een functie. Wanneer het commando overeenkomt met de ingestelde (in dit geval hello) zal de code uitgevoerd worden die binnen de functie staat. Merk op dat binnen de haakjes ctx staat. Dit is de context die automatisch meegestuurd wordt als je een bericht verzend. Deze heb je dan ook nodig om later terug te kunnen antwoorden op het bericht. 
- ```"""Says world"""```: Als je binnen de functie tussen 3 " een tekst schrijft zal deze opgenomen worden in de help functie van discord. Dit betekent dat wanneer de gebruiker ?help typte in het kanaal hij een bericht zal krijgen met deze tekst. Zo kan je info meegeven over wat de functie juist zal doen.
- ```await ctx.send('world')```: Deze regel zend het bericht world terug naar Discord. Om te zorgen dat dit bericht op de juiste plaats aankomt wordt gebruik gemaakt van de ctx die meegestuurd werd met het bericht dat ontvangen werd. 
