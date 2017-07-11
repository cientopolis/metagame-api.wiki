## Find Player
> Find a player from Metagame. You need to send the private id of Metagame.

#### URL
``` GET /players/:id ```

#### REQUIRED PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|id|Integer|id of the player (Id of Metagame)|

#### OPTIONAL PARAMETERS

#### REQUEST EXAMPLE
``` /players/1```

#### RESPONSE EXAMPLE
```
{
    "id": 1,
    "email": "first_player@mail.com",
    "created_at": "2017-07-10T15:06:40.836Z",
    "player_rank": "Visitor"
}
```

#### ERRORS
In case you send a nonexistent email

```json
{
    "error": "Couldn't find entity. Check your params."
}
```