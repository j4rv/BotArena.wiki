The game is configured with a JSON file named 'config.json'.

Default config file:

```json
{
    "players": [
        {
            "nickname": "Default bot 1",
            "filename": "DefaultBots.dll",
            "robotToLoad": "(RANDOM)"
        },
        {
            "nickname": "Default bot 2",
            "filename": "DefaultBots.dll",
            "robotToLoad": "(RANDOM)"
        }
    ],
    "rounds": 10,
    "gameSpeed": 1.0,
    "timestepsPerTurn": 2,
    "lostTurnPenalty": 5.0,
    "turnLimit": 500,
    "damagePerTurnAfterLimit": 0.5
}
```

* **players**: The list of players that will play. At least two pls.  
* **nickname**: The name for that player, keep it unique for each player.  
* **filename**: The library provided by that player.  
* **robotToLoad**: The robot that will get loaded for that player.  
  * If many robots exist in its library, _"(RANDOM)"_ will pick a random one.  
  * **If it's empty**, the **first** robot will get loaded.  
* **rounds**: The number of rounds for the Match.  
* **timestepsPerTurn**: A higher timestepPerTurn means turns will longer.  
* **lostTurnPenalty**: The damage dealt to a robot that has lost its turn.  
* **turnLimit**: The turn limit (soft cap). After this turn gets reached, every robot will take a certain amount of damage every turn.  
* **damagePerTurnAfterLimit**: The damage dealt after the turn limit is reached. A value of 100 would mean instant death to all robots.  