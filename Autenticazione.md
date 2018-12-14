# **TODO: Aggiungere Workflow**

L'autenticazione si basa su Basic Access Authentication al momento del login, tramite cui si ottiene un [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) che viene utilizzato per validare le richieste successive.

La fase di login si effettua inviando all'endpoint `/auth/login` una richiesta HTTP di tipo POST contenente l'header "Authorization" con le credenziali di accesso in formato [Basic](https://it.wikipedia.org/wiki/Basic_access_authentication): una stringa in formato `Basic username:password` codificata in base 64.  
Questa tecnica non protegge le credenziali prima di trasmetterle al server ma le offusca soltanto, delegandone la protezione al protocollo HTTPS.


[passport-http.BasicStrategy](https://github.com/jaredhanson/passport-http#usage-of-http-basic) si occupa del parsing del campo authorization, estraendo username e password per poi validarli tramite una funzione definita dall'utente. Questa funzione può passare ad express un oggetto come errore oppure, nel caso le credenziali siano valide, confermare la validazione fornendo un oggetto contente un oggetto "utente" con i dati che si voglio mettere a disposizione dell'endpoint.
Nel secondo caso, il middleware passerà il controllo alla funzione dell'endpoint da cui era stato chiamato, il quale avrà a disposizione i dati dell'utente identificato da passport nel campo "user" dell'oggetto request di express.

Nel caso le credenziali siano valide, l'endpoint `/auth/login`restituisce, sotto forma di stringa, un JWT generato utilizzando [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken), valido per 7 giorni, contenente il payload [IUserJWTPayload](https://github.com/snalesso/UniVe.TAW/blob/f1563898909433cd122b832ce5de72d00d05698c/UniVe.TAW.WebService/src/application/DTOs.ts#L33).