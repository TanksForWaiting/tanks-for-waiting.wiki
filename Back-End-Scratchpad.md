## This is a scratchpad for recording thoughts and resources for back-end development.

To push to heroku:

git push tanks_api heroku release:master

to collect static (static files must be in a static folder in the project)

heroku local:run tanks_api/manage.py collectstatic

### OLD Model ideas

**Map**
* Width = integer (px)
* Height = integer (px)


**Wall**
* Width = integer (px)
* Height = integer (px)
* position = CommaSepIntField (int,int)
* map = ForeignKey(Map, related_name=walls)

**Spawn**
* position = CommaSepIntField (int,int)
* ForeignKey(Map, related_name=spawns

```
+----------------+
|P |            P|
|  +---+ T       |
|      +--+      |
|     T          |
|                |
|         T      |
|                |
|P              P|
+----------------+
```

### NEW model ideas:

**Player**
* id = alphanum hash(pk=True)
* game = ForeignKey(Game, related_name=players)
**Game**
* session_id = alphanum hash(pk=True)

I will get a request for a game from firebase
I will create a game and return the hash id for that game
I will send a back-channel request to the firebase restAPI with the game info

I will then get a request for a player.
I will create a player and assign hash id to that player.
I will assign the player to a game.
I will return the player
I will then send a back-channel request to the firebase restAPI with the player info.
 