# 2. Bot Telegram in Python

[← Tutti i progetti](../README.md)

![Progetto 2: Bot Telegram in Python](../assets/testate/02-bot-telegram.svg)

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

### In pratica

![Esempio di conversazione con BotFather per creare un bot](../assets/botfather.png)

BotFather risponde in inglese: lo schema riassume la conversazione in italiano.

1. Aprite Telegram, cercate `@BotFather` e premete **Avvia**.
2. Scrivete `/newbot`.
3. BotFather chiede un **nome**: scrivete quello che volete mostrare, per esempio `Meteo di Mario`.
4. Poi chiede uno **username**. Deve essere libero e finire con `bot`, per esempio `meteo_di_mario_bot`. Se è già usato, provatene un altro.
5. Nella risposta trovate il link al bot e il token, una sequenza simile a `123456789:ABCdef...`. Copiatelo: vi serve nella prossima fase.
6. Con `/setcommands` potete dare a Telegram l'elenco dei comandi, da mostrare mentre l'utente scrive. Scegliete il bot e inviate:

   ```text
   start - saluto iniziale
   help - elenco dei comandi
   meteo - meteo di una città
   ```

Se aprite il bot e premete **Avvia** non succede nulla. È normale: esiste il contatto, ma non ancora il programma che risponde.

## Fase 3: preparare l'ambiente di lavoro

Ora si prepara il banco da lavoro. Lo si fa una volta sola e si evitano molti problemi dopo.

1. **Create una cartella** per il progetto e inizializzate un repository Git. Da questo momento ogni commit sarà un punto a cui poter tornare.
2. **Create un ambiente virtuale** con il modulo `venv` e attivatelo. Tiene le librerie di questo progetto separate dalle altre. Quando è attivo, il suo nome compare di solito all'inizio della riga del terminale.
3. **Installate la libreria** `python-telegram-bot` con `pip`. Si occupa del dialogo con Telegram, così voi pensate solo a che cosa rispondere.
4. **Mettete il token in un file `.env`** o in una variabile d'ambiente. Il codice conterrà solo il *nome* del valore da leggere, non il valore.
5. **Aggiungete `.env` e la cartella dell'ambiente virtuale a `.gitignore`**, prima del primo commit. L'ordine conta: un segreto salvato in un commit resta nella storia anche se poi cancellate il file.

### In pratica

1. Aprite un terminale e create la cartella:

   ```bash
   mkdir bot-meteo
   cd bot-meteo
   git init
   ```

2. Create l'ambiente virtuale:

   ```bash
   python3 -m venv .venv
   ```

   Su Windows scrivete `python` al posto di `python3`. Su Ubuntu serve prima `sudo apt install python3-venv`.
3. Attivatelo. Va fatto ogni volta che aprite un nuovo terminale:

   | Sistema | Comando |
   |---|---|
   | Linux e macOS | `source .venv/bin/activate` |
   | Windows (PowerShell) | `.venv\Scripts\Activate.ps1` |

   All'inizio della riga compare `(.venv)`.
4. Installate le librerie e annotatele in un file, che servirà per ricreare l'ambiente sul server:

   ```bash
   pip install python-telegram-bot python-dotenv
   pip freeze > requirements.txt
   ```

   `python-dotenv` legge il file `.env`.
5. Create il file `.env` con il vostro token, senza spazi e senza virgolette:

   ```text
   TELEGRAM_TOKEN=incollate-qui-il-token
   ```

6. Create il file `.gitignore`:

   ```text
   .env
   .venv/
   __pycache__/
   bot.db
   ```

7. Controllate prima di salvare:

   ```bash
   git status
   ```

   Nell'elenco **non** deve comparire `.env`. Se compare, ricontrollate `.gitignore`. Se non c'è, salvate:

   ```bash
   git add .
   git commit -m "Preparo il progetto"
   ```

> **Se non va:** se Python dice che non trova la libreria, quasi sempre l'ambiente virtuale non è attivo.

## Fase 4: il bot risponde

L'obiettivo è la cosa più piccola che funziona: un bot che dice ciao. Meglio un passo piccolo e verificato di cento righe da correggere tutte insieme.

1. **Leggete il codice di esempio** qui sotto. Spiegatelo a un compagno riga per riga. Dove vi bloccate c'è qualcosa da capire meglio.
2. **Individuate i tre pezzi** che troverete in ogni bot:
   - l'*applicazione*, che si collega a Telegram usando il token;
   - i *gestori* (handler), che collegano un comando a una funzione;
   - le *funzioni*, che decidono che cosa rispondere.
