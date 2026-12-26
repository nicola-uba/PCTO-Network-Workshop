# Concetti: server, reti e Linux

[← Tutti i progetti](../README.md) · Serve per: [HomeServer con Proxmox VE](../progetti/01-homeserver-proxmox.md)

Non serve imparare tutto a memoria. Leggete una volta dall'inizio alla fine, poi tornate qui quando nella guida incontrate una parola che non ricordate.

## Che cos'è un server

Un server è un computer che **offre un servizio ad altri computer**. Chi usa il servizio si chiama *client*. Quando aprite un sito, il vostro telefono è il client e il computer che invia la pagina è il server.

Un server non è per forza una macchina speciale: anche un vecchio PC può farlo. Cambia il modo in cui si usa. Resta sempre acceso, spesso non ha monitor né tastiera e si amministra a distanza.

## Hypervisor

Un server moderno è quasi sempre più potente di quanto serva a un solo programma. L'**hypervisor** è il software che permette di dividerlo in più computer virtuali indipendenti, assegnando a ognuno una parte di CPU, RAM e disco.

È come dividere un grande edificio in appartamenti: la struttura è una sola, ma ognuno ha la propria porta e non entra in casa degli altri.

Proxmox VE è un sistema operativo pensato per questo scopo. Usa l'hypervisor KVM e si controlla da una pagina web.

## Macchine virtuali e container

![Confronto a strati tra macchine virtuali e container](../assets/vm-container.svg)

Il **kernel** è il cuore di un sistema operativo: è la parte che parla con l'hardware e distribuisce le risorse ai programmi.

- Una **macchina virtuale (VM)** simula un computer completo. Ha il suo kernel e può usare un sistema operativo qualsiasi, anche Windows. È molto isolata, ma occupa più risorse.
- Un **container (LXC)** contiene i programmi e i file di un sistema Linux, ma usa il kernel del server. Parte in pochi istanti e consuma poco. Può però contenere solo Linux ed è meno isolato.

In pratica: container per servizi piccoli, VM quando serve più isolamento o un sistema operativo diverso.

## Indirizzo IP

L'indirizzo IP identifica un dispositivo nella rete, come il numero civico identifica una casa. Un esempio è `192.168.1.10`. Due dispositivi della stessa rete non possono avere lo stesso indirizzo, altrimenti i dati non saprebbero dove andare.

- Un indirizzo **dinamico** viene assegnato dal router attraverso il servizio **DHCP** e può cambiare.
- Un indirizzo **statico** viene scelto da noi e resta fisso. Per un server serve questo: se cambiasse, i client non lo troverebbero più.

### Indirizzi privati

Alcuni indirizzi sono **privati**: valgono solo dentro la rete locale e non si possono raggiungere direttamente da Internet. Per questo la rete di casa vostra e quella di un amico possono usare gli stessi numeri. Sono divisi in tre gruppi:

| Da | A | Forma breve | Dove si trovano spesso |
|---|---|---|---|
| `10.0.0.0` | `10.255.255.255` | `10.0.0.0/8` | grandi reti, come quelle aziendali |
| `172.16.0.0` | `172.31.255.255` | `172.16.0.0/12` | reti aziendali e reti virtuali, per esempio quelle di Docker |
| `192.168.0.0` | `192.168.255.255` | `192.168.0.0/16` | reti di casa e piccoli uffici |

Attenzione al secondo gruppo: `172.20.0.5` è privato, `172.40.0.5` no, perché il secondo numero deve essere compreso tra 16 e 31. Il numero dopo la barra è la maschera di rete, spiegata più avanti.

### 127.0.0.1: il computer stesso

`127.0.0.1` è un indirizzo speciale: indica **il computer che state usando**. Si chiama *loopback* e ha anche un nome, `localhost`. I dati inviati lì non escono mai sulla rete: è come spedire una lettera a sé stessi.

È riservato a questo scopo tutto il gruppo `127.0.0.0/8`, cioè gli indirizzi da `127.0.0.0` a `127.255.255.255`, ma in pratica si usa quasi sempre `127.0.0.1`.

