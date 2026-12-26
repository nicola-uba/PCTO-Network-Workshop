# 2. Bot Telegram in Python

[← Tutti i progetti](../README.md)

**Difficoltà:** base · **Prerequisiti:** le basi di Python (variabili, funzioni, condizioni) · **Da leggere prima:** [Concetti: API, bot e strumenti di programmazione](../concetti/02-api-bot.md)

## Che cosa realizzerete

Creerete un contatto Telegram che risponde da solo. Deciderete voi che cosa sa fare, lo programmerete in Python, gli farete leggere dati da Internet e lo metterete su un server, dove resterà acceso giorno e notte.

Lungo il percorso userete strumenti che ogni programmatore usa al lavoro: librerie, API, Git, log e servizi.

![Il percorso di un messaggio dal telefono al bot e ritorno](../assets/bot-percorso.svg)

Seguite i numeri: il messaggio arriva a Telegram (1), che lo passa al vostro programma (2). Se servono dati, il programma li chiede a un altro servizio (3 e 4), poi rimanda la risposta (5 e 6).

## Cosa serve

- **Un account Telegram.**
- **Un PC con Python 3.10 o successivo** e un editor, per esempio VS Code.
- **Per l'ultima fase**, un container Ubuntu creato nel [progetto 1](01-homeserver-proxmox.md). Senza container il bot funziona lo stesso, ma solo mentre il vostro PC è acceso.

## Fase 1: progettare prima di programmare

La tentazione è iniziare subito a scrivere codice. Ma se non sapete con precisione che cosa volete, finirete per riscriverlo più volte.

1. **Decidete a cosa serve il bot**, con una sola frase: "Il mio bot aiuta ___ a ___". Qualche idea: meteo, quiz, promemoria dei compiti, orario scolastico.
2. **Elencate i comandi.** Su Telegram iniziano con `/`. Per ognuno scrivete che cosa risponde. Ne bastano tre o quattro.

| Comando | Che cosa fa | Esempio di risposta |
|---|---|---|
| `/start` | dà il benvenuto | "Ciao! Ti dico che tempo fa." |
| `/meteo Bari` | dà il meteo di una città | "A Bari ci sono 18 gradi." |

3. **Disegnate un diagramma di flusso** di una conversazione. Prevedete anche i casi storti: che cosa risponde il bot se la città non esiste?

## Fase 2: registrare il bot

Telegram deve sapere che il vostro bot esiste. La registrazione si fa parlando con un altro bot, BotFather.

1. Su Telegram cercate **@BotFather** e controllate che abbia la spunta di verifica: esistono imitazioni.
2. Inviate `/newbot` e scegliete un **nome**, quello che si vede nella chat, e uno **username**, unico in tutto Telegram.
3. BotFather risponde con il **token**, la chiave che permette al vostro programma di agire come quel bot.

> [!CAUTION]
> Chi possiede il token controlla il bot. Non scrivetelo nel codice, non inviatelo in chat e non caricatelo su GitHub. Se succede, revocatelo subito da BotFather: il vecchio token smetterà di funzionare.

## Fase 3: preparare l'ambiente di lavoro

Ora si prepara il banco da lavoro. Lo si fa una volta sola e si evitano molti problemi dopo.

1. **Create una cartella** per il progetto e inizializzate un repository Git. Da questo momento ogni commit sarà un punto a cui poter tornare.
2. **Create un ambiente virtuale** con il modulo `venv` e attivatelo. Tiene le librerie di questo progetto separate dalle altre. Quando è attivo, il suo nome compare di solito all'inizio della riga del terminale.
3. **Installate la libreria** `python-telegram-bot` con `pip`. Si occupa del dialogo con Telegram, così voi pensate solo a che cosa rispondere.
4. **Mettete il token in un file `.env`** o in una variabile d'ambiente. Il codice conterrà solo il *nome* del valore da leggere, non il valore.
5. **Aggiungete `.env` e la cartella dell'ambiente virtuale a `.gitignore`**, prima del primo commit. L'ordine conta: un segreto salvato in un commit resta nella storia anche se poi cancellate il file.

> **Se non va:** se Python dice che non trova la libreria, quasi sempre l'ambiente virtuale non è attivo.

## Fase 4: il bot risponde

L'obiettivo è la cosa più piccola che funziona: un bot che dice ciao. Meglio un passo piccolo e verificato di cento righe da correggere tutte insieme.

1. **Leggete l'esempio introduttivo** della libreria. Spiegatelo a un compagno riga per riga. Dove vi bloccate c'è qualcosa da capire meglio.
2. **Individuate i tre pezzi** che troverete in ogni bot:
   - l'*applicazione*, che si collega a Telegram usando il token;
   - i *gestori* (handler), che collegano un comando a una funzione;
   - le *funzioni*, che decidono che cosa rispondere.
3. Fate leggere al programma il token dall'ambiente e avviatelo in **long polling**: il bot chiede di continuo a Telegram se ci sono novità.
4. Gestite `/start` e `/help`. Il secondo elenca i comandi: è il manuale del vostro bot.
5. Fate rispondere il bot anche a un messaggio qualsiasi, ripetendo il testo. Così verificate di saper leggere ciò che scrive l'utente.
6. Provatelo dal telefono. Se funziona, fate un commit.

