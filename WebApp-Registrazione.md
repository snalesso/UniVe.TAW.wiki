# Pagina di registrazione

**Aggiungere screenshot**

La pagina di registrazione è mappata sulla route `/signup` e visualizza il component `app/ui/identity/signup/signup.component.ts`, il quale mette a disposizione il form per la registrazione, i cui campi sono:
* Username (obbligatorio)
* Password (obbligatorio)
  * Conferma password
* Data di nascita (facoltativo)
* Nazione (facoltativo)

Tramite il servizio `app/services/identity.service.ts` effettua la chiamata a `/users:POST` per eseguire la registrazione.