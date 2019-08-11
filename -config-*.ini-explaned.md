## /config/*.ini explaned

***/config/catch.ini***
```ini
[Catcher]
AutoBal = True                                 ; If True this will auto collect pokedex rewards
CatchDelay = 750                               ; The delay the bot should wait before catching the pokemon
PokeWhitelist = Bulbasaur, Ivysaur, Venusaur   ; The list of pokemon you want to catch. Must be spelled correctly, and capital first letter
[Stats]
Visible = True                                 ; If True this will display catch stats
Totals = True                                  ; If True this will display total lifetime catch stats if catch stats are visible
MostCaught = True                              ; If True this will display your most caught pokemon
Money = True                                   ; If True this will display your current ballance
```

***/config/counts.ini***
```ini
[Catches]
Seen = 798                                     ; This is how many pokemon you have seen total
Caught = 797                                   ; This is how many pokemon you have caught total
Legendary = 0                                  ; This is how many legendary pokemon you have caught total
Mythical = 0                                   ; This is how many mythic pokemon you have caught total
UltraBeast = 0                                 ; This is how many ultra beast pokemon you have caught total
Event = 0                                      ; This is how many event pokemon you have caught total
Custom = 0                                     ; This is how many custom selected pokemon you have caught total [set in notifications.ini]
Shiny = 1                                      ; This is how many shiny pokemon you have caught total
[MostCaught]
Popular = Skiddo                               ; This is your most caught pokemon ever
PopularCount = 8                               ; This is how many you have caught of that pokemon
[Levels]
Level = 278                                    ; This is how many levels you have gained in total
Evolution = 2                                  ; This is how many evolutions you have gained in total
[Money]
Credits = 132125                               ; This is how many credits you currently have
```

***/config/levels.ini***
```ini
[Leveler]
AutoLevel = True                               ; If True this will auto select the next pokemon either from queue or latest
LevelQueue = 4076, 4693, 701, 917              ; There are the pokemon to select first else will select latest if empty
[Stats]
Visible = True                                 ; If True this will display level & evolution stats   
Totals = True                                  ; If True this will display total level & evolution stats 
```

***/config/notifications.ini***
```ini
[Notifications]
Legendary = True                               ; If True this will DM you when you catch a legendary pokemon
Mythical = True                                ; If True this will DM you when you catch a mythic pokemon
UltraBeast = True                              ; If True this will DM you when you catch a ultra beast pokemon
EventPkmn = True                               ; If True this will DM you when you catch a event pokemon
Shiny = True                                   ; If True this will DM you when you catch a shiny pokemon
CustomPkmn = False                             ; If True this will DM you when you catch a custom listed pokemon below
CustomPoke = Dragonite, Tyranitar, Salamance, Metagross, Garchomp, Hydreigon, Goodra, Kommo-o
```

***/config/settings.ini***
```ini
[Basic]
BotToken =                                    ; This is the bot token you get from https://discordapp.com/developers/applications/
Channel = general                             ; This is the channel in discord you want to spam/catch
Client = Discord                              ; This is the client type | Windows: Discord | Chrome: Google Chrome | Firefox: Mozilla Firefox
Prefix = p!                                   ; This is the pokecord prefix
BotHotkey = F12                               ; This is the hotkey for pausing/resuming the bot | F1 - F12
```

***/config/spam.ini***
```ini
[Spammer]
AutoSpam = True                               ; If True the bot will auto spam
SpamInterval = 3500                           ; The interval in MS for how offten to spam messages
```                                           

***/config/updater.ini***
```ini                                        
[Updater]
AutoUpdate = True                             ; If True the bot will auto update
Version = 2.1.0.9                             ; The current version your bot is running
```
                                             
***/config/voter.ini***
```ini                                       
[Voter]
AutoVoter = True                              ; If True the bot will auto vote every 12 hours
LastVote = 8/3/2019 7:53:49 PM                ; This is the last time your auto voter ran
[Discord]
Email = test@test.com                         ; This is your discord email. This is required. Otherwise set AutoVoter = False
Password = test123                            ; This is your discord password. This is required. Otherwise set AutoVoter = False
```
