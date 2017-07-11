## List players
> Lists all players of Metagame. You can get the basic information of the listed players.
> You have different filters to find it: email or project.
> The response is an array with the results of the filter. In case you don't send any parameter, you will get a full list of the players of Metagame.

#### URL
``` GET /players ```

#### REQUIRED PARAMETERS

#### OPTIONAL PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|email|String|Email of the player (Id of Metagame)|
|project|String| Name of the project|


#### REQUEST EXAMPLE (Without params)
``` /players```

#### RESPONSE EXAMPLE
```
[
    {
        "id": 1,
        "email": "santiagopravisani@gmail.com",
        "created_at": "2017-01-01T05:31:52.000Z",
        "player_rank": "Explorer"
    },
    {
        "id": 2,
        "email": "alexandria@gutmann.io",
        "created_at": "2017-01-01T12:47:04.000Z",
        "player_rank": "Explorer"
    },
    {
        "id": 3,
        "email": "rafael@kozey.io",
        "created_at": "2017-05-15T20:13:47.000Z",
        "player_rank": "Explorer"
    },
    ...
]

```

#### REQUEST EXAMPLE (With some param)
``` /players?email=santiagopravisani@gmail.com```

#### RESPONSE EXAMPLE
```
[
    {
        "id": 1,
        "email": "santiagopravisani@gmail.com",
        "created_at": "2017-01-01T05:31:52.000Z",
        "player_rank": "Explorer"
    }
]

```

#### ERRORS
In case you send a nonexistent email or project you will get an empty array. 
```json
[ ]
```