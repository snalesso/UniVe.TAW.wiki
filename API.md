**Auth**
* `/auth/login` `POST`
* `/auth/logout` `POST`

**Chat**
* `/chat/` `GET`
* `/chat/:userId`
  * `POST`
  * `GET`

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
* `/game/playables`
  * `GET`
    * Response.body.Content: `DTOs.IPlayables`
    * Descrizione: Fornisce le informazioni relative alle partite in attesa disponibili, alla possibilità del giocatore di crearne una, gli ID delle eventuali partita in attesa creata dall'utente e partita a cui sta partecipando
* `/game/pendingMatches`
  * `POST`
    * Response.body.Content: `string` (l'ID della partita in attesa creata)
    * Descrizione: Rappresenta il comando per creare una nuova partita in attesa, l'utente che la crea è identificato tramite il JWT contenuto nella richiesta.
* `/game/pendingMatches/:pendingMatchId`
  * `DELETE`
    * `:pendingMatchId`: L'ID della partita in attesa da eliminare
    * Response.body.Content: `boolean` (l'esito dell'operazione)
    * Descrizione: Elimina la partita con l'ID specificato creata dall'utente identificato dal JWT contenuto nella richiesta.
  * `PUT`
    * `:pendingMatchId`: L'ID della partita in attesa a cui unirsi
    * Response.body.Content: `string` (l'ID della partita creata)
    * Descrizione: L'utente identificato dal JWT contenuto nella richiesta si unisce alla partita in attesa specificata, che diventa quindi una partita vera e propria.
* `/game/matches/:matchId`
  * `GET`
* `/game/matches/:matchId/config`
  * `POST`
  * `GET`
* `/game/matches/:matchId/ownSideStatus`
  * `GET`
* `/game/matches/:matchId/ownTurnInfo`
  * `GET`
* `/game/matches/:matchId/enemyTurnInfo`
  * `GET`
* `/game/matches/:matchId/singleShot`
  * `POST`