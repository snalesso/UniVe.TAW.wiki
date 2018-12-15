**Auth**
* `/auth/login` `POST`
* `/auth/logout` `POST`

**Chat**
* `/chat/` `GET`
* `/chat/:userId` `POST`
* `/chat/:userId` `GET`

**Users**
* `/users/signup` `POST`
* `/users/rankings` `GET`
* `/users/:userId` `DELETE`
* `/users/:userId/profile` `GET`
* `/users/:userId/powers` `GET`
* `/users/:userId/ban` `POST`
* `/users/:userId/role` `POST`
* `/users/:userId/matchHistory` `GET`

**Game**
* `/game/canCreateMatch` `GET`
* `/game/playables` `GET`
* `/game/createPendingMatch` `POST`
* `/game/closePendingMatch/:pendingMatchId` `POST`
* `/game/joinPendingMatch/:pendingMatchId` `POST`
* `/game/:matchId` `GET`
* `/game/:matchId/config` `GET`
* `/game/:matchId/config` `POST`
* `/game/:matchId/ownSideMatchStatus` `GET`
* `/game/:matchId/ownTurnInfo` `GET`
* `/game/:matchId/singleShot` `POST`
* `/game/:matchId/enemyTurnInfo` `GET`