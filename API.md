**Premessa**: il body delle risposte degli endpoints è sempre un oggetto di tipo [`infrastructure.net.HttpMessage<T>`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/net.ts#L1).

## Users
* /users
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L34)
    * **Autenticazione richiesta**: no
    * **Request.body**: [application.DTOs.ISignupRequestDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L3) (le informazioni necessarie alla registrazione)
    * **Response.body**: `infrastructure.net.HttpMessage<boolean>` (l'esito della richiesta di registrazione)
    * **Descrizione**: Crea un nuovo utente con le caratteristiche specificate e restituisce l'esito della registrazione.
* /users/rankings
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L91)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IUserRanking](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L40)[]></code> (l'elenco dei rankings)
    * **Descrizione**: Restituisce la classifica dei 10 giocatori migliori, valutati in base a percentuale di vittoria e numero di partite vinte.
* /users/`:userId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L167)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IUserProfile](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L35)></code> (le informazioni del profilo)
    * **Descrizione**: Restituisce tutte le informazioni sull'utente: dati del profilo e valori di ranking.
  * [DELETE](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L216)
    * **Autenticazione richiesta**: si
    * **Response.body**: `infrastructure.net.HttpMessage<boolean>` (l'esito della richiesta di eliminazione account)
    * **Eventi**:
      * UserDeleted
        * **Addressee**: utente il cui account è stato eliminato
      * PendingMatchesChanged
        * **Addressee**: pubblico
      * MatchCanceled
        * **Addressee**: eventuale utente che era in partita con l'utente eliminato
    * **Descrizione**: Elimina l'utente specificato. Questa operazione può essere eseguito solo dall'amministratore. Se presente, la partita in attesa aperta dal giocatore viene chiusa o, nel caso l'utente fosse in partita, questa viene annullata e non conteggiata nello storico delle partite. Le partite già concluse rimarranno invece nello storico.  
Tutti messaggi scambiati con l'utente eliminato vengono eliminati.
* /users/`:userId`/powers
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L315)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IUserPowers](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L53)></code> (le azioni di moderazione disponibili)
    * **Descrizione**: Restituisce un oggetto che descrive quali azioni di moderazione l'utente è autorizzato ad eseguire.
* /users/`:userId`/ban
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L346)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[application.DTOs.IUserBanRequest](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L48)</code> (trasporta la durata del ban)
    * **Response.body**: `infrastructure.net.HttpMessage<Date>` (la data di scadenza del ban)
    * **Eventi**:
      * UserBanned
        * **Addressee**: utente il cui account è stato bannato
      * PendingMatchesChanged
        * **Addressee**: pubblico
      * MatchCanceled
        * **Addressee**: eventuale utente che era in partita con l'utente bannato
    * **Descrizione**: Modifica o rimuove la data di scadenza del ban per l'utente specificato. Questa operazione può essere eseguita solo dagli utenti con grado <code>[infrastructure.identity.Roles.Moderator](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L4)</code> o superiore.  
Solo gli utenti con grado <code>[infrastructure.identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code> possono applicare ban permanenti.  
Solo gli utenti con grado <code>[infrastructure.identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code> possono applicare ban ad altri utenti con grado <code>[infrastructure.identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code>.
* /users/`:userId`/role
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L432)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[application.DTOs.IRoleAssignmentRequestDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/identity.ts#L62)</code> (trasporta il nuovo ruolo da assegnare)
    * **Response.body**: <code>infrastructure.net.HttpMessage<[Infrastructure.Identity.UserRole](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L2)></code> (il nuovo ruolo assegnato)
    * **Eventi**:
      * UserRoleUpdated
        * **Addressee**: utente il cui ruolo è stato cambiato
        * **Body**: [`infrastructure.identity.UserRole`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L2) (il nuovo ruolo assegnato)
    * **Descrizione**: Modifica il ruolo dell'utente specificato. Questa operazione può essere eseguita solo dagli utenti con grado <code>[infrastructure.identity.Roles.Administrator ](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/identity.ts#L5)</code>.
* /users/`:userId`/matchHistory
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/UsersRoutes.ts#L477)
    * **Autenticazione richiesta**: no
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IEndedMatchSummaryDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/game.ts#L93)[]></code> (la lista delle partite)
    * **Descrizione**: Restituisce la lista delle ultime 20 partite giocate dall'utente specificato.

## Auth
* /auth/login
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/AuthRoutes.ts#L50)
    * **Autenticazione richiesta**: no
    * **Response.body**: `infrastructure.net.HttpMessage<string>` (JWT di accesso)
    * **Descrizione**: Se l'utente identificato dalle credenziali fornite non è bannato fornisce il JWT di accesso, altrimenti restituisce `null`.  
Le tecniche utilizzate per l'invio delle credenziali e la validazione delle richieste sono descritte [qui](/Autenticazione).

## Game
* /game/playables
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/GameRoutes.ts#L34)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IPlayablesDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/game.ts#L10)></code>
    * **Descrizione**: Fornisce le informazioni relative alle partite in attesa disponibili, alla possibilità del giocatore di crearne una, gli ID delle eventuali partita in attesa creata dall'utente e partita a cui sta partecipando
* /game/pendingMatches
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L40)
    * **Autenticazione richiesta**: si
    * **Response.body**: `infrastructure.net.HttpMessage<string>` (l'ID della partita in attesa creata)
    * **Eventi**:
      * PendingMatchesChanged
        * **Addressee**: pubblico
    * **Descrizione**: Crea una nuova partita in attesa assegnata all'utente identificato tramite il JWT contenuto nella richiesta.
* /game/pendingMatches/`:pendingMatchId`
  * [DELETE](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L102)
    * **Autenticazione richiesta**: si
    * **Response.body**: `infrastructure.net.HttpMessage<boolean>` (l'esito dell'operazione)
    * **Eventi**:
      * PendingMatchesChanged
        * **Addressee**: pubblico
    * **Descrizione**: Elimina la partita con l'ID specificato creata dall'utente identificato dal JWT contenuto nella richiesta.
  * [PUT](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/PendingMatchesRoutes.ts#L151)
    * **Autenticazione richiesta**: si
    * **Response.body**: `infrastructure.net.HttpMessage<string>` (l'ID della partita creata)
    * **Eventi**
      * PendingMatchesChanged
        * **Addressee**: pubblico
      * PendingMatchJoined
        * **Addressee**: giocatore che ha creato la partita in attesa
        * **Body**: `string` (ID della partita creata)
    * **Descrizione**: L'utente identificato dal JWT contenuto nella richiesta si unisce alla partita in attesa specificata che diventa quindi una partita vera e propria.
* /game/matches/`:matchId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L40)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IMatchDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs/game.ts#L32)></code> (informazioni sulla partita)
    * **Descrizione**: Restituisce tutte le informazioni relative alla partita a cui l'utente loggato sta partecipando, e solamente le informazioni ad esso visibili.
