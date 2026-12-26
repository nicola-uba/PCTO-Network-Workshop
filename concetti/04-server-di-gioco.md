# Concetti: come funziona un server di gioco

[← Tutti i progetti](../README.md) · Serve per: [Server Minecraft Java e Bedrock](../progetti/04-server-minecraft.md)

Se non ricordate che cosa sono IP, porte, servizi e permessi, ripassate prima i [concetti su server e reti](01-server-reti-linux.md).

## Client e server

Quando giocate in multiplayer lavorano almeno due programmi.

- Il **client** è il gioco sul vostro dispositivo: disegna il mondo, riproduce i suoni e legge i comandi.
- Il **server** custodisce il mondo vero: sa dove sono i giocatori, che cosa c'è nelle casse e se un colpo è andato a segno.

Il client non decide, **chiede**. Se provate ad aprire una porta, il client lo comunica al server, che controlla e avvisa tutti gli altri. Se decidesse il client, barare sarebbe facilissimo.

Il server non ha bisogno di mostrare nulla: per questo può girare su una VM senza grafica.

## Java Edition e Bedrock Edition

![Il PC usa il server Java, il telefono il server Bedrock](../assets/minecraft-server.svg)

Minecraft esiste in due edizioni, scritte con linguaggi diversi e con modi diversi di comunicare.

- **Java Edition**: per Windows, macOS e Linux. È la preferita da chi usa le mod.
- **Bedrock Edition**: per telefoni, tablet, console e Windows.

Un client Bedrock non capisce un server Java: è come telefonare a qualcuno che parla un'altra lingua. Servono quindi due server, oppure un traduttore.

## TCP e UDP

![TCP conferma ogni dato, UDP no](../assets/tcp-udp.svg)

Sono i due modi principali di spedire dati in rete.

- **TCP** controlla che tutto arrivi e nell'ordine giusto. Se un pezzo si perde, lo rispedisce. È come una raccomandata con ricevuta: affidabile, ma con qualche attesa in più.
- **UDP** spedisce e va avanti. È come una diretta: se si perde un fotogramma, si continua con il successivo.

In un gioco la posizione di un giocatore cambia di continuo: spesso rispedire un dato vecchio è inutile, perché ne esiste già uno nuovo. Alcuni programmi usano UDP e gestiscono da soli i pochi dati che non possono perdere.

Quando aprite una porta nel firewall dovete indicare anche il protocollo: aprire 25565 TCP **non** apre 25565 UDP.

## Java

Java è un linguaggio di programmazione. I programmi Java non parlano direttamente con il sistema operativo: girano dentro la **JVM** (*Java Virtual Machine*), che fa da interprete. Così lo stesso file `.jar` funziona su Windows, macOS e Linux.

Per eseguire un `.jar` serve la JVM nella versione giusta. Con una versione troppo vecchia il server si ferma subito con un errore. Nei nomi dei pacchetti di Ubuntu, `jre` indica ciò che serve per *eseguire* i programmi, `jdk` ciò che serve anche per *crearli* e `headless` una versione senza grafica, adatta ai server.

## RAM e prestazioni

Il server divide il mondo in colonne di blocchi, dette **chunk**, e tiene in RAM quelle vicine ai giocatori. Più giocatori lontani fra loro significano più chunk e più RAM.

Il server aggiorna il mondo 20 volte al secondo. Ogni aggiornamento è un **tick** e deve finire entro 50 millisecondi. Se il server non ci riesce, il gioco rallenta per tutti: è il *lag del server*, diverso da quello dovuto alla connessione.

Assegnare a Java tutta la RAM della VM è un errore: anche il sistema operativo ne ha bisogno e il server potrebbe essere chiuso all'improvviso.

## Utente dedicato

Un server di gioco riceve dati da altre persone, quindi può essere attaccato. Se girasse come `root`, un difetto del programma darebbe a un estraneo il controllo dell'intera VM. Con un utente dedicato, il danno resta limitato ai file del gioco.

## Servizio di sistema

Se avviate il server dal terminale, si ferma quando chiudete la connessione. Trasformandolo in un **servizio** ci pensa `systemd`: lo avvia all'accensione, lo riavvia se si blocca e ne conserva i log.

## Whitelist, allowlist e operatori

- La **whitelist** (*allowlist* in Bedrock) è la lista degli invitati: chi non c'è resta fuori.
- Gli **operatori** possono usare i comandi di amministrazione. Devono essere pochi: ogni operatore in più è un rischio in più. È il principio del **minimo privilegio**: a ognuno solo i permessi che gli servono.

## EULA

L'EULA è il contratto che regola l'uso di un programma. Il server Java non parte finché non si dichiara di averlo accettato. Leggetelo davvero: dice, per esempio, che cosa si può fare con un server e che cosa no.

## Mettetevi alla prova

1. Perché è il server, e non il client, a decidere che cosa succede?
2. Perché un telefono non entra direttamente nel server Java?
3. Una VM ha 6 GB di RAM: perché non assegnarli tutti a Java?
4. Il gioco va a scatti per un solo giocatore. Il problema è probabilmente nel server o nella sua connessione?