Serve soprattutto in due casi:

- **provare un servizio** sullo stesso computer su cui gira, senza coinvolgere la rete;
- **proteggere un servizio**: se un programma ascolta solo su `127.0.0.1`, gli altri computer non possono collegarsi. Si fa spesso con i database.

Attenzione: ogni macchina ha il proprio `127.0.0.1`. Se lo scrivete nel browser del vostro PC raggiungete il PC, non il server. Se lo usate dentro una VM, raggiungete la VM.

## Maschera di rete

La maschera dice quale parte dell'indirizzo indica la rete e quale il singolo dispositivo. Si può scrivere `255.255.255.0` oppure `/24`: significano la stessa cosa.

Con `192.168.1.10/24` i primi tre numeri indicano la rete, l'ultimo il dispositivo. Quindi `192.168.1.20` è un vicino, raggiungibile direttamente, mentre `192.168.2.20` sta in un'altra rete.

## Gateway

![Il router ha un IP pubblico verso Internet e uno privato verso la rete locale](../assets/rete-locale.svg)

Il gateway è l'uscita della rete. Quando un dispositivo deve raggiungere un indirizzo che non è tra i suoi vicini, consegna i dati al gateway, che li inoltra. Di solito è il router. Se il gateway è sbagliato si raggiungono i computer vicini, ma non Internet.

### L'indirizzo pubblico

In una normale rete di casa il router è l'unico dispositivo che ha **due indirizzi**:

- uno **privato**, verso la rete locale, per esempio `192.168.1.1`;
- uno **pubblico**, verso Internet, assegnato dal fornitore della connessione.

PC, telefoni e server hanno solo indirizzi privati, che su Internet non valgono. Quando uno di loro visita un sito, il router mette il proprio indirizzo pubblico al posto di quello privato, si annota chi ha fatto la richiesta e, quando arriva la risposta, la consegna al dispositivo giusto. Questa sostituzione si chiama **NAT** (*Network Address Translation*).

È come il centralino di un'azienda: da fuori si vede un solo numero, all'interno ognuno ha il proprio.

Due conseguenze:

- i siti vedono lo stesso indirizzo per tutti i dispositivi della casa;
- da Internet non si può raggiungere direttamente un vostro server. Bisogna dire al router a quale dispositivo consegnare le richieste in arrivo su una certa porta: è il **port forwarding**.

> [!NOTE]
> Ci sono delle eccezioni. Alcuni fornitori danno anche al router un indirizzo non pubblico e condividono quello pubblico tra più clienti (*CGNAT*). Con **IPv6**, la versione più recente degli indirizzi IP, ogni dispositivo può averne uno pubblico.

## DNS

