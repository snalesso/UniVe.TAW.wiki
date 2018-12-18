**Premessa**: il body delle risposte degli endpoints è sempre un oggetto di tipo [`net.HttpMessage<T>`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/net.ts#L1).

## Users
* /users
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L33)
    * **Autenticazione richiesta**: no
    * **Request.body**: [DTOs.ISignupRequestDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L7) (le informazioni necessarie alla registrazione)
    * **Response.body**: `net.HttpMessage<boolean>` (l'esito della richiesta di registrazione)
    * **Descrizione**: Crea un nuovo utente con le caratteristiche specificate.
* /users/rankings
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L92)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>net.HttpMessage<[DTOs.IUserRanking](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L186)[]></code> (l'elenco dei rankings)
    * **Descrizione**: Restituisce la classifica dei 10 giocatori migliori, valutati in base a percentuale di vittoria e numero di partite vinte.
* /users/`:userId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L299)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>net.HttpMessage<[DTOs.IUserProfile](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L181)></code> (le informazioni del profilo)
    * **Descrizione**: Restituisce tutte le informazioni sull'utente: dati del profilo e valori di ranking.
  * [DELETE](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L203)
    * **Autenticazione richiesta**: si
    * **Response.body**: `net.HttpMessage<boolean>` (l'esito della richiesta di eliminazione account)
    * **Eventi**:
      * UserDeleted
      * PendingMatchesChanged
      * MatchCanceled
    * **Descrizione**: Elimina l'utente. Questa operazione può essere eseguito solo dall'amministratore. Se presente, la partita in attesa aperta dal giocatore viene chiusa o, nel caso l'utente fosse in partita, questa viene annullata e non conteggiata nello storico delle partite. Le partite già concluse rimarranno invece nello storico.  
Tutti messaggi scambiati con l'utente eliminato vengono eliminati.
* /users/`:userId`/powers
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L349)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>net.HttpMessage<[DTOs.IUserPowers](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L199)></code> (le azioni di moderazione disponibili)
    * **Descrizione**: Restituisce un oggetto che descrive quali azioni di moderazione l'utente è autorizzato ad eseguire.
* /users/`:userId`/ban
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L380)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[DTOs.IUserBanRequest](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L194)</code> (trasporta la durata del ban)
    * **Response.body**: `net.HttpMessage<Date>` (la data di scadenza del ban)
    * **Eventi**:
      * UserBanned
      * PendingMatchesChanged
      * MatchCanceled
    * **Descrizione**: Modifica o rimuove la data di scadenza del ban per l'utente specificato. Questa operazione può essere eseguita solo dagli utenti con grado <code>[identity.Roles.Moderator](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L4)</code> o superiore.  
Solo gli utenti con grado <code>[identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code> possono applicare ban permanenti.
* /users/`:userId`/role
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L463)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[DTOs.IRoleAssignmentRequestDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L229)</code> (trasporta il nuovo ruolo da assegnare)
    * **Response.body**: <code>net.HttpMessage<[identity.UserRole](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L2)></code> (il nuovo ruolo assegnato)
    * **Eventi**:
      * ServiceEventKeys.UserRoleUpdated
    * **Descrizione**: Modifica il ruolo dell'utente specificato. Questa operazione può essere eseguita solo dagli utenti con grado <code>[identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code>.
* /users/`:userId`/matchHistory
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L508)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>net.HttpMessage<[DTOs.IEndedMatchSummaryDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L221)[]></code> (la lista delle partite)
    * **Descrizione**: Restituisce la lista delle ultime 20 partite giocate dall'utente specificato.

## Auth
* /auth/login
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/AuthRoutes.ts#L47)
    * **Response.body**: `net.HttpMessage<string>` (JWT di accesso)
    * **Descrizione**: Se l'utente identificato dalle credenziali fornite non è bannato fornisce il JWT di accesso, altrimenti restituisce `null`. La gestione delle credenziali è descritta [qui](/Autenticazione).

## Game
* /game/playables
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/GameRoutes.ts#L32)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IPlayables](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L111)></code>
    * **Descrizione**: Fornisce le informazioni relative alle partite in attesa disponibili, alla possibilità del giocatore di crearne una, gli ID delle eventuali partita in attesa creata dall'utente e partita a cui sta partecipando
* /game/pendingMatches
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L37)
    * **Response.body**: `net.HttpMessage<string>` (l'ID della partita in attesa creata)
    * **Eventi**:
      * ServiceEventKeys.PendingMatchesChanged
    * **Descrizione**: Crea una nuova partita in attesa assegnata all'utente identificato tramite il JWT contenuto nella richiesta. Viene inoltre emesso un evento che rappresenta il cambiamento dell'elenco delle partite in attesa.
* /game/pendingMatches/`:pendingMatchId`
  * [DELETE](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L99)
    * **Response.body**: `net.HttpMessage<boolean>` (l'esito dell'operazione)
    * **Eventi**:
      * ServiceEventKeys.PendingMatchesChanged
    * **Descrizione**: Elimina la partita con l'ID specificato creata dall'utente identificato dal JWT contenuto nella richiesta. Viene inoltre emesso un evento che rappresenta il cambiamento dell'elenco delle partite in attesa.
  * [PUT](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L148)
    * **Response.body**: `net.HttpMessage<string>` (l'ID della partita creata)
    * **Eventi**
      * ServiceEventKeys.PendingMatchesChanged
        * **Addressee**: pubblico
        * **Body**: `null`
      * ServiceEventKeys.PendingMatchJoined
        * **Addressee**: giocatore che ha creato la partita in attesa
        * **Body**: `string` (ID della partita creata)
    * **Descrizione**: L'utente identificato dal JWT contenuto nella richiesta si unisce alla partita in attesa specificata che diventa quindi una partita vera e propria e vengono i 2 eventi descritti.
* /game/matches/`:matchId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L38)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IMatchDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L45)></code> (faewfawe)
    * **Descrizione**: 
