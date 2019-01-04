La pagina profilo permette di visualizzare tutte le informazioni relative ad un utente, comprendendo oltre all'anagrafica dell'account anche lo storico delle partite giocate e i comandi di moderazione (visualizzabili solo dagli utenti con poteri elevati).
È rappresentata dal component `ui/identity/users/profile/profile.component.ts`, il quale visualizza al suo interno anche il componente Match History.

## Match History

È rappresentato dal component `ui/identity/users/match-history/match-history.component.ts` e visualizza l'elenco delle ultime 20 partite giocate, visualizzando per ognuna di queste data e ora, avversario ed esito della partita.