DMHub's REST API allows you to query a DMHub game for some information about the game. It could be used to develop a web site which displays character sheets for characters in a game, or a Discord bot which can bridge between Discord and DMHub.

## Security

A bot can access a DMHub game's information if it has the invitation code to the game (also known as the "gameid"). An important TODO item is to make it so a bot has to be authorized by the game's DM before it can access the game.

## Querying Characters in a Game

The most basic query is to get a list of characters in a game and basic information about them. We just need to provide the gameid of the game:

https://us-central1-dmtool-cad62.cloudfunctions.net/query?gameid=LittleEpicTemperamentalElf

The `pretty` parameter can be used to give formatted results to make it easier for a human to understand:

https://us-central1-dmtool-cad62.cloudfunctions.net/query?gameid=LittleEpicTemperamentalElf&pretty=true

With a character's ID, you can get detailed information about the character. To do this, set a `type` parameter to `character`, then the `id` equal to the character's key:

https://us-central1-dmtool-cad62.cloudfunctions.net/query?gameid=LittleEpicTemperamentalElf&type=character&id=8db03e11-1cf9-4cf6-bd16-72adbcf816b7&pretty=true

Note that a character's data will include a lot of references to other objects, in the form of ID's. You can query these objects. For instance, consider the classes section:

```
  "classes": [
    {
      "classid": "a95d3b62-1ee8-46cb-bcb4-f5716cf47116",
      "level": 1
    }
  ],
```

You can query information about the class by setting `type` to `class` and then using the classid you see here as the id:

https://us-central1-dmtool-cad62.cloudfunctions.net/query?gameid=LittleEpicTemperamentalElf&type=class&id=a95d3b62-1ee8-46cb-bcb4-f5716cf47116&pretty=true

Likewise, you can query information about the type of currency a character is holding:

https://us-central1-dmtool-cad62.cloudfunctions.net/query?gameid=LittleEpicTemperamentalElf&type=currency&id=abddfb45-e61f-4bfd-aee7-a07cba596aa9&pretty=true