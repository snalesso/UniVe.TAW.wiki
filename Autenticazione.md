# **TODO: Aggiungere Workflow e verificare HTTPS**

L'autenticazione è stata implementata utilizzando [passport](https://github.com/jaredhanson/passport) (e [passport-http](passport-http)).

Per autenticarsi un utente deve inviare all'endpoint /login una richiesta di tipo POST contenente l'header "Authorization" con le credenziali di accesso in formato "[Basic](https://it.wikipedia.org/wiki/Basic_access_authentication)": una stringa in formato "Basic username:password" codificata in base 64.  
Questa tecnica non protegge le credenziali prima di trasmetterle al server ma le offusca soltanto, delegando la protezione delle informazioni al protocollo HTTPS.

Il server, dopo aver validato le credenziali, restituisce un JWT (Javascript Web Token) generato utilizzando [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)