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
<table>
<tr>
<th align="left">Endpoint</th>
<th align="left">Tipo</th>
<th align="left">Tipo</th>
<th align="left">Descrizione</th>
</tr>
<tr>
<td>/game/playables</td>
<td>GET</td>
<td>Fornisce le informazioni relative alle partite in attesa disponibili, alla possibilità del giocatore di crearne una, l'ID dell'eventuale partita in attesa creata dall'utente, e l'ID della partita a cui il giocatore sta partecipando</td>
</tr>
<table>
* `/game/pendingMatches` `POST`
* `/game/pendingMatches/:pendingMatchId` `DELETE`
* `/game/pendingMatches/:pendingMatchId` `PUT`
* `/game/matches/:matchId` `GET`
* `/game/matches/:matchId/config` `POST`
* `/game/matches/:matchId/config` `GET`
* `/game/matches/:matchId/ownSideStatus` `GET`
* `/game/matches/:matchId/ownTurnInfo` `GET`
* `/game/matches/:matchId/enemyTurnInfo` `GET`
* `/game/matches/:matchId/singleShot` `POST`