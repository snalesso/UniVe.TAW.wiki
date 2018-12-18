> <u>**Importante**: Prima di avviare il client, assicurarsi di che il task "Export dependencies" del progetto WebService sia stato eseguito almeno una volta, tramite il pannello dei task o tramite il debug launcher "Export dependencies & launch WebService"</u>

* Aprire la cartella <u>UniVe.TAW.Mobile</u> in Visual Studio Code
* Aprire il file <a href="https://github.com/snalesso/UniVe.TAW/blob/master/UniVe.TAW.Mobile/src/app/services/ServiceConstants.ts"><u>src\app\services\ServiceConstants.ts</u></a>
  * Web browser
    * Impostare l'IP del servizio web a: `127.0.0.1`
    * Eseguire il **task**: `ionic cordova run browser`
  * Emulatore Android
    * Impostare l'IP del servizio web a: `10.0.2.2`
    * Eseguire il **task**: `ionic cordova run android`