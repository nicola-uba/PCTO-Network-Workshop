# Concetti: API, bot e strumenti di programmazione

[← Tutti i progetti](../README.md) · Serve per: [Bot Telegram in Python](../progetti/02-bot-telegram.md)

## Che cos'è un bot

Un bot è un programma che usa un servizio al posto di una persona. Un bot Telegram appare come un contatto qualsiasi, ma a leggere i messaggi e a rispondere è un programma scritto da voi.

Il bot **non gira dentro Telegram**: gira su un vostro computer. Se lo spegnete, il bot smette di rispondere. Telegram fa solo da postino.

![Il percorso di un messaggio dal telefono al bot e ritorno](../assets/bot-percorso.svg)

## API

Un'API (*Application Programming Interface*) è l'insieme di regole con cui un programma chiede qualcosa a un altro programma.

Pensate a un ristorante. Voi non entrate in cucina: leggete il menù, ordinate al cameriere e ricevete il piatto. L'API è il cameriere con il suo menù: dice che cosa si può chiedere e in che modo, senza mostrare come viene preparato.

- La **richiesta** è l'ordine: "dammi il meteo di Bari".
- La **risposta** è il piatto: i dati richiesti, oppure un messaggio d'errore.

Il vostro bot userà due API: quella di Telegram per i messaggi e quella di un servizio esterno per i dati.

## JSON

JSON è il formato più usato per scambiare dati tra programmi. È testo, organizzato in coppie *nome: valore*. Per esempio `{"citta": "Bari", "gradi": 18}` contiene due informazioni: la città e la temperatura.

Le parentesi graffe racchiudono un oggetto, quelle quadre un elenco. Un oggetto può contenerne altri, come cartelle dentro cartelle. Il vostro programma dovrà aprire quelle giuste per trovare il dato che cerca.

## Token

Il token è una lunga stringa segreta che identifica il bot. Quando il programma lo presenta, Telegram sa quale bot sta parlando e obbedisce.

Vale quindi come una password, anzi di più: **chi ha il token controlla il bot**. Non va scritto nel codice, inviato in chat o mostrato in uno screenshot. Se finisce in giro va revocato e sostituito.

## Variabili d'ambiente e file `.env`

Se il token non può stare nel codice, dove si mette? In una **variabile d'ambiente**: un valore che il sistema operativo passa al programma quando lo avvia. Il codice contiene solo l'istruzione "leggi il valore chiamato così", non il segreto.

Per comodità queste variabili si raccolgono spesso in un file chiamato `.env`, che resta solo sul vostro computer.

## Long polling e webhook

![Confronto tra long polling e webhook](../assets/polling-webhook.svg)

Come fa il bot a sapere che è arrivato un messaggio? Ci sono due modi.

- **Long polling**: il bot chiede a Telegram "ci sono novità?" e resta in attesa della risposta, poi richiede. È come telefonare al corriere per sapere del pacco. È semplice, perché la chiamata parte dal bot: non serve aprire porte.
- **Webhook**: è Telegram a contattare il bot appena c'è un messaggio, come il corriere che suona al campanello. È più efficiente con molti utenti, ma il bot deve essere raggiungibile da Internet in HTTPS.

Nel progetto si usa il long polling.

## Librerie

Una libreria è codice già scritto da altri, che potete usare nel vostro programma. `python-telegram-bot`, per esempio, si occupa di tutti i dettagli della comunicazione con Telegram: voi scrivete solo che cosa deve fare il bot. In Python le librerie si installano con `pip`.

## Ambiente virtuale

Due progetti possono aver bisogno di versioni diverse della stessa libreria. Un ambiente virtuale (`venv`) è una cartella con le librerie di **un solo progetto**, separate dal resto del computer. Prima di lavorare lo si *attiva*, così Python sa quali librerie usare.

## Git

Git conserva la storia di un progetto. Ogni **commit** è una fotografia dei file con un messaggio che spiega la modifica. Se qualcosa si rompe potete vedere che cosa è cambiato e tornare indietro.

- Il **repository** è il progetto con tutta la sua storia.
- **GitHub** è un sito che ne ospita una copia, utile per condividerla.
- Il file **`.gitignore`** elenca ciò che Git deve ignorare, come `.env`.

Attenzione: cancellare un segreto con un nuovo commit non basta, perché resta nella storia.

## Database

Quello che un programma tiene in memoria sparisce quando si chiude. Per conservare i dati servono file o un **database**, cioè un archivio organizzato in tabelle. SQLite è un database racchiuso in un solo file: non richiede un server ed è perfetto per iniziare.

## Mettetevi alla prova

1. Che cosa succede al bot se spegnete il computer su cui gira?
2. Perché il token non va scritto nel codice, anche se il repository è privato?
3. Perché con il long polling non serve aprire porte sul router?
4. In `{"citta": "Bari", "gradi": 18}`, qual è il nome e quale il valore della seconda coppia?
