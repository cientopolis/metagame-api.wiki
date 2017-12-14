## Revokes a Badge from a Player
> Revokes a badge from a player. In case the player doesn't have the badge, the badge is not revoked.

#### URL
``` DELETE /issues ```

#### REQUIRED PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|email|String|Email of the player (Id of Metagame)|
|badge_id|integer| Id of the Badge in Metagame |

#### OPTIONAL PARAMETERS

#### REQUEST EXAMPLE
```DELETE /issues?email=testemail@gmail.com&badge_id=4 ```

#### RESPONSE EXAMPLE
```json
{ "ok": "Badge revoked from player successfully" }
```

#### ERRORS

##### Wrong Params

```json
{
    "error": "Couldn't find entity. Check your params."
}
```

##### Player doesn't have the badge

```json
{
    "error": "Player doesn't have the badge"
}
```