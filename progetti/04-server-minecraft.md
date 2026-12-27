# 4. Server Minecraft Java e Bedrock

[← Tutti i progetti](../README.md)

![Progetto 4: Server Minecraft Java e Bedrock](../assets/testate/04-server-minecraft.svg)

**Difficoltà:** intermedia · **Prerequisiti:** [progetto 1](01-homeserver-proxmox.md) · **Da leggere prima:** [Concetti: come funziona un server di gioco](../concetti/04-server-di-gioco.md)

## Che cosa realizzerete

Creerete due server Minecraft: uno per chi gioca da PC con la Java Edition e uno per chi gioca da telefono o tablet con la Bedrock Edition. Li configurerete, li proteggerete e li farete funzionare da soli.

Il gioco è la parte divertente, ma il lavoro è quello di un sistemista. Installare un servizio, limitarne i permessi, salvarne i dati e aggiornarlo senza perdere nulla sono passaggi identici per il server di un'azienda.

![Il PC usa il server Java, il telefono il server Bedrock](../assets/minecraft-server.svg)

## Cosa serve

- Il server Proxmox del [progetto 1](01-homeserver-proxmox.md).
- Una copia originale di Minecraft per ogni edizione da provare.
- Un telefono collegato alla stessa rete, per la parte Bedrock.

| | Java Edition | Bedrock Edition |
|---|---|---|
| Sistema della VM | Ubuntu Server | Ubuntu Server |
| Risorse per iniziare | 2 core, 6 GB di RAM, 30 GB di disco | 2 core, 2 GB di RAM, 20 GB di disco |
| Programma | `server.jar`, richiede Java 25 | eseguibile Linux, non richiede Java |
| Porta predefinita | 25565 TCP | 19132 (IPv4) e 19133 (IPv6), TCP e UDP |

> [!WARNING]
> Tenete i server nella rete del laboratorio. Aprirli a Internet li espone a chiunque: è una decisione da prendere ed eseguire solo con il tutor.

## Fase 1: il server Java

### Preparare la macchina

1. **Create una VM Ubuntu Server** con le risorse indicate e un IP statico. Durante l'installazione estendete `ubuntu-lv` a tutto il disco, come nel progetto 1: i mondi crescono man mano che si esplora.
2. **Installate Java** con il pacchetto `openjdk-25-jre-headless`. Le versioni 26.x di Minecraft richiedono Java 25. `headless` indica la variante senza grafica, sufficiente per un server. Controllate con `java -version`.
3. **Create un utente di sistema dedicato** e una cartella che gli appartenga. Il server riceve dati da altre persone: se avesse un difetto, l'attaccante si ritroverebbe con un utente che non può fare quasi nulla, invece che con `root`.

#### In pratica