Nell'esempio incontrerete le parole `async` e `await`. Servono a non bloccare il programma: mentre aspetta una risposta per un utente, può occuparsi degli altri. È come un cameriere che non resta fermo davanti alla cucina.

> **Se non va:** leggete l'**ultima** riga dell'errore, che dice che cosa è successo. Un errore di autorizzazione indica un token sbagliato, un conflitto indica che il bot è già avviato da un'altra parte.

## Fase 5: funzioni vere

Adesso realizzate ciò che avete progettato, **un comando alla volta**. Provate ogni comando prima di passare al successivo: se qualcosa si rompe, saprete dove guardare.

1. **Aggiungete un comando con un parametro**, come `/meteo Bari`. Il programma deve separare il comando dal resto e controllare che il resto ci sia.
2. **Collegate un'API esterna.** Open-Meteo non richiede una chiave per l'uso non commerciale. Procedete così:
   1. cercate nella documentazione quale indirizzo chiamare e con quali parametri;
   2. apritelo nel browser e osservate la risposta JSON;
   3. trovate il dato che vi interessa e segnate il percorso per raggiungerlo;
   4. solo ora fatelo fare al programma.

   Un indizio: il servizio vuole latitudine e longitudine, non il nome della città. Cercate nella stessa documentazione come ottenerle.
3. **Aggiungete dei pulsanti** per le scelte frequenti. Per l'utente sono più comodi e riducono gli errori di battitura.
4. **Salvate i dati importanti.** Le variabili spariscono quando il programma si ferma. Se il bot deve ricordare qualcosa, come la città preferita, usate un database SQLite.

> [!NOTE]
> Se salvate informazioni sugli utenti, conservate solo quelle necessarie e dite a che cosa servono. I dati personali sono protetti dalla legge.

## Fase 6: provare a romperlo

Gli utenti scriveranno cose che non avete previsto. Meglio scoprirlo ora.

1. **Fate i vandali**: comando senza parametro, città inesistente, messaggio lunghissimo, emoji, PC senza Internet.
2. **Annotate ogni problema** e risolvetelo in modo che il bot non si fermi e l'utente capisca. "Non trovo questa città, controlla il nome" aiuta, "Errore 500" no.
3. **Registrate gli errori in un log**: l'utente vede un messaggio semplice, voi trovate i dettagli tecnici. Controllate che nel log non compaia il token.
4. Fate provare il bot a un compagno **senza spiegargli nulla** e osservate dove si blocca.

## Fase 7: metterlo in funzione

Finora il bot vive finché il vostro terminale resta aperto. Per tenerlo sempre acceso serve un server.

1. **Copiate il progetto nel container Ubuntu**, per esempio con Git. Il file `.env` non arriverà, perché è escluso: create lì una nuova copia, leggibile solo dal bot.
2. Installate il pacchetto `python3-venv`, ricreate l'ambiente virtuale e installate le librerie. L'ambiente non si copia da un computer all'altro.
3. **Create un utente di sistema dedicato.** Se il bot avesse una falla, chi la sfruttasse avrebbe solo i permessi di quell'utente, non quelli di `root`.
4. **Create un servizio `systemd`.** È un piccolo file che indica quale programma avviare, con quale utente e che cosa fare se si blocca. Cercate nella documentazione le voci per l'avvio, l'utente e il riavvio automatico.
5. Avviate il servizio, attivatelo all'accensione e controllatene lo stato con `systemctl` e i log con `journalctl`.
6. **Spegnete la copia sul vostro PC.** Due copie dello stesso bot in long polling vanno in conflitto.

Notate che non avete aperto nessuna porta sul router. È il bot a chiamare Telegram, non il contrario.

## Verifica finale

- [ ] Tutti i comandi progettati funzionano.
- [ ] Il bot resiste a input sbagliati e all'assenza di rete.
- [ ] Il token non compare nel codice né nella storia di Git.
- [ ] Il bot riparte da solo dopo un riavvio del container.
- [ ] Un compagno riesce a usarlo leggendo solo `/help`.
- [ ] Sapete spiegare il percorso di un messaggio, dall'invio alla risposta.

## Per andare oltre

- **Messaggi programmati:** per esempio, il meteo ogni mattina alle 7.
- **Conversazioni in più passaggi:** il bot fa una domanda e ricorda la risposta.
- **Comandi riservati:** solo alcuni utenti possono usarli.
- **Sentinella:** il bot avvisa quando un server del laboratorio non risponde.

## Documentazione

- [Funzioni dei bot Telegram](https://core.telegram.org/bots/features)
- [Bot API di Telegram](https://core.telegram.org/bots/api)
- [python-telegram-bot](https://docs.python-telegram-bot.org/en/stable/)
- [Il primo bot, passo per passo](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Extensions---Your-first-Bot)
- [Tutorial di Python in italiano](https://docs.python.org/it/3/tutorial/)
- [Ambienti virtuali in Python](https://docs.python.org/it/3/library/venv.html)
- [Il libro di Git in italiano](https://git-scm.com/book/it/v2)
- [Open-Meteo](https://open-meteo.com)