* /game/matches/`:matchId`/config
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L80)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IOwnSideMatchConfigStatus](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L62)></code> (faewfawe)
    * **Descrizione**: 
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L133)
    * **Request.body**: <code>[game.IShipPlacement](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/game.ts#L26)[]</code>
    * **Response.body**: <code>net.HttpMessage<[DTOs.IOwnSideMatchConfigStatus](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L62)></code>
    * **Eventi**
      * ServiceEventKeys.MatchStarted
        * **Addressee**: entrambi i giocatori
        * **Body**: <code>net.HttpMessage<[DTOs.IMatchStartedEventDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L128)></code>
    * **Descrizione**: 
* /game/matches/`:matchId`/ownSideStatus
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L210)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IOwnSideMatchConfigStatus](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L62)></code> (faewfawe)
    * **Descrizione**: 
* /game/matches/`:matchId`/ownTurnInfo
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L266)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IOwnTurnInfoDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L74)></code> (faewfawe)
    * **Descrizione**: 
* /game/matches/`:matchId`/enemyTurnInfo
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L458)
* /game/matches/`:matchId`/singleShot
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L341)
    * **Request.body**: <code>[game.ISingleShotMatchAction](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/game.ts#L66)</code> (wefwefw)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IAttackResultDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L139)></code> (faewfawe)
    * **Eventi**:
      * ServiceEventKeys.MatchUpdated
      * ServiceEventKeys.YouGotShot
        * **Addressee**: giocatore colpito
        * **Body**: <code>net.HttpMessage<[DTOs.IYouGotShotEventDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L173)></code>
    * **Descrizione**: 

## Chat
* /chat
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L31)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>net.HttpMessage<[DTOs.IChatDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L168)[]></code> (la lista delle chat)
    * **Descrizione**: Restituisce la lista degli utenti con cui l'utente specificato può parlare, e per gli utenti con cui ha già parlato il relativo storico dei messaggi scambiati.
* /chat/`:userId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L224)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>net.HttpMessage<[DTOs.IChatMessageDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L156)></code> (la lista dei messaggi)
    * **Descrizione**: Restituisce la lista dei messaggi scambiati con l'utente specificato.
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L143)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[DTOs.INewMessage](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L146)</code> (il messaggio da inviare)
    * **Response.body**: <code>net.HttpMessage<[DTOs.IChatMessageDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L156)[]></code> (il messaggio inviato e il relativo timestamp)
    * **Eventi**:
      * ServiceEventKeys.YouGotANewMessage
    * **Descrizione**: Invia un messaggio all'utente specificato e, in caso la consegna vada a buon fine, restituisce il messaggio inviato con il timestamp della consegna.