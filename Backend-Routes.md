## GAMES

* ```GET /index```

## Users

* ```POST /login```
* ```POST /register```
* ```POST /add```
  * ```Amount: Number```
  * ```UserId: ObjectId```
* ```GET /handshake```
  * ```userId```
  * ```amount```

## Bets 

* ```POST /create```
  * ```Selection: Boolean (in the form of a string lol)```
  * ```Amount: Number```
  * ```UserId: ObjectId```
  * ```Game: ObjectId```

* ```GET /index```
  * ```UserId: ObjectId```
 