Create la VM come nel [progetto 1](01-homeserver-proxmox.md#fase-4-la-prima-macchina-virtuale), con nome `mc-java`. Negli esempi ha indirizzo `192.168.1.31`. Collegatevi in SSH e scrivete:

```bash
sudo apt update
sudo apt install openjdk-25-jre-headless
java -version
```

L'ultimo comando deve mostrare una versione che inizia con 25. Ora l'utente dedicato:

```bash
sudo useradd --system --home-dir /opt/minecraft --create-home --shell /usr/sbin/nologin minecraft
```

`--system` crea un utente per un servizio, non per una persona. `--create-home` crea la cartella `/opt/minecraft` e gliela assegna. `nologin` impedisce di usarlo per accedere.

### Primo avvio

1. **Scaricate `server.jar` solo dal sito ufficiale.** Un file preso altrove potrebbe contenere altro oltre al gioco.
2. Avviatelo con l'utente dedicato. Crea alcuni file e **si ferma subito**: è previsto.
3. **Leggete l'EULA con il tutor.** Se la accettate, modificate il valore nel file `eula.txt`. È un contratto, non un fastidio da saltare.
4. Riavviatelo assegnando a Java **4 GB di RAM**, con l'opzione `-Xmx`. I 2 GB rimanenti servono al sistema operativo.
5. Osservate i messaggi: il server sta generando il mondo. Quando compare `Done`, è pronto.
6. Dal gioco aggiungete un server multiplayer usando l'IP della VM ed entrate.

#### In pratica

1. Sul vostro PC scaricate `server.jar` dalla [pagina ufficiale](https://www.minecraft.net/en-us/download/server).
2. Dalla cartella dei download inviatelo alla VM. `scp` copia i file attraverso SSH:

   ```bash
   scp server.jar mario@192.168.1.31:/tmp/
   ```

3. Sulla VM mettetelo al suo posto, assegnandolo all'utente `minecraft`:

   ```bash
   sudo install -o minecraft -g minecraft /tmp/server.jar /opt/minecraft/
   ```

4. Fate il primo avvio. `sudo -u minecraft` significa "esegui come utente minecraft":

   ```bash
   sudo -u minecraft sh -c 'cd /opt/minecraft && java -Xmx4G -jar server.jar nogui'
   ```

5. Il server si ferma e chiede di leggere l'EULA. Dopo averla letta e accettata con il tutor, aprite il file e cambiate `eula=false` in `eula=true`:

   ```bash
   sudo -u minecraft nano /opt/minecraft/eula.txt
   ```

6. Ripetete il comando del punto 4 e aspettate la riga con `Done`.
7. Nel gioco: **Multigiocatore → Aggiungi server**, indirizzo `192.168.1.31`. Non serve la porta, perché è quella predefinita.
8. Per fermare il server scrivete `stop` nel suo terminale e premete Invio.

> **Se non va:**
> - *Il server si chiude parlando di versione della classe:* Java è troppo vecchio.
> - *Il gioco dice che la versione non corrisponde:* client e server devono avere la stessa versione. Il launcher permette di sceglierla.
> - *Il server non si trova:* provate `ping`, poi controllate firewall e porta.

## Fase 2: personalizzare il server

Quasi tutto si decide in `server.properties`, un file di testo in cui ogni riga ha la forma *nome=valore*. Il server lo legge all'avvio, quindi **dopo ogni modifica va riavviato**.

1. **Esplorate il file** e scoprite a che cosa servono almeno dieci voci.
2. Modificate descrizione, difficoltà, modalità e numero massimo di giocatori. Cambiate una cosa alla volta, per capirne l'effetto.
3. **Provate a variare `view-distance`**, la distanza a cui il server invia il mondo. È tra le voci che pesano di più sulle prestazioni.
4. **Lasciate attivo `online-mode`.** Il server verifica che ogni giocatore sia davvero chi dice di essere. Disattivandolo, chiunque potrebbe entrare con il nome di un altro.
5. **Attivate la whitelist** e aggiungete i compagni: chi non è nella lista resta fuori.
6. **Nominate un solo operatore.** Provate dalla console alcuni comandi di amministrazione: messaggio a tutti, cambio dell'ora, espulsione di un giocatore.

### In pratica

A server fermo, aprite il file:

```bash
sudo -u minecraft nano /opt/minecraft/server.properties
```

Cercate queste voci (**Ctrl+W**) e modificatele. Lasciate le altre come sono:

```properties
motd=Il server del PCTO
difficulty=normal
gamemode=survival
max-players=10
view-distance=8
white-list=true
online-mode=true
```

Riavviate il server con il comando della fase 1. Il terminale ora è la **console**: scrivete questi comandi uno alla volta, con i nomi veri dei giocatori:

```text
whitelist add NomeGiocatore
op NomeGiocatore
say Benvenuti sul server!
time set day
kick NomeGiocatore Prova di espulsione
```

Nella console i comandi si scrivono senza `/`, che invece serve nella chat del gioco. Alla fine scrivete `stop`.

## Fase 3: gestirlo come un professionista

Finora il server vive nel vostro terminale: se lo chiudete, il gioco si ferma per tutti.

### Servizio automatico

1. **Create un servizio `systemd`** che indichi il programma da avviare, la cartella di lavoro e l'utente dedicato.
2. **Curate lo spegnimento.** Il server tiene in RAM le ultime modifiche e le scrive su disco quando si chiude. Un'interruzione brutale può far perdere dei progressi. Verificate nel log che, fermando il servizio, il mondo venga salvato.
3. Attivatelo all'accensione, riavviate la VM e controllate che il server torni da solo.

#### In pratica

Un servizio non ha un terminale, quindi non potreste più scrivere `stop` o `whitelist add`. Risolviamo con due file: il **servizio** e un **socket**, una specie di buca delle lettere in cui infilare i comandi.

**1. La buca delle lettere:** `sudo nano /etc/systemd/system/minecraft.socket`

```ini
[Unit]
Description=Console del server Minecraft

[Socket]
ListenFIFO=/run/minecraft.stdin
SocketUser=minecraft
SocketMode=0660
RemoveOnStop=true
Service=minecraft.service
```

**2. Il servizio:** `sudo nano /etc/systemd/system/minecraft.service`

```ini
[Unit]
Description=Server Minecraft Java
Wants=network-online.target
After=network-online.target

[Service]
User=minecraft
WorkingDirectory=/opt/minecraft
ExecStart=/usr/bin/java -Xms2G -Xmx4G -jar server.jar nogui
# La console: ciò che si scrive in questo file arriva al server
Sockets=minecraft.socket
StandardInput=socket
StandardOutput=journal
# Spegnimento ordinato: invia "stop" e aspetta che il mondo sia salvato
ExecStop=/bin/sh -c 'echo stop > /run/minecraft.stdin; while kill -0 $MAINPID 2>/dev/null; do sleep 1; done'
TimeoutStopSec=90
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

- `-Xms2G` è la memoria assegnata all'avvio, `-Xmx4G` quella massima.
- `StandardInput=socket` collega la console alla buca delle lettere.
- `ExecStop` scrive `stop` e aspetta che il server si chiuda da solo, dopo aver salvato. `TimeoutStopSec` gli concede al massimo 90 secondi.

**3. Avviatelo**, dopo aver fermato quello lanciato a mano:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now minecraft
sudo systemctl status minecraft
```

**4. Leggete la console** e uscite con Ctrl+C, senza fermare il server:

```bash
journalctl -u minecraft -f
```

**5. Inviate un comando:**

```bash
echo "say Ciao dalla console" | sudo tee /run/minecraft.stdin
```

Fatelo solo con il server acceso: scrivere nella buca quando è spento lo fa partire.

**6. Provate lo spegnimento** e cercate nel log il salvataggio dei mondi (`Saving`):

```bash
sudo systemctl stop minecraft
journalctl -u minecraft -n 20
sudo systemctl start minecraft
```

### Firewall

1. Autorizzate **prima SSH**, poi la porta 25565 TCP.
2. Attivate `ufw`. Tutto il resto resta chiuso: meno porte aperte, meno possibilità di attacco.
3. Verificate di poter ancora entrare via SSH **aprendo una seconda finestra** prima di chiudere la prima.

#### In pratica

```bash
sudo ufw allow OpenSSH
sudo ufw allow 25565/tcp
sudo ufw enable
sudo ufw status
```

### Backup

1. **Fermate il server** e copiate la cartella del mondo. Copiandola mentre il gioco scrive, potreste ottenere un insieme di file non coerenti tra loro.
2. Conservate la copia fuori dalla VM.
3. **Provate il ripristino:** costruite qualcosa, rimettete il backup e controllate che la costruzione sia sparita. Solo così sapete che funziona.

#### In pratica

**Creare la copia.** `tar` riunisce la cartella `world` in un unico file compresso e `$(date +%F)` aggiunge la data al nome:

```bash
sudo systemctl stop minecraft
sudo tar -czf ~/mondo-$(date +%F).tar.gz -C /opt/minecraft world
sudo systemctl start minecraft
ls -lh ~
```

**Portarla sul vostro PC.** Dal PC, con il nome esatto del file:

```bash
scp mario@192.168.1.31:mondo-2026-12-26.tar.gz .
```

**Ripristinarla.** Il mondo attuale viene rinominato, non cancellato: se il backup non funziona potete tornare indietro.

```bash
sudo systemctl stop minecraft
sudo mv /opt/minecraft/world /opt/minecraft/world-vecchio
sudo tar -xzf ~/mondo-2026-12-26.tar.gz -C /opt/minecraft
sudo systemctl start minecraft
```

### Prestazioni

1. In Proxmox osservate i grafici di CPU e RAM con un giocatore fermo.
2. Fate correre più giocatori in direzioni opposte: il server deve generare zone nuove per ognuno.
3. Annotate i valori e spiegate la differenza.

## Fase 4: il server Bedrock

Bedrock è scritto in un linguaggio diverso, C++, e non usa Java. I principi sono gli stessi: osservate che cosa cambia e che cosa no.

1. **Create una seconda VM Ubuntu Server** e un utente dedicato. Ubuntu è l'unica distribuzione Linux supportata ufficialmente da questo server.
2. **Scaricate l'archivio per Ubuntu** dal sito ufficiale ed estraetelo con `unzip` nella cartella del server.
3. **Leggete le istruzioni incluse**, poi avviate `bedrock_server`. Il programma ha bisogno di alcune librerie che si trovano nella sua stessa cartella e Linux non le cerca lì da solo. Glielo si indica con la variabile d'ambiente `LD_LIBRARY_PATH`.
4. **Aprite `server.properties`**: il nome è uguale a quello del server Java, ma alcune voci sono diverse. Confrontateli.
5. **Attivate l'allowlist** e aggiungete i *gamertag*, cioè i nomi Xbox dei compagni.
6. **Aprite nel firewall le porte 19132 e 19133**, sia TCP sia UDP, come indica la documentazione ufficiale. Ricordate di autorizzare prima SSH.
7. **Dal telefono**, collegato alla stessa rete, aprite la sezione dei server e aggiungetene uno con IP e porta.
8. Create il servizio automatico e provate backup e ripristino.

![TCP conferma ogni dato, UDP no](../assets/tcp-udp.svg)

### In pratica

Negli esempi la VM si chiama `mc-bedrock` e ha indirizzo `192.168.1.32`.

**1. Scaricate l'archivio** dalla [pagina ufficiale](https://www.minecraft.net/en-us/download/server/bedrock), scegliendo la versione per Ubuntu. Dovrete accettare le condizioni: leggetele con il tutor. Inviatelo poi alla VM con il nome esatto del file:

```bash
scp bedrock-server-VERSIONE.zip mario@192.168.1.32:/tmp/bedrock.zip
```

**2. Sulla VM preparate l'utente ed estraete l'archivio:**

```bash
sudo apt update
sudo apt install unzip
sudo useradd --system --home-dir /opt/bedrock --create-home --shell /usr/sbin/nologin bedrock
sudo -u bedrock unzip /tmp/bedrock.zip -d /opt/bedrock
```

**3. Fate un primo avvio a mano.** `LD_LIBRARY_PATH=.` dice a Linux di cercare le librerie anche nella cartella attuale, indicata dal punto:

```bash
sudo -u bedrock sh -c 'cd /opt/bedrock && LD_LIBRARY_PATH=. ./bedrock_server'
```

Quando compare `Server started`, scrivete `stop`.

**4. Modificate** `sudo -u bedrock nano /opt/bedrock/server.properties`:

```properties
server-name=Il server del PCTO
gamemode=survival
difficulty=normal
max-players=10
allow-list=true
online-mode=true
```

**5. Aprite il firewall.** Senza indicare il protocollo, `ufw` apre sia TCP sia UDP:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 19132
sudo ufw allow 19133
sudo ufw enable
```

**6. Create il servizio** come per Java. Il socket, `/etc/systemd/system/bedrock.socket`:

```ini
[Unit]
Description=Console del server Bedrock

[Socket]
ListenFIFO=/run/bedrock.stdin
SocketUser=bedrock
SocketMode=0660
RemoveOnStop=true
Service=bedrock.service
```

e il servizio, `/etc/systemd/system/bedrock.service`:

```ini
[Unit]
Description=Server Minecraft Bedrock
Wants=network-online.target
After=network-online.target

[Service]
User=bedrock
WorkingDirectory=/opt/bedrock
Environment=LD_LIBRARY_PATH=/opt/bedrock
ExecStart=/opt/bedrock/bedrock_server
# La console: ciò che si scrive in questo file arriva al server
Sockets=bedrock.socket
StandardInput=socket
StandardOutput=journal
# Spegnimento ordinato: invia "stop" e aspetta che il mondo sia salvato
ExecStop=/bin/sh -c 'echo stop > /run/bedrock.stdin; while kill -0 $MAINPID 2>/dev/null; do sleep 1; done'
TimeoutStopSec=90
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bedrock
```

**7. Aggiungete i compagni** all'allowlist. Le virgolette servono se il gamertag contiene spazi:

```bash
echo 'allowlist add "Nome Gamertag"' | sudo tee /run/bedrock.stdin
```

**8. Dal telefono:** **Gioca → Server → Aggiungi server**, con indirizzo `192.168.1.32` e porta `19132`.

Per il backup usate gli stessi comandi di Java, sostituendo `minecraft` con `bedrock` e `world` con `worlds`.

> **Se non va:** se il telefono non trova il server, controllate che usi il Wi-Fi e non la rete mobile. Molte reti Wi-Fi per ospiti impediscono ai dispositivi di vedersi fra loro: in quel caso chiedete al tutor.

## Fase 5: aggiornare senza perdere nulla

Quando esce una nuova versione, i giocatori aggiornati non riescono più a entrare. Aggiornare è necessario, ma un mondo aperto con la versione nuova **di solito non si può più riportare alla vecchia**.

1. Avvisate i giocatori e fermate il server.
2. **Fate un backup del mondo e uno snapshot della VM.** Sono la vostra via di ritorno.
3. Sostituite il programma. Con Bedrock fate attenzione: l'archivio nuovo contiene anche `server.properties`, allowlist e permessi predefiniti, che cancellerebbero i vostri. Conservateli insieme ai mondi.
4. Riavviate, leggete i log ed entrate a controllare.
5. Se qualcosa non va, tornate indietro e cercate la causa con calma.

### In pratica

**Java.** Dopo backup e snapshot, inviate il nuovo `server.jar` in `/tmp` con `scp`, poi:

```bash
sudo systemctl stop minecraft
sudo install -o minecraft -g minecraft /tmp/server.jar /opt/minecraft/
sudo systemctl start minecraft
journalctl -u minecraft -f
```

**Bedrock.** L'opzione `-o` sovrascrive i file, `-x` esclude quelli con le vostre impostazioni:

```bash
sudo systemctl stop bedrock
sudo -u bedrock unzip -o /tmp/bedrock.zip -d /opt/bedrock -x server.properties allowlist.json permissions.json
sudo systemctl start bedrock
journalctl -u bedrock -f
```

## Verifica finale

- [ ] Un PC entra nel server Java e un telefono nel server Bedrock.
- [ ] Chi non è nella lista viene rifiutato.
- [ ] I server ripartono da soli dopo un riavvio della VM.
- [ ] Un backup è stato ripristinato con successo.
- [ ] Nessun server gira come `root`.
- [ ] Sapete spiegare perché servono due server.

## Per andare oltre

- **Un solo mondo per tutti:** [Geyser](https://geysermc.org) fa da traduttore e permette ai giocatori Bedrock di entrare in un server Java.
- **Backup automatici:** programmateli con un timer, eliminando le copie più vecchie.
- **Stato sul telefono:** fatevi dire dal [bot Telegram](02-bot-telegram.md) se il server è acceso.
- **Mod:** create un server Fabric e installate la [mod del progetto 5](05-mod-minecraft.md).

## Documentazione

- [Server Java: download ufficiale](https://www.minecraft.net/en-us/download/server)
- [Server Bedrock: download ufficiale](https://www.minecraft.net/en-us/download/server/bedrock)
- [Server Bedrock: guida Microsoft](https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/getting-started)
- [Voci di `server.properties` (Java)](https://minecraft.wiki/w/Server.properties)
- [Voci di `server.properties` (Bedrock)](https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/server-properties)
- [EULA di Minecraft](https://www.minecraft.net/en-us/eula)
- [Firewall in Ubuntu Server](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
