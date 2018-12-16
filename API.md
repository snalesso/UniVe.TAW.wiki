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
    * Descrizione: Crea una nuova partita in attesa assegnata all'utente identificato tramite il JWT contenuto nella richiesta. Viene inoltre emesso un evento che rappresenta il cambiamento dell'elenco delle partite in attesa.
* `/game/pendingMatches/:pendingMatchId`
  * `DELETE`
    * `:pendingMatchId`: L'ID della partita in attesa da eliminare
    * Response.body.Content: `boolean` (l'esito dell'operazione)
    * Descrizione: Elimina la partita con l'ID specificato creata dall'utente identificato dal JWT contenuto nella richiesta. Viene inoltre emesso un evento che rappresenta il cambiamento dell'elenco delle partite in attesa.
  * `PUT`
    * `:pendingMatchId`: L'ID della partita in attesa a cui unirsi
    * Response.body.Content: `string` (l'ID della partita creata)
    * Eventi
      * Cambiamento delle partite in attesa
        * Addressee: pubblico
        * Body: `null`
      * Qualcuno si è unito alla partita in attesa
        * Addressee: giocatore che ha creato la partita in attesa
        * Body: `string` (ID della partita creata)
    * Descrizione: L'utente identificato dal JWT contenuto nella richiesta si unisce alla partita in attesa specificata che diventa quindi una partita vera e propria e vengono i 2 eventi descritti.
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