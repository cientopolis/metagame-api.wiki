## Delete Player
> Delete a player from Metagame. You need to send the private id of Metagame.
**WARNING: When you delete a Player of Metagame you will destroy all his activity in the Game.**

#### URL
``` DELETE /players/:id ```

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
    "deleted": "Player has been deleted successfully"
}
```

#### ERRORS
In case you send a nonexistent id

```json
{
    "error": "Couldn't find entity. Check your params."
}
```