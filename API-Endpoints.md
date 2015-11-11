# HEROKU API

* POST https://cryptic-citadel-5628.herokuapp.com/players/
    * Get a new player ID
* DELETE https://cryptic-citadel-5628.herokuapp.com/players/player_id/
    * Deletes a player from the database.
* POST https://cryptic-citadel-5628.herokuapp.com/games/   data = {"player_id": "HASH"}
    * Put the player in a game in HEROKU.
    * Put the player in a game in FIREBASE
    * If the game is a new game, puts 5 targets in the game in HEROKU
    * If the game is a new game, puts 5 targets in the game in FIREBASE
* POST https://cryptic-citadel-5628.herokuapp.com/games/game_id/targets/
   * Puts a new target in the game provided in HEROKU
   * Puts a new target in the game provided in FIREBASE
* DELETE https://cryptic-citadel-5628.herokuapp.com/games/game_id/targets/target_id/  data:Player_ID
   * Checks to see if the player in firebase is near where the target was.
   * If yes
      * Deletes the target in HEROKU
      * Deletes the target in FIREBASE
      * Adds a point to the attached player
      * Updates the player in firebase with the new score.
      * Adds a new target to the game in HEROKU
      * Adds a new target to the game in FIREBASE
      * Returns "Player"
   * If no
      * Deletes the target in HEROKU
      * Deletes the target in Firebase
      * Adds a new target to the game in HEROKU
      * Adds a new target to the game in FIREBASE
      * Returns status=403
#FIREBASE API ENDPOINTS

### Base URL https://tanks-for-waiting.firebaseio.com/
* A game is at https://tanks-for-waiting.firebaseio.com/games/game_id(.json)
   * A game has three keys, tanks, scores, and targets, see below.
* A tank is at https://tanks-for-waiting.firebaseio.com/games/game_id/tanks/tank_id(.json)
   * A tank has two keys, x and y, representing its coordinates.
* A target is at https://tanks-for-waiting.firebaseio.com/games/game_id/targets/target_id(.json)
   * A target has two keys, x and y, representing its coordinates.
* A score is at https://tanks-for-waiting.firebaseio.com/games/game_id/scores/tank_id(.json)
   * A score has one key, score, which is the score of the given tank_id. 

