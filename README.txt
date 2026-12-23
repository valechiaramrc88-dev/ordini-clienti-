BONTÀ DI MONTIGLIE - PAGINA INTERATTIVA PER LE RICHIESTE

COSA C'È
- index.html : tutta la pagina (foto, caratteri e prezzi sono dentro il file)
- README.txt : questo foglio

COME PUBBLICARLA

A) Prepara il file
1. In Download fai clic destro sullo zip e scegli "Estrai tutto".
2. Su GitHub va caricato solo index.html. Questo foglio tienilo per te.

B) GitHub
1. Vai su github.com ed entra con il tuo account.
2. In alto a destra premi + e poi "New repository".
3. Repository name:  bonta-di-montiglie
4. Scegli "Private" e premi "Create repository".
5. Clicca "uploading an existing file".
6. Trascina index.html (il file estratto, non lo zip) e aspetta che finisca.
7. Premi "Commit changes".

C) Vercel
1. Vai su vercel.com ed entra con "Continue with GitHub".
2. Premi "Add New" e poi "Project".
3. Accanto a bonta-di-montiglie premi "Import". Se non lo vedi, usa il link
   per modificare i permessi di GitHub e autorizza quel repository.
4. Non cambiare nessuna impostazione e premi "Deploy".
5. Dopo poco la pagina è online: premi "Continue to Dashboard" e copia
   l'indirizzo che finisce con .vercel.app

D) Prova prima di mandarlo
1. Apri il link dal telefono, scegli un prodotto e manda un ordine di prova.
2. Clienti normali:  https://IL-TUO-LINK.vercel.app
3. Rivenditori:      https://IL-TUO-LINK.vercel.app/#attivita

E) Quando hai un file aggiornato
1. Apri il repository su GitHub: "Add file" e poi "Upload files".
2. Trascina il nuovo index.html (stesso nome) e premi "Commit changes".
3. Vercel aggiorna la pagina da solo e il link resta uguale.

COME CAMBIARE PREZZI O SEGNARE UN ESAURITO
1. Apri index.html su GitHub (icona della matita) o con Blocco note.
2. In alto trovi "QUI SI MODIFICANO PRODOTTI E PREZZI".
3. Ogni formato ha due prezzi: ["314 g", 7.50, 6.00]. Il primo è per i privati,
   il secondo per le attività. Cambia tutti e due, con il punto.
4. Non disponibile: scrivi esaurito:true. Il prodotto resta in elenco con la scritta
   "Non disponibile per ora" e non si ordina. Di nuovo disponibile: esaurito:false.
5. Salva. Vercel aggiorna la pagina da solo.

PREZZI PER LE ATTIVITÀ (negozi, B&B, alberghi, ristoranti...)
- Nella pagina c'è il riquadro "Rivenditori, alberghi e B&B" che mostra i prezzi -20%.
- Se vuoi mandare un link che si apre già su quei prezzi, aggiungi #attivita
  alla fine:  https://il-tuo-link.vercel.app/#attivita
- Se non vuoi che i privati vedano il riquadro, in alto nel file scrivi
  MOSTRA_RIQUADRO_ATTIVITA = false : resta valido solo il link con #attivita.

CONFEZIONI E CESTINI
- Il configuratore si vede solo nella pagina dei privati, non in quella attività.
- Dentro ci sono solo i prodotti del catalogo clienti, nel formato e al prezzo
  di vendita. Nelle scatole da 2 e da 3 entrano i vasetti da 212 e 314 g,
  nel cestino tutti i prodotti.
- La pagina somma solo i prodotti e non indica nessun prezzo per la confezione.
- Le Mini confezioni del listino (7,00 e 10,00) restano nella loro sezione.
- MASSIMO_CESTINO = 10 : quanti prodotti si possono mettere (al massimo 10).

FORMATI
- I privati vedono solo il formato standard del listino. Per altre misure c'è
  un riquadro con le note e il pulsante per scriverti su WhatsApp.
- Le attività vedono per composte e confetture anche le altre misure del
  listino rivenditori (314, 212, 106 e 50 g).
- Nel file, null al posto del primo prezzo vuol dire "solo per le attività".