* /game/matches/`:matchId`/config
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L145)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[infrastructure.game.IShipPlacement](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/game.ts#L26)[]</code> (posizionamento e orientamento di ogni singola nave)
    * **Response.body**: `infrastructure.net.HttpMessage<bool>` (l'esito della configurazione)
    * **Eventi**
      * MatchStarted
        * **Addressee**: entrambi i giocatori
        * **Body**: [`application.DTOs.IMatchStartedEventDto`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L128)
    * **Descrizione**: Invia l'elenco dei posizionamenti e degli orientamenti di ogni singola nave, e restituisce l'esito della configurazione.
* /game/matches/`:matchId`/singleShot
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/MatchesRoutes.ts#L341)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[infrastructure.game.ISingleShotMatchAction](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/infrastructure/game.ts#L66)</code> (wefwefw)
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IAttackResultDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L139)></code> (il risultato dell'attacco)
    * **Eventi**:
      * YouGotShot
        * **Addressee**: giocatore colpito
        * **Body**: [`application.DTOs.IYouGotShotEventDto`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L173)
      * MatchEnded
        * **Addressee**: entrambi i giocatori
        * **Body**: [`application.DTOs.IMatchEndedEventDto`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L173)
    * **Descrizione**: Effettua un attacco su una singola coordinata, e restituisce un oggetto che descrive i cambiamenti che l'attacco hanno causato al campo avversario e allo stato della partita.

## Chat
* /chat
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L31)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IChatDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L168)[]></code> (la lista delle chat)
    * **Descrizione**: Restituisce la lista degli utenti con cui l'utente specificato può parlare, e per gli utenti con cui ha già parlato il relativo storico dei messaggi scambiati.
* /chat/`:userId`
  * [GET](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L224)
    * **Autenticazione richiesta**: si
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IChatMessageDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L156)></code> (la lista dei messaggi)
    * **Descrizione**: Restituisce la lista dei messaggi scambiati con l'utente specificato.
  * [POST](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/routing/ChatRoutes.ts#L143)
    * **Autenticazione richiesta**: si
    * **Request.body**: <code>[application.DTOs.INewMessage](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L146)</code> (il messaggio da inviare)
    * **Response.body**: <code>infrastructure.net.HttpMessage<[application.DTOs.IChatMessageDto](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L156)[]></code> (il messaggio inviato e il relativo timestamp)
    * **Eventi**:
      * YouGotANewMessage
        * **Addressee**: giocatore a cui è indirizzato il messaggio
        * **Body**: [`application.DTOs.IChatMessageDto`](https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.WebService/src/application/DTOs.ts#L156)
    * **Descrizione**: Invia un messaggio all'utente specificato e, in caso la consegna vada a buon fine, restituisce il messaggio inviato con il timestamp della consegna.