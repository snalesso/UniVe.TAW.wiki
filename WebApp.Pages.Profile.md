# Profilo

La pagina profilo permette di visualizzare tutte le informazioni relative ad un utente, comprendendo oltre all'anagrafica dell'account anche lo storico delle partite giocate e i comandi di moderazione (visualizzabili solo dagli utenti con poteri elevati).  
È mappata sulla route `/user/:userId` ed è rappresentata dal component `app/ui/identity/users/profile/profile.component.ts`, il quale visualizza al suo interno anche il componente relativo al Match History.

## Match History

È rappresentato dal component `app/ui/identity/users/match-history/match-history.component.ts` e visualizza l'elenco delle ultime 20 partite giocate, visualizzando per ognuna di queste data e ora, avversario ed esito della partita.

**Pagina profilo dell'admin**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/profile-admin.png)

**Pagina profilo di un utente moderabile**

![](https://github.com/snalesso/UniVe.TAW/blob/master/docs/screenshots/web/profile-mod-on-player.png)