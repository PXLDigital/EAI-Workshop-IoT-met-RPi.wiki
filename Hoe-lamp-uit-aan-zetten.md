# Hoe lamp uit aan zetten

We kunnen de lamp aan/uit zetten door gebruik te maken van een relais. we sturen naar deze relais een hoog/laag zodat deze de lamp aan/uit zet.

eerst moeten we een aantal variabelen declareren zodat we onze relais kunnen aansluiten op pin 21. dit zodat we weten naar welke pin we een hoog/laag signaal moeten sturen. de variabel "gesloten" geeft ons in het programma de info als de relais gesloten of open is.

```python
#RELAIS declareren

GPIO.setmode(GPIO.BCM)
gpio2 = 21
gesloten = 0
GPIO.setup(gpio2,GPIO.OUT)
```

Nu we onze variabelen hebben gedeclareerd kunnen we aan de code beginnen. De eerste 2 lijnen zorgen dat je via discord de command kan laten uitvoeren. In de if statements bekijken we welke commando je uitvoert (open/gesloten) en word er gekeken als de relais momenteel open/gesloten staat.

```python
@bot.command()
async def schakelaar(ctx, switch : str):
    """De relais wordt aan en uit gezet (gesloten/open)."""
    switch = switch.lower()
    global gesloten
    if switch == 'gesloten' and gesloten == 0:
        GPIO.output(gpio2,GPIO.HIGH)
        gesloten = 1
        await ctx.send('RELAIS Gesloten')
    elif switch == 'open' and gesloten == 1:
        GPIO.output(gpio2,GPIO.LOW)
        gesloten = 0
        await ctx.send("RELAIS Open")
    elif switch == 'gesloten' and gesloten == 1:
        await ctx.send('RELAIS Is Al Gesloten!')
    elif switch == 'open' and gesloten == 0:
        await ctx.send("RELAIS Is Al Open!")
    else:
        await ctx.send('Commando niet herkend: gebruik gesloten/open')
```

Als je het commando "gesloten" geeft terwijl de relais al gesloten is heeft het geen nut om deze commando opnieuw uit te voeren en krijg je het bericht "RELAIS Is Al Gesloten!" terug. hetzelfde geldt als je "open" stuurt als de relais al open is.