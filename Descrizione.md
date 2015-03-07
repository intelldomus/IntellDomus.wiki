**Membri:** Simone Codognotto, Christian Grassi, Marco Rosselli


**Obiettivo:** Il progetto prevede un sistema per gestire una casa domotica, comprendente app android e webapp come front end.


### Descrizione: 

- SmaBell(citofono intelligente): Consente, attraverso un sistema di riconoscimento facciale, di conoscere    
  la persona che si trova davanti al citofono e di agire di conseguenza, controllando se la persona  
  è presente all'interno del database.

  Il sistema Invia una notifica al proprietario con un'immagine rilevata dalla camera e una frase vocale 
  che annuncia l'identità dell'ospite. 

  Nel caso non si riesca ad identificare la persona prova ad analizzare la scena per individuare 
  elementi atti a riconoscerla, come ad esempio nomi corrieri, postini ecc. riconoscendoli attraverso         
  eventuali scritte significative ed eventualmente il proprietario può decidere se aprire un canale audio   
  e\o visivo con la persona. 

  Se viene identificato il proprietario la porta viene aperta. Per incrementare la sicurezza 
  l'identificazione viene eseguita in due passaggi: riconoscimento facciale e riconoscimento di un codice qr, 
  generato al momento dal server, e mostrato tramite l'app.

- Sistema di interazione con la casa attraverso sintesi vocale e dettatura vocale.

- l'app mobile comprende un widget per controllare in realtime alcuni valori dello stato della casa, come ad 
  esempio temperatura, umidità, luci, stato allarme  ecc.

- Sistema di allarme: il sistema attraverso una IPCam registra quello che avviene all'intero della casa dopo  
  l'attivazione dell'allarme. Se il sensore di movimento rileva una presenza all'interno della casa, invia  
  una notifica al proprietario. Se quest'ultimo ritiene che l'allarme sia scattato inutilmente può decidere  
  di spegnerlo dall'app inserendo un codice. Il proprietario dall'app può vedere in tempo reale quello che 
  succede all'interno della sua abitazione.

- Sistema HiFi che consente di mandare in esecuzione dei brani presenti sul server. L'utente può caricare i  
  suoi brani sul server attraverso l'app e scegliere la playlist da riprodurre.






