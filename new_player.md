## New Player
> Creates a new player into Metagame.

#### URL
``` POST /players ```

#### REQUIRED PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|email|String|Email of the player (Id of Metagame)|

#### OPTIONAL PARAMETERS

#### REQUEST EXAMPLE
``` /players?email=testemail@gmail.com ```

#### RESPONSE EXAMPLE
```
{
    "id": 33,
    "email": "fran@mail.com",
    "created_at": "2017-07-10T15:06:40.836Z",
    "player_rank": "Visitor"
}
```

#### ERRORS
```json
{
    "email": [
        "has already been taken"
    ]
}
```