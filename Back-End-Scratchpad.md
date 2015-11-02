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

**Game**
* session_id = alphanum hash(pk=True)

 