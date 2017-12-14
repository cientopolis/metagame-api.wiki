## Grant Badge to Player
> Creates a new player into Metagame.

#### URL
``` POST /issues ```

#### REQUIRED PARAMETERS
|Name|Value|Description|
|-------|-------|-------|
|email|String|Email of the player (Id of Metagame)|
|badge_id|integer| Id of the Badge in Metagame |

#### OPTIONAL PARAMETERS

#### REQUEST EXAMPLE
```POST /issues?email=testemail@gmail.com&badge_id=4 ```

#### RESPONSE EXAMPLE
```json
{ "ok": "Badge granted to player successfully" }
```

#### ERRORS

##### Wrong Params

```json
{
    "error": "Couldn't find entity. Check your params."
}
```

##### Player already has the badge

```json
{
    "error": "Player already has the badge"
}
```