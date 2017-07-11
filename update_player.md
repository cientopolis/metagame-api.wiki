## Update a Player
> You can updte the player's information. You must provide a new email to update the player information.

#### URL

``` PUT /players/:id ```
or
``` PATCH /players/:id ```

#### REQUIRED PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|id|Integer|id of the player (Id of Metagame)|
|email|String|New email for the player |

#### OPTIONAL PARAMETERS

#### REQUEST EXAMPLE
``` /players/1?email=new_email@mail.com```

#### RESPONSE EXAMPLE
```
{
    "id": 1,
    "email": "new_email@mail.com",
    "created_at": "2017-07-10T15:06:40.836Z",
    "player_rank": "Visitor"
}
```

#### ERRORS
In case you send a nonexistent id

```json
{
    "error": "Couldn't find entity. Check your params."
}
```

In case you send an already taken email

```json
{
    "error": {
        "email": [
            "has already been taken"
        ]
    }
}
```