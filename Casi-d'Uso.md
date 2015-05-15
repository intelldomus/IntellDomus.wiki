<table>
   <tr>
     <td>Nome:</td><td>Valori temperatura e umidità con Arduino</td>
   </tr>
   <tr>
     <td>Descrizione:</td><td>I valori vengono visualizzati su un’interfaccia web</td>
   </tr>
   <tr>
     <td>Attore Principale:</td><td>Utente</td>
   </tr>
   <tr>
     <td>Attore Secondario:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Precondizioni:</td><td>Browser aperto</td>
   </tr>
   <tr>
     <td>Attore Secondario:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Flusso Principale:</td>
     <td>
        - L’utente inserisce l’URL <br>
        - Ogni INTERVALLO secondi: <br>
          &nbsp; &nbsp; - Il sistema legge temperatura, umidità corrente dal Data Base <br>
          &nbsp; &nbsp; - Il sistema visualizza i valori letti <br>
        - L’utente può scegliere quali LED accendere/spegnere nelle varie stanze. <br>
     </td>
   </tr>
   <tr>
     <td>Post Condizioni:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Flusso Alternativo:</td><td>Nel caso in cui il Data Base sia irraggiungibile, visualizza un messaggio di errore.</td>
   </tr>

</table>

<br>

<table>
   <tr>
     <td>Nome:</td><td>Sintesi Vocale</td>
   </tr>
   <tr>
     <td>Descrizione:</td><td>Il sistema elabora le richieste dell'utente tramite sintesi vocale</td>
   </tr>
   <tr>
     <td>Attore Principale:</td><td>Utente</td>
   </tr>
   <tr>
     <td>Attore Secondario:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Precondizioni:</td><td>Browser aperto</td>
   </tr>
   <tr>
     <td>Attore Secondario:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Flusso Principale:</td>
     <td>
        - L’utente inserisce l’URL <br>
        - L'utente seleziona l'immagine raffigurante il microfono <br>
        - Il sistema fa partire l'ascolto <br>
        - L’utente comunica ciò che vuole fare <br>
        - Il sistema elabora i dati <br>
     </td>
   </tr>
   <tr>
     <td>Post Condizioni:</td><td>Nessuno</td>
   </tr>
   <tr>
     <td>Flusso Alternativo:</td><td>In caso di errore riguardo l'elaborazione, viene mostrato un messaggio di errore</td>
   </tr>

</table>