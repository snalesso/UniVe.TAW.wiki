**Aggiungere screenshot**

La pagina di login è mappata sulla route `/login` e visualizza il component `app/ui/identity/login/login.component.ts`, il quale mette a disposizione il form per l'autenticazione, i cui campi sono:
* Username
* Password

Tramite il servizio `app/services/identity.service.ts` effettua la richesta POST a `/auth/login` per eseguire l'autenticazione ed ottenere il JWT necessario alla validazione delle richieste successive.