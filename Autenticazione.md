L'autenticazione si basa su [Basic Access Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) al momento del login, tramite cui si ottiene un [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) che viene utilizzato per validare le richieste successive.

# Basic Access Authentication

La fase di login si effettua inviando all'endpoint [`/auth/login`](https://github.com/snalesso/UniVe.TAW/blob/fad6c9f05f01e50b47aa288d4d67bf506d605830/UniVe.TAW.WebService/src/application/routing/AuthRoutes.ts#L47) una richiesta HTTP di tipo POST contenente l'header `Authorization` con le credenziali di accesso in formato [Basic](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side): una stringa in formato `Basic <username>:<password>` codificata in base 64.  
Questa tecnica non protegge le credenziali prima di trasmetterle al server ma le offusca soltanto, delegandone la protezione al protocollo HTTPS.

[passport-http.BasicStrategy](https://github.com/jaredhanson/passport-http#usage-of-http-basic) si occupa del parsing del campo `Authorization`, estraendo username e password per poi validarli tramite una [funzione definita dall'utente](https://github.com/snalesso/UniVe.TAW/blob/fad6c9f05f01e50b47aa288d4d67bf506d605830/UniVe.TAW.WebService/src/application/routing/AuthRoutes.ts#L27).  
Questa funzione può passare ad express un oggetto come errore oppure, nel caso le credenziali siano valide, confermare la validazione fornendo un oggetto contenente i dati dell'utente che si vuole mettere a disposizione della funzione dell'endpoint, la quale potrà accedervi tramite il campo `user` dell'oggetto `Request` di express.  
Nel caso le credenziali siano valide, l'endpoint `/auth/login` restituisce, sotto forma di stringa, un JWT generato utilizzando [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken), valido per 7 giorni, contenente il payload [IUserJWTPayload](https://github.com/snalesso/UniVe.TAW/blob/f1563898909433cd122b832ce5de72d00d05698c/UniVe.TAW.WebService/src/application/DTOs.ts#L33).

# JSON Web Token

Il JWT viene salvato localmente dal client, per essere poi inserito in tutte le richieste che richiedono l'autenticazione.
Il token viene inviato inserendo nel campo `Authorization` della richiesta una stringa in formato: `Bearer <token>`.
La validazione del token è effettuata tramite [express-jwt](https://github.com/auth0/express-jwt), un middleware che si occupa di effettuare il parsing dell'header `Authorization` inserito nella richiesta, decodificare il token, estrarne il payload e metterlo a dispozione della funzione contenuta nell'endpoint bersaglio della richiesta tramite il campo `user` dell'oggetto `Request`.