3. Fate leggere al programma il token dall'ambiente e avviatelo in **long polling**: il bot chiede di continuo a Telegram se ci sono novità.
4. Gestite `/start` e `/help`. Il secondo elenca i comandi: è il manuale del vostro bot.
5. Fate rispondere il bot anche a un messaggio qualsiasi, ripetendo il testo. Così verificate di saper leggere ciò che scrive l'utente.
6. Provatelo dal telefono. Se funziona, fate un commit.

Nel codice incontrerete le parole `async` e `await`. Servono a non bloccare il programma: mentre aspetta una risposta per un utente, può occuparsi degli altri. È come un cameriere che non resta fermo davanti alla cucina.

### In pratica

Create il file `bot.py` con questo contenuto. Scrivetelo a mano invece di incollarlo: vi obbliga a leggere ogni riga.

```python
import logging
import os

from dotenv import load_dotenv
from telegram import Update
from telegram.ext import Application, CommandHandler, ContextTypes, MessageHandler, filters

logging.basicConfig(format="%(asctime)s %(levelname)s %(message)s", level=logging.INFO)
# httpx scrive nel log gli indirizzi che chiama, e lì dentro c'è il token
logging.getLogger("httpx").setLevel(logging.WARNING)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await update.message.reply_text("Ciao! Scrivi /help per vedere che cosa so fare.")


async def aiuto(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await update.message.reply_text("/start - saluto\n/help - questo elenco")


async def eco(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await update.message.reply_text(f"Hai scritto: {update.message.text}")


def main() -> None:
    load_dotenv()  # legge il file .env
    app = Application.builder().token(os.environ["TELEGRAM_TOKEN"]).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", aiuto))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, eco))

    app.run_polling()


if __name__ == "__main__":
    main()
```

Che cosa succede, dall'alto in basso:

- **`import`** carica gli strumenti: quelli di Python, poi quelli delle librerie.
- **`logging`** scrive il diario del programma. La riga su `httpx` serve alla sicurezza: senza, il token finirebbe nel log.
- **`start`, `aiuto`, `eco`** sono le funzioni che rispondono. `update` contiene il messaggio ricevuto, `reply_text` invia la risposta.
- **`add_handler`** collega ogni comando alla sua funzione: "quando arriva `/start`, esegui `start`".
- **`filters.TEXT & ~filters.COMMAND`** significa "testo, ma non comandi". Il simbolo `~` vuol dire "non".
- **`run_polling`** fa partire il ciclo: chiede novità a Telegram finché non fermate il programma.

Avviatelo:

```bash
python bot.py
```

Aprite il bot su Telegram e provate `/start`, `/help` e una frase qualsiasi. Per fermarlo premete **Ctrl+C**. Poi salvate:

```bash
git add bot.py
git commit -m "Il bot risponde a start e help"
```

**Provate voi:** aggiungete un comando `/ciao` che saluta usando il nome dell'utente. Lo trovate in `update.effective_user.first_name`.

> **Se non va:** leggete l'**ultima** riga dell'errore, che dice che cosa è successo. Un errore di autorizzazione indica un token sbagliato, un conflitto indica che il bot è già avviato da un'altra parte.

## Fase 5: funzioni vere

Adesso realizzate ciò che avete progettato, **un comando alla volta**. Provate ogni comando prima di passare al successivo: se qualcosa si rompe, saprete dove guardare.

1. **Aggiungete un comando con un parametro**, come `/meteo Bari`. Il programma deve separare il comando dal resto e controllare che il resto ci sia.
2. **Collegate un'API esterna.** Open-Meteo non richiede una chiave per l'uso non commerciale. Procedete così:
   1. cercate nella documentazione quale indirizzo chiamare e con quali parametri;
   2. apritelo nel browser e osservate la risposta JSON;
   3. trovate il dato che vi interessa e segnate il percorso per raggiungerlo;
   4. solo ora fatelo fare al programma.

   Il servizio vuole latitudine e longitudine, non il nome della città. Servono quindi due richieste: una per trovare le coordinate, una per il meteo.
3. **Aggiungete dei pulsanti** per le scelte frequenti. Per l'utente sono più comodi e riducono gli errori di battitura.
4. **Salvate i dati importanti.** Le variabili spariscono quando il programma si ferma. Se il bot deve ricordare qualcosa, come la città preferita, usate un database SQLite.

> [!NOTE]
> Se salvate informazioni sugli utenti, conservate solo quelle necessarie e dite a che cosa servono. I dati personali sono protetti dalla legge.

### In pratica: il comando `/meteo`

**1. Guardate i dati.** Aprite nel browser questi due indirizzi:

- [cerca le coordinate di Bari](https://geocoding-api.open-meteo.com/v1/search?name=Bari&count=1&language=it)
- [meteo a quelle coordinate](https://api.open-meteo.com/v1/forecast?latitude=41.12&longitude=16.87&current=temperature_2m,wind_speed_10m)

Nel primo trovate `latitude` e `longitude` dentro l'elenco `results`. Nel secondo la temperatura è in `current`, alla voce `temperature_2m`.

**2. Create `meteo.py`**, che fa le stesse due richieste. Tenerlo separato dal bot permette di provarlo e correggerlo da solo.

```python
import httpx

GEOCODING = "https://geocoding-api.open-meteo.com/v1/search"
PREVISIONI = "https://api.open-meteo.com/v1/forecast"


async def cerca_meteo(citta: str) -> str | None:
    """Restituisce una frase con il meteo, oppure None se la città non esiste."""
    async with httpx.AsyncClient(timeout=10) as client:
        # 1. Dal nome della città alle coordinate
        risposta = await client.get(GEOCODING, params={"name": citta, "count": 1, "language": "it"})
        risposta.raise_for_status()
        risultati = risposta.json().get("results")
        if not risultati:
            return None
        luogo = risultati[0]

        # 2. Dalle coordinate al meteo attuale
        risposta = await client.get(PREVISIONI, params={
            "latitude": luogo["latitude"],
            "longitude": luogo["longitude"],
            "current": "temperature_2m,wind_speed_10m",
        })
        risposta.raise_for_status()
        ora = risposta.json()["current"]

    return f"A {luogo['name']} ci sono {ora['temperature_2m']} °C e vento a {ora['wind_speed_10m']} km/h."
```

`raise_for_status` segnala un errore se il servizio ha risposto male. `risultati[0]` prende il primo elemento dell'elenco: in Python si conta da zero.

**3. Create `archivio.py`**, che ricorda l'ultima città cercata da ogni utente:

```python
import sqlite3

DATABASE = "bot.db"


def prepara() -> None:
    with sqlite3.connect(DATABASE) as db:
        db.execute("CREATE TABLE IF NOT EXISTS preferite (utente INTEGER PRIMARY KEY, citta TEXT)")


def salva_citta(utente: int, citta: str) -> None:
    with sqlite3.connect(DATABASE) as db:
        # I punti interrogativi impediscono a un testo malevolo di diventare un comando SQL
        db.execute("INSERT OR REPLACE INTO preferite VALUES (?, ?)", (utente, citta))


def leggi_citta(utente: int) -> str | None:
    with sqlite3.connect(DATABASE) as db:
        riga = db.execute("SELECT citta FROM preferite WHERE utente = ?", (utente,)).fetchone()
    return riga[0] if riga else None
```

**4. Aggiornate gli import di `bot.py`.** Aggiungete `import httpx` sotto `import os`, sostituite la riga `from telegram import Update` e aggiungete le ultime due sotto gli altri import:

```python
from telegram import ReplyKeyboardMarkup, Update

from archivio import leggi_citta, prepara, salva_citta
from meteo import cerca_meteo
```

**5. Sostituite la funzione `start`** con questa, che mostra dei pulsanti. Premerne uno equivale a scrivere quel testo:

```python
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    tastiera = ReplyKeyboardMarkup([["/meteo Bari", "/meteo Roma"], ["/help"]], resize_keyboard=True)
    await update.message.reply_text("Ciao! Ti dico che tempo fa.", reply_markup=tastiera)
```

**6. Aggiungete il comando** prima di `main`:

```python
async def meteo(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    utente = update.effective_user.id
    # context.args contiene le parole scritte dopo il comando
    citta = " ".join(context.args) or leggi_citta(utente)
    if not citta:
        await update.message.reply_text("Dimmi quale città, per esempio: /meteo Bari")
        return

    try:
        frase = await cerca_meteo(citta)
    except httpx.HTTPError:
        logging.exception("Il servizio meteo non risponde")
        await update.message.reply_text("Il servizio meteo non risponde, riprova tra poco.")
        return

    if frase is None:
        await update.message.reply_text("Non trovo questa città. Controlla il nome.")
        return

    salva_citta(utente, citta)
    await update.message.reply_text(frase)
```

Leggetelo come un elenco di controlli: manca la città? Il servizio non risponde? La città non esiste? Solo se tutto va bene si arriva in fondo. Aggiungete `/meteo` anche al testo di `/help`.

**7. Collegate tutto dentro `main`.** Subito dopo `load_dotenv()` aggiungete `prepara()`. Sotto gli altri comandi aggiungete:

```python
    app.add_handler(CommandHandler("meteo", meteo))
```

**8. Provate** `/meteo Bari`, poi `/meteo` da solo: ricorda la città. Infine fate un commit.

**Provate voi:** aggiungete l'umidità. Cercate nella [documentazione di Open-Meteo](https://open-meteo.com/en/docs) il nome del dato e aggiungetelo a `current` e alla frase finale.

## Fase 6: provare a romperlo

Gli utenti scriveranno cose che non avete previsto. Meglio scoprirlo ora.

1. **Fate i vandali**: comando senza parametro, città inesistente, messaggio lunghissimo, emoji, PC senza Internet.
2. **Annotate ogni problema** e risolvetelo in modo che il bot non si fermi e l'utente capisca. "Non trovo questa città, controlla il nome" aiuta, "Errore 500" no.
3. **Registrate gli errori in un log**: l'utente vede un messaggio semplice, voi trovate i dettagli tecnici. Controllate che nel log non compaia il token.
4. Fate provare il bot a un compagno **senza spiegargli nulla** e osservate dove si blocca.

### In pratica

Gli errori previsti sono già gestiti nel comando `/meteo`. Per quelli **imprevisti** aggiungete questa funzione prima di `main`:

```python
async def errore(update: object, context: ContextTypes.DEFAULT_TYPE) -> None:
    logging.error("Errore imprevisto", exc_info=context.error)
```

e collegatela dentro `main`, sotto gli altri comandi:

```python
    app.add_error_handler(errore)
```

Ora fate queste prove e annotate che cosa succede:

| Prova | Risultato atteso |
|---|---|
| `/meteo` da un utente nuovo | chiede quale città |
| `/meteo Zzqxxyy` | dice che non trova la città |
| `/meteo San Giovanni Rotondo` | funziona anche con più parole |
| un adesivo o una foto | nessuna risposta, ma il bot resta acceso |
| staccare la rete, aspettare un minuto e ricollegarla | il bot ricomincia a rispondere |

## Fase 7: metterlo in funzione

Finora il bot vive finché il vostro terminale resta aperto. Per tenerlo sempre acceso serve un server.

1. **Copiate il progetto nel container Ubuntu**, per esempio con Git. Il file `.env` non arriverà, perché è escluso: create lì una nuova copia, leggibile solo dal bot.
2. Installate il pacchetto `python3-venv`, ricreate l'ambiente virtuale e installate le librerie. L'ambiente non si copia da un computer all'altro.
3. **Create un utente di sistema dedicato.** Se il bot avesse una falla, chi la sfruttasse avrebbe solo i permessi di quell'utente, non quelli di `root`.
4. **Create un servizio `systemd`.** È un piccolo file che indica quale programma avviare, con quale utente e che cosa fare se si blocca.
5. Avviate il servizio, attivatelo all'accensione e controllatene lo stato con `systemctl` e i log con `journalctl`.
6. **Spegnete la copia sul vostro PC.** Due copie dello stesso bot in long polling vanno in conflitto.

Notate che non avete aperto nessuna porta sul router. È il bot a chiamare Telegram, non il contrario.

### In pratica

I comandi vanno dati nella console del container, dove siete già `root`.

**1. Preparate programmi e utente:**

```bash
apt update
apt install python3-venv
useradd --system --home-dir /opt/bot-meteo --shell /usr/sbin/nologin bot
mkdir /opt/bot-meteo
```

`nologin` impedisce a chiunque di accedere usando quell'utente.

**2. Copiate i file** `bot.py`, `meteo.py`, `archivio.py` e `requirements.txt` in `/opt/bot-meteo`. Se il progetto è su GitHub potete usare `git clone`; altrimenti createli con `nano`, incollando il contenuto.

**3. Create ambiente e segreto:**

```bash
cd /opt/bot-meteo
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
nano .env
chown -R bot: /opt/bot-meteo
chmod 600 .env
```

In `nano` si salva con **Ctrl+O** e Invio, si esce con **Ctrl+X**. `chown` assegna i file all'utente `bot`, `chmod 600` permette solo a lui di leggere il token.

**4. Create il servizio** con `nano /etc/systemd/system/bot-meteo.service`:

```ini
[Unit]
Description=Bot Telegram del meteo
Wants=network-online.target
After=network-online.target

[Service]
User=bot
WorkingDirectory=/opt/bot-meteo
ExecStart=/opt/bot-meteo/.venv/bin/python bot.py
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

- `User` è l'utente con cui gira il programma.
- `ExecStart` è il comando da avviare. Usa il Python dell'ambiente virtuale, così trova le librerie.
- `Restart` e `RestartSec` lo riavviano dopo 10 secondi in caso di errore.
- `WantedBy` serve a farlo partire all'accensione.

**5. Avviatelo**, dopo aver fermato la copia sul vostro PC:

```bash
systemctl daemon-reload
systemctl enable --now bot-meteo
systemctl status bot-meteo
```

Deve comparire `active (running)`. Per seguire il log usate il comando qui sotto e uscite con Ctrl+C:

```bash
journalctl -u bot-meteo -f
```

**6. La prova finale:** riavviate il container e scrivete al bot. Deve rispondere senza che abbiate toccato nulla.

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