![Il browser chiede l'indirizzo al DNS e poi contatta il server](../assets/dns.svg)

Le persone ricordano i nomi, i computer usano i numeri. Il DNS è la **rubrica di Internet**: riceve un nome, come `www.esempio.it`, e risponde con l'indirizzo IP.

Se un sito si apre usando l'IP ma non usando il nome, il problema è quasi sempre il DNS.

## Porte

![Un server con tre porte che portano a servizi diversi](../assets/porte.svg)

Un solo server può offrire molti servizi. Se l'indirizzo IP è l'edificio, la **porta** è il numero dell'interno: dice a quale programma consegnare i dati. È un numero tra 1 e 65535 e si scrive dopo i due punti: `192.168.1.10:8006`.

Il **firewall** è il portiere: decide quali porte si possono raggiungere e da chi.

## Bridge di rete

Uno **switch** è l'apparecchio con tante prese che collega fra loro i dispositivi via cavo. Un bridge è uno switch **virtuale**, fatto di software.

In Proxmox il bridge `vmbr0` collega VM e container alla scheda di rete del server. Grazie a lui ogni VM appare nella rete come un computer vero, con il proprio IP.

![VM e container collegati al bridge vmbr0](../assets/proxmox-schema.svg)

## Linux e Ubuntu Server

Linux è il sistema operativo più usato sui server. Ne esistono molte versioni, dette **distribuzioni**. Noi usiamo **Ubuntu Server LTS**: LTS significa *Long Term Support*, cioè una versione che riceve aggiornamenti di sicurezza per anni.

Ubuntu Server non ha finestre né mouse. Un'interfaccia grafica consumerebbe risorse e aggiungerebbe programmi da aggiornare, senza essere utile a un server. Si usa il **terminale**: si scrive un comando, si preme Invio e si legge la risposta.

### Primi comandi

| Comando | A cosa serve |
|---|---|
| `pwd` | mostra in quale cartella vi trovate |
| `ls` | elenca i file della cartella |
| `cd nome` | entra in una cartella; `cd ..` torna indietro |
| `cat file` | mostra il contenuto di un file |
| `nano file` | apre un file per modificarlo |
| `man comando` | apre il manuale di un comando |
| `ip a` | mostra gli indirizzi IP |
| `ping indirizzo` | verifica se un dispositivo risponde |

Tre trucchi: il tasto **Tab** completa i nomi, la **freccia in su** richiama i comandi precedenti, **Ctrl+C** interrompe un comando.

### Root e sudo

**root** è l'amministratore: può fare tutto, anche cancellare l'intero sistema, senza richieste di conferma. Per questo si lavora con un utente normale e si scrive `sudo` davanti ai soli comandi che richiedono più permessi. Quando chiede la password, sullo schermo non appare nulla mentre la digitate: è normale.

### Pacchetti e apt

Su Linux i programmi si installano da un archivio controllato, il **repository**, sotto forma di **pacchetti**. In Ubuntu se ne occupa `apt`:

- `sudo apt update` aggiorna l'elenco dei programmi disponibili, ma non installa nulla;
- `sudo apt upgrade` installa le versioni nuove di ciò che avete già;
- `sudo apt install nome` installa un programma.

### Servizi

Un **servizio** è un programma che lavora in sottofondo, senza che nessuno abbia fatto l'accesso. In Ubuntu li gestisce `systemd`, attraverso il comando `systemctl`: può avviarli, fermarli, mostrarne lo stato e farli partire all'accensione.

### Permessi

Ogni file ha un proprietario e delle regole su chi può leggerlo, modificarlo o eseguirlo. Servono a limitare i danni: se un programma viene violato, può toccare solo i file a cui il suo utente ha accesso. Per questo ogni servizio dovrebbe avere un utente dedicato.

### Log

I log sono il diario del sistema: i programmi vi annotano che cosa fanno e quali errori incontrano. Quando qualcosa non funziona, **la prima cosa da fare è leggere i log**. Quelli dei servizi si consultano con `journalctl`.

### SSH

SSH permette di usare il terminale di un computer da un altro, attraverso una connessione cifrata. È il modo normale di amministrare un server: si scrive `ssh utente@indirizzo` dal proprio PC e da lì in poi i comandi vengono eseguiti sul server.

## Snapshot e backup

![Lo snapshot sta sullo stesso disco, il backup su un altro](../assets/snapshot-backup.svg)

- Uno **snapshot** è una fotografia dello stato di una VM. Si crea in un attimo ed è perfetto prima di una modifica rischiosa.
- Un **backup** è una copia completa e indipendente. Va conservata su un altro disco o in un altro luogo.

Lo snapshot resta legato al disco originale: se il disco si guasta, spariscono entrambi. Per questo **non sostituisce un backup**.

## Mettetevi alla prova

1. Perché un server ha bisogno di un IP statico?
2. Un PC raggiunge i computer vicini ma non Internet. Che cosa controllate?
3. Dovete far girare Windows su Proxmox: VM o container? Perché?
4. Che differenza c'è tra `apt update` e `apt upgrade`?
5. Quali di questi indirizzi sono privati: `10.4.0.1`, `172.32.0.1`, `192.168.5.9`?
6. Un sito gira su una VM. Perché aprendo `http://127.0.0.1` dal vostro PC non lo vedete?
7. PC e telefono sono collegati allo stesso router. Un sito vede due indirizzi diversi o uno solo? Perché?
