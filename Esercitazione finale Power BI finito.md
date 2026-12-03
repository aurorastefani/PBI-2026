###### ESERCITAZIONE FINALE POWER BI

###### Punto 1 – Il ruolo di dbt

###### 

###### dbt (Data Build Tool) è uno strumento utilizzato per trasformare e modellare i dati attraverso SQL. All'interno di una pipeline dati permette di organizzare le trasformazioni, creare modelli riutilizzabili, controllare la qualità dei dati e documentare il progetto. I dati vengono estratti da una sorgente, trasformati con dbt e successivamente utilizzati per l'analisi e la visualizzazione in Power BI.

###### 

###### Punto 2 – Progettare un modello di staging

###### 

###### Lo staging è il primo livello in cui sistemiamo i dati originali.

###### Nel livello staging facciamo operazioni come:

###### rinominare le colonne;

###### eliminare colonne non necessarie;

###### sistemare i dati;

###### rendere i nomi delle colonne più leggibili;

###### mantenere una struttura ordinata.

###### 

###### Punto 3 – Controlli di qualità

###### 

###### Controllo delle chiavi univoche: verificare che ogni cliente abbia un CustomerId unico e non duplicato.

###### Controllo dei valori nulli: verificare che il campo CustomerId non sia vuoto.

###### Possiamo anche aggiungere:

###### controllo che il prezzo di una traccia sia maggiore o uguale a zero;

###### controllo che il totale delle fatture sia positivo.

###### 

###### Punto 4 – Organizzazione e riutilizzo SQL

###### 

###### dbt permette di organizzare le trasformazioni SQL in modelli separati e collegati tra loro. Ogni modello può essere riutilizzato da altri modelli attraverso la funzione ref(). In questo modo il codice è più ordinato, facile da mantenere e permette di costruire una pipeline di dati automatizzata. dbt permette inoltre di eseguire test e documentare i modelli.

###### 

###### 

###### 

###### 

###### 

###### POWER QUERY

###### Ho collegato Power BI al database MySQL locale chinook (server localhost) con il connettore Database MySQL, dopo aver installato MySQL Connector/NET. Ho importato 11 tabelle: album, artist, customer, employee, genre, invoice, invoiceline, mediatype, playlist, playlisttrack, track. Ho escluso la tabella di servizio \_demodb\_import.

###### Ho verificato struttura e tipi delle colonne in ogni tabella. Le chiavi sono numeri interi, i campi descrittivi sono testo e UnitPrice è già Numero decimale.Ho rinominato le colonne (esempio InvoiceDate → Data).

###### Ho attivato Qualità colonna, Distribuzione colonna e Profilo colonna, impostando la profilatura sull'intero set di dati. Le colonne esaminate risultano valide al 100%, senza errori né vuoti (esempio PlaylistId, Name). Le chiavi hanno valori univoci, quindi non ci sono duplicati. I nomi ripetuti in playlist (esempio "Music", "Movies") sono normali e non vanno eliminati, perché ogni riga ha un PlaylistId diverso.

###### Eliminate le colonne di navigazione (Chinook.employee e Chinook.inoice).

###### Sostituito i null dalla colonna state con N/D.

###### 

###### 

###### FATTI vs. DIMENSIONI

###### Tabelle dei fatti principali:

###### invoice (testata delle fatture/ordini: data, cliente, totale). 

###### invoiceline (righe d'ordine: quantità, prezzo unitario, dettaglio per traccia — è il livello più granulare delle vendite). 

###### (Opzionale/particolare) playlisttrack (tabella ponte molti-a-molti tra playlist e tracce, se ti serve analizzare le playlist).

###### Tabelle dimensionali:

###### customer (clienti) 

###### employee (dipendenti/agenti di supporto)

###### track (brani musicali) 

###### album (album) 

###### artist (artisti) 

###### genre (generi) 

###### mediatype (formati/tipi media) 

###### playlist (playlist) 









###### Chiavi primarie (PK) e chiavi esterne (FK)

###### Customer: PK CustomerId → FK in invoice.CustomerId 

###### employee: PK EmployeeId → FK in customer.SupportRepId 

###### invoice: PK InvoiceId → FK in invoiceline.InvoiceId 

###### track: PK TrackId → FK in invoiceline.TrackId

###### album: PK AlbumId → FK in track.AlbumId 

###### artist: PK ArtistId → FK in album.ArtistId 

###### genre: PK GenreId → FK in track.GenreId 

###### mediatype: PK MediaTypeId → FK in track.MediaTypeId 

###### playlist: PK PlaylistId → FK in playlisttrack.PlaylistId 







###### ESERCIZIO N. 6

1\)

###### Power BI Desktop

###### Serve per costruire il progetto:

###### \*Importare database ed Excel

###### \*Pulire i dati con Power Query

###### \*Creare relazioni tra tabelle

###### \*Creare misure DAX

###### Mentre Power BI service

###### È la versione online, accessibile dal browser.

###### Serve soprattutto per:

###### \*Pubblicare i report creati

###### \*Condividere i report con altre persone

###### \*Visualizzare i dati online

###### \*Programmare aggiornamenti automatici

###### \*Collaborare con colleghi

###### \*Realizzare grafici e report



###### 2\) Work space è una suite di strumenti cloud creata da Google per comunicare, collaborare e lavorare da remoto su documenti, email e progetti.

###### 3)Quando pubblichi un file PBIX da Power BI Desktop, il sistema carica sul servizio cloud di Power BI (nell'area di lavoro scelta) sia il report sia il modello semantico (ex dataset) con i relativi dati.

###### 4)La differenza principale è che Import copia e comprime i dati in memoria dentro Power BI (offrendo massime prestazioni, ma aggiornamenti non in tempo reale), mentre DirectQuery lascia i dati nel database originale ed esegue query in tempo reale a ogni interazione.

###### 5)Le principali modalità di condivisione di un report in Power BI permettono di distribuire dati a colleghi, clienti o al pubblico, a seconda del livello di controllo e collaborazione richiesto:

###### • Aree di lavoro (Workspace): collaborazione in team assegnando ruoli (Visualizzatore, Collaboratore, Membro, Amministratore) per creare, modificare e gestire report e modelli semantici insieme.

###### • App di Power BI: distribuzione strutturata e in sola lettura (salvo permessi extra) di un pacchetto curato di report e dashboard verso un ampio pubblico aziendale o gruppi di destinatari.

###### • Integrazione in Microsoft Teams, SharePoint o PowerPoint: incorporamento di report o singoli oggetti visivi interattivi/filtrati direttamente negli strumenti di lavoro quotidiani.

###### • Pubblica sul Web: pubblicazione pubblica (tramite link o codice di incorporamento per siti web/blog) adatta solo a dati non riservati, poiché chiunque su internet può visualizzarli.

