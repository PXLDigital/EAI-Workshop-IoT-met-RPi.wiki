# Hoe security aan-uit zetten a.d.h.v. de bot?

Als we de wiki "Hoe de bot een bericht laten sturen wanneer er beweging wordt gedetecteerd?" gelezen hebben merken we op dat er geen commando gebruikt wordt om de bewegingsdetectie aan of uit te zetten. Daarom wordt in deze wiki uitgelegd hoe je de bewegingsdetectie in/uit kunt schakelen. 

Eerst moeten we een commando aanmaken die het de beveiliging in/uit schakelt. Dit stukje code controleert ook of de beveiliging al actief is. Dan print hij "Alarm is al ingeschakeld". 
```python
@bot.command()
async def beveiliging(ctx, alarm : str):
    """Het alarm wordt aan en uit gezet (aan/uit)."""
    alarm = alarm.lower()
    global alarmActief
    if alarm == 'aan' and alarmActief == 0:
        alarmActief = 1
        await ctx.send('Alarm wordt ingeschakeld')
    elif alarm == 'uit' and alarmActief == 1:
        alarmActief = 0
        await ctx.send("Alarm wordt uitgeschakeld")
    elif alarm == 'aan' and alarmActief == 1:
        await ctx.send('Alarm is al ingeschakeld')
    elif alarm == 'uit' and alarmActief == 0:
        await ctx.send('Alarm is al uitgeschakeld')
    else:
        await ctx.send('Commando niet herkend: gebruik aan/uit')
```
De volgende stap is een paar if-statements toevoegen aan de bestaande code van de wiki "Hoe de bot een bericht laten sturen wanneer er beweging wordt gedetecteerd?". Deze if-statements kijken of de globale variabelen "alarmActief" (deze wordt hoog of laag gemaakt in de bovenstaande code) hoog is. 
```python
#Stuurt "motion detected" bij beweging
async def motionDetection():
    await bot.wait_until_ready()
    channel = bot.get_channel(CHANNEL_ID) 
    msg_sent = False

    while True:
        try:
            if alarmActief == 1:
                time.sleep(0.1)
                current_state = GPIO.input(pir_sensor)
                if current_state == 1:
                    if not msg_sent:
                        await channel.send('Beweging gedetecteerd')
                        convert_video('/home/pi/Desktop/IOT_Workshop/video.h264', '/home/pi/Desktop/IOT_Workshop/video.mp4')
                        await channel.send(file=discord.File('/home/pi/Desktop/IOT_Workshop/video.mp4'))
                        commando = "rm " +"/home/pi/Desktop/IOT_Workshop/video.mp4"
                        call([commando], shell=True)
                        msg_sent = True
                    else:
                        msg_sent = False
                    #print("GPIO pin %s is %s" % (pir_sensor, current_state)) # motion detected
                    time.sleep(4) # wait 4 seconds for PIR to reset.
        except KeyboardInterrupt:
            GPIO.cleanup()
        await asyncio.sleep(1)
```

Bij het declareren van de PIR motion detector moet je nog alarmActief declareren: 
```python
alarmActief = 0
```