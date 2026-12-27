# 1. HomeServer con Proxmox VE

[← Tutti i progetti](../README.md)

![Progetto 1: HomeServer con Proxmox VE](../assets/testate/01-homeserver-proxmox.svg)

**Difficoltà:** base · **Prerequisiti:** nessuno · **Da leggere prima:** [Concetti: server, reti e Linux](../concetti/01-server-reti-linux.md)

## Che cosa realizzerete

Prenderete un normale PC e lo trasformerete in un server capace di ospitare tanti computer virtuali. Alla fine avrete creato una macchina virtuale e un container con Ubuntu Server, li amministrerete a distanza e saprete rimediare a un errore grave.

È così che lavorano i data center: pochi server fisici molto potenti, divisi in tante macchine virtuali. Qui lo farete in piccolo, con gli stessi principi. Su questo server si appoggiano anche altri progetti del workshop.

![Schema: dentro il server Proxmox, VM e container sono collegati al bridge vmbr0](../assets/proxmox-schema.svg)

Gli indirizzi dello schema sono un esempio: il tutor vi dirà quali usare nel vostro laboratorio.

## Cosa serve

- **Un PC a 64 bit da usare come server**, con virtualizzazione hardware (Intel VT-x o AMD-V). Proxmox si accontenta di 2 GB di RAM, ma ogni VM ne richiede altra: 16 GB sono comodi.
- **Un disco che può essere cancellato completamente**, meglio se SSD.
- **Una chiavetta USB**, anche questa da cancellare.
- **Un cavo di rete**: un server deve avere una connessione stabile, quindi niente Wi-Fi.
- **Un secondo PC**, da cui amministrerete il server.
- **Tre indirizzi IP liberi**, da chiedere al tutor: per il server, la VM e il container.

## Fase 1: preparare l'installazione

Un PC senza sistema operativo non sa fare quasi nulla. Per installarne uno serve un supporto da cui avviarsi: noi useremo una chiavetta che contiene il programma di installazione di Proxmox.

1. **Disegnate lo schema della rete.** Segnate router, server e PC con i loro indirizzi IP. Sembra tempo perso, ma quando qualcosa non comunicherà sarà il primo foglio che guarderete.
2. **Scaricate la ISO di Proxmox VE** dal sito ufficiale. Una ISO è un unico file che contiene l'intero disco di installazione.
3. **Verificate il checksum SHA256.** È una specie di impronta digitale del file. Calcolatela sul vostro PC e confrontatela con quella pubblicata sul sito: se sono uguali, il file è completo e nessuno lo ha modificato.
4. **Scrivete la ISO sulla chiavetta** con balenaEtcher, oppure con Rufus in modalità DD. Copiare semplicemente il file non basta: questi programmi rendono la chiavetta *avviabile*.
5. **Entrate nel BIOS/UEFI del server.** È il piccolo programma che parte prima del sistema operativo. Ci si entra premendo un tasto all'accensione, spesso Canc, F2 o F12.
6. **Attivate la virtualizzazione**, che può chiamarsi VT-x, AMD-V o SVM. Permette al processore di eseguire le macchine virtuali in modo efficiente. Poi impostate l'avvio da USB.

### In pratica

1. Aprite la [pagina di download](https://www.proxmox.com/en/downloads), scegliete *Proxmox Virtual Environment* e scaricate l'ultima *ISO Installer*. Copiate anche il codice SHA256 indicato accanto.
2. Aprite un terminale nella cartella dei download e calcolate l'impronta, mettendo il nome del vostro file:

   | Sistema | Comando |
   |---|---|
   | Windows (PowerShell) | `Get-FileHash .\proxmox-ve.iso` |
   | macOS | `shasum -a 256 proxmox-ve.iso` |
   | Linux | `sha256sum proxmox-ve.iso` |

3. Confrontate il risultato con il codice del sito: maiuscole e minuscole non contano, tutto il resto deve coincidere.
4. In balenaEtcher premete *Flash from file* e scegliete la ISO, poi *Select target* e scegliete la chiavetta, infine *Flash!*. Controllate la dimensione dell'unità selezionata: deve essere quella della chiavetta.
5. Inserite la chiavetta nel server, accendetelo e premete subito, più volte, il tasto del BIOS.

> **Se non va:** se il PC ignora la chiavetta, controllate l'ordine di avvio nel BIOS, provate un'altra porta USB e infine riscrivete la chiavetta.

## Fase 2: installare Proxmox

Proxmox non è un programma da aggiungere a Windows: **è esso stesso il sistema operativo** e prende il posto di ciò che c'era.

1. Avviate il PC dalla chiavetta e scegliete l'installazione grafica.
2. **Scegliete il disco di destinazione.** Tutto il suo contenuto verrà cancellato.

> [!CAUTION]
> Dopo la conferma i dati del disco non si recuperano. Fate controllare la scelta al tutor prima di proseguire.

3. **Impostate paese, fuso orario e tastiera.** La tastiera è importante: se è sbagliata, i simboli della password potrebbero non essere quelli che credete di digitare.
4. **Scegliete la password di `root`**, l'amministratore del server. Deve essere lunga e diversa da quelle che già usate. Conservatela in un gestore di password.
5. **Configurate la rete:**
   - *nome del server (FQDN)*: un nome completo, per esempio `pve.lab.test`;
   - *indirizzo IP*: quello assegnato dal tutor, con la sua maschera, per esempio `192.168.1.10/24`;
   - *gateway*: l'indirizzo del router, l'uscita verso Internet;
   - *DNS*: il server che traduce i nomi in indirizzi, spesso ancora il router.
6. Rileggete il riepilogo, avviate l'installazione e alla fine togliete la chiavetta.

Al riavvio lo schermo mostra solo un testo con un indirizzo. È giusto così: da ora in poi si lavora dall'altro PC e monitor e tastiera si possono scollegare.

## Fase 3: il primo accesso

Proxmox si amministra da una pagina web. Il server ospita un piccolo sito e voi lo usate dal browser.

1. Dal secondo PC aprite `https://` seguito dall'IP del server e da `:8006`. Il numero è la **porta** su cui risponde il pannello.
2. **Il browser mostra un avviso di sicurezza.** Non è un guasto: il server ha creato da solo il proprio certificato e il browser non può verificarlo. Proseguite, perché sapete che il server è il vostro. Su un sito sconosciuto lo stesso avviso va preso sul serio. Lo approfondirete nel [progetto 3](03-web-server-reverse-proxy.md).
3. **Accedete** come `root`, scegliendo *Linux PAM* come realm: significa "usa gli utenti del sistema Linux".
4. **Sistemate i repository.** Sono gli archivi da cui arrivano gli aggiornamenti. All'inizio è attivo quello *enterprise*, riservato a chi ha un abbonamento. Selezionate il nodo, aprite la sezione dei repository tra gli aggiornamenti, disattivate le voci *enterprise* e aggiungete *No-Subscription*, gratuita e adatta a un laboratorio.
5. **Installate gli aggiornamenti.** Correggono errori e falle di sicurezza. Se è stato aggiornato il kernel, riavviate.
6. **Esplorate l'interfaccia.** A sinistra c'è l'albero con server, VM e archivi, al centro i dettagli. Trovate CPU, RAM, dischi e, nella sezione di rete, il bridge `vmbr0`.

Negli archivi ne vedrete di solito due: `local` conserva file come ISO e backup, `local-lvm` conserva i dischi delle VM.

### In pratica

1. Aprite `https://192.168.1.10:8006`, con l'IP del vostro server. Nell'avviso del browser scegliete *Avanzate* e poi *Procedi*.
2. Entrate con utente `root`, la password scelta e realm *Linux PAM standard authentication*. Un messaggio dice che non avete un abbonamento: premete *OK*.
3. A sinistra selezionate il nodo (`pve`), poi **Updates → Repositories**.
4. Selezionate una riga che contiene `enterprise` e premete **Disable**. Ripetete per tutte quelle che lo contengono, compresa quella di Ceph.
5. Premete **Add**, scegliete **No-Subscription** e confermate.
6. Tornate su **Updates**, premete **Refresh** e aspettate che compaia `TASK OK`. Poi premete **Upgrade**: si apre una finestra in cui confermare con `y`.
7. Se serve, premete **Reboot** in alto a destra e rientrate dopo un paio di minuti.

> **Se non va:** se la pagina non si apre, provate `ping` verso il server. Se non risponde, il problema è nella rete: cavo, IP o maschera. Se risponde, controllate di aver scritto `https` e la porta 8006.

## Fase 4: la prima macchina virtuale

Ora create un computer dentro il computer. Sceglierete i suoi componenti come se lo steste assemblando.

### Creare la VM

1. **Scaricate la ISO di Ubuntu Server LTS** e caricatela nello storage `local`. Useremo la versione 26.04.
2. Avviate la creazione guidata della VM e date un nome che ne spieghi l'uso, per esempio `ubuntu-vm`.
3. **Scegliete le risorse:** 2 core, 2 GB di RAM e 20 GB di disco. Conviene partire con poco: si può aggiungere in seguito, mentre ridurre un disco è difficile.
4. **Scegliete VirtIO per disco e rete.** Di norma l'hypervisor imita componenti reali, con un certo spreco. Con VirtIO la VM sa di essere virtuale e comunica con l'hypervisor in modo più diretto e veloce.
5. **Collegate la rete a `vmbr0`**, lo switch virtuale che porta alla rete del laboratorio.
6. **Attivate QEMU Guest Agent.** È un piccolo aiutante dentro la VM: comunica a Proxmox l'indirizzo IP e permette spegnimenti e backup più ordinati.

#### In pratica

1. Selezionate lo storage **local (pve) → ISO Images → Upload** e caricate la ISO di Ubuntu Server.
2. Premete **Create VM** in alto a destra e compilate le schede:

   | Scheda | Che cosa impostare |
   |---|---|
   | General | *Name*: `ubuntu-vm` |
   | OS | la ISO di Ubuntu appena caricata |
   | System | spuntate *Qemu Agent*, il resto resta com'è |
   | Disks | *Bus*: SCSI, *Storage*: `local-lvm`, *Disk size*: 20 |
   | CPU | *Cores*: 2 |
   | Memory | 2048 (sono MiB, cioè 2 GB) |
   | Network | *Bridge*: `vmbr0`, *Model*: VirtIO |
   | Confirm | rileggete e premete *Finish* |

3. La VM compare a sinistra con un numero, il suo **ID**. Il primo di solito è 100.

### Installare Ubuntu Server

1. Avviate la VM e aprite la sua console, cioè il suo monitor virtuale. L'installazione si usa con frecce, Tab, Spazio e Invio.
2. **Impostate la rete a mano** con l'IP assegnato alla VM. Come per il server, un indirizzo fisso permette di ritrovarla sempre.
3. **Controllate lo spazio su disco.** Nel riepilogo cercate `ubuntu-lv`, la parte destinata al sistema. Ubuntu spesso non le assegna tutto lo spazio disponibile: modificatene la dimensione portandola al massimo.
4. Create il vostro utente. Ubuntu non fa accedere direttamente come `root`: userete `sudo` quando serve.
5. **Selezionate l'installazione del server OpenSSH.** Senza, potreste usare la VM solo dalla console.
6. Al termine riavviate. Se richiesto, rimuovete la ISO dal lettore virtuale.

#### In pratica

1. Selezionate la VM, premete **Start** e poi **Console**. Scegliete *Try or Install Ubuntu Server*.
2. Scegliete lingua e tastiera, poi il tipo di installazione *Ubuntu Server*.
3. Nella schermata di rete selezionate la scheda, poi **Edit IPv4 → Manual** e compilate con i vostri dati:

   | Campo | Esempio |
   |---|---|
   | Subnet | `192.168.1.0/24` |
   | Address | `192.168.1.11` |
   | Gateway | `192.168.1.1` |
   | Name servers | `192.168.1.1` |

   *Subnet* indica l'intera rete, quindi termina con 0. *Address* è l'indirizzo della sola VM.
4. Lasciate vuoto il proxy e confermate l'archivio dei pacchetti proposto.
5. Per il disco scegliete *Use an entire disk*. Nel riepilogo selezionate `ubuntu-lv`, poi **Edit**, e in *Size* scrivete il valore massimo indicato.
6. Inserite nome, nome del server (`ubuntu-vm`), utente e password.
7. Spuntate **Install OpenSSH server** con la barra spaziatrice. Non selezionate altri programmi e proseguite.
8. Alla fine scegliete *Reboot Now*. Se chiede di rimuovere il disco di installazione, premete Invio.

### Primo utilizzo

1. **Dal vostro PC collegatevi via SSH**, scrivendo nel terminale `ssh utente@indirizzo` con i vostri dati. Alla prima connessione vi viene chiesto di confermare l'impronta del server: serve a riconoscerlo le volte successive.
2. Aggiornate il sistema con `sudo apt update` e poi `sudo apt upgrade`. Il primo rinnova l'elenco, il secondo installa.
3. Installate il pacchetto `qemu-guest-agent`, l'altra metà dell'opzione attivata prima.
4. **Spegnete del tutto la VM e riaccendetela.** Un semplice riavvio dall'interno non basta, perché Proxmox deve collegare il nuovo componente. Ora nel riepilogo compare l'indirizzo IP.

#### In pratica

Dal vostro PC, con l'utente creato durante l'installazione:

```bash
ssh mario@192.168.1.11
```

Rispondete `yes` alla domanda sull'impronta e scrivete la password. Il testo a inizio riga ora mostra il nome della VM: i comandi vengono eseguiti lì.

```bash
sudo apt update
sudo apt upgrade
sudo apt install qemu-guest-agent
sudo poweroff
```

Riaccendete la VM da Proxmox con **Start**. Dopo un minuto, in **Summary**, alla voce *IPs* compare l'indirizzo.

## Fase 5: il primo container

Un container offre un sistema Ubuntu senza simulare un intero computer. Creandone uno noterete subito la differenza.

1. **Scaricate un template** di Ubuntu 26.04 dalla sezione dei template CT dello storage `local`. È un sistema già pronto: non c'è un'installazione da seguire.
2. Create un container con 1 core, 512 MB di RAM e 8 GB di disco.
3. **Lasciatelo non privilegiato** (*unprivileged*). In questo modo l'utente `root` del container non ha alcun potere sul server vero, anche se qualcuno riuscisse a uscire dal container.
4. Assegnategli il terzo indirizzo IP, collegandolo a `vmbr0`.
5. Avviatelo, aprite la console e aggiornate il sistema come avete fatto con la VM.
6. **Confrontate VM e container** compilando questa tabella:

| | VM | Container |
|---|---|---|
| Tempo di avvio | | |
| RAM usata appena acceso | | |
| Spazio occupato su disco | | |
| Kernel (comando `uname -r`) | | |

Guardate bene l'ultima riga: il container mostra il kernel di **Proxmox**, non uno di Ubuntu. È la prova che lo sta condividendo.

![Confronto a strati tra macchine virtuali e container](../assets/vm-container.svg)

### In pratica

1. Selezionate **local (pve) → CT Templates → Templates**, cercate `ubuntu-26.04` e premete **Download**.
2. Premete **Create CT** in alto a destra:

   | Scheda | Che cosa impostare |
   |---|---|
   | General | *Hostname*: `ubuntu-ct`, una password, *Unprivileged container* spuntato |
   | Template | quello appena scaricato |
   | Disks | 8 GiB |
   | CPU | 1 core |
   | Memory | 512 MiB |
   | Network | *Bridge*: `vmbr0`, *IPv4*: Static, `192.168.1.12/24`, *Gateway*: `192.168.1.1` |
   | DNS | lasciate i valori dell'host |

3. Avviatelo, aprite la **Console** ed entrate come `root` con la password scelta. Se lo schermo è nero, premete Invio.
4. Aggiornate il sistema. Qui siete già `root`, quindi `sudo` non serve:

   ```bash
   apt update
   apt upgrade
   ```

5. Raccogliete i dati per la tabella, eseguendo gli stessi comandi nella VM e nel container:

   ```bash
   uname -r    # versione del kernel
   free -h     # memoria usata
   df -h /     # spazio occupato
   ```

## Fase 6: rompere e riparare

Un buon sistemista non è chi non sbaglia mai, ma chi sa tornare indietro. Qui sbaglierete apposta, in un ambiente sicuro.

![Lo snapshot sta sullo stesso disco, il backup su un altro](../assets/snapshot-backup.svg)

### Snapshot

1. Create uno snapshot della VM e dategli un nome chiaro, per esempio `prima-del-danno`.
2. **Fate un danno volontario**, cancellando un programma di sistema. Controllate due volte di essere nella VM e non nel server Proxmox.
3. Verificate che qualcosa non funzioni più, poi tornate allo snapshot.
4. Controllate che tutto sia come prima. Tutto ciò che è stato fatto dopo lo snapshot è sparito: tenetelo presente quando lo userete davvero.

#### In pratica

1. Selezionate la VM, poi **Snapshots → Take Snapshot**, e scrivete il nome `prima-del-danno`.
2. Collegatevi alla VM in SSH e controllate dove siete. Deve rispondere `ubuntu-vm`, **non** `pve`:

   ```bash
   hostname
   ```

3. Ora il danno: cancellate il programma che elenca i file.

   ```bash
   sudo rm /usr/bin/ls
   ls
   ```

   Il sistema risponde che il comando non esiste più.
4. In Proxmox selezionate lo snapshot e premete **Rollback**. Se poi la VM risulta spenta, riavviatela.
5. Ricollegatevi e provate di nuovo `ls`: è tornato.

### Backup

1. Eseguite il backup del container. Proxmox crea un unico file con tutto il contenuto.
2. **Ripristinatelo con un ID diverso**, ottenendo una copia. Spegnete l'originale prima di avviarla: hanno lo stesso indirizzo IP e andrebbero in conflitto.
3. Controllate che la copia funzioni. **Un backup mai ripristinato è solo una speranza**: non sapete se funziona.
4. Guardate dove è stato salvato il file. Se sta sullo stesso disco, che cosa succederebbe con un guasto? In un'azienda andrebbe copiato altrove.

#### In pratica

1. Selezionate il container, poi **Backup → Backup now**. Scegliete lo storage `local` e la modalità *Snapshot*, quindi avviate. Alla fine deve comparire `TASK OK`.
2. Spegnete il container originale con **Shutdown**.
3. Andate in **local (pve) → Backups**, selezionate il file e premete **Restore**.
4. In *CT* scrivete un ID libero, per esempio 201, e scegliete lo storage `local-lvm`.
5. Avviate la copia ed entrate per controllare che ci sia tutto.
6. Finita la prova, spegnete la copia ed eliminatela con **More → Remove**. Leggete bene l'ID prima di confermare: l'eliminazione è definitiva.

## Verifica finale

- [ ] L'interfaccia web è raggiungibile dal secondo PC.
- [ ] Vi collegate alla VM via SSH.
- [ ] VM e container navigano in Internet e si raggiungono con `ping`.
- [ ] Avete ripristinato uno snapshot e un backup.
- [ ] Schema di rete e tabella di confronto sono completi.
- [ ] Sapete spiegare a un compagno quando usare una VM e quando un container.

## Per andare oltre

- **Un utente per ogni persona:** create un utente con permessi limitati invece di usare sempre `root`.
- **Accesso più sicuro:** attivate l'autenticazione a due fattori.
- **Backup automatici:** programmateli ogni notte, decidendo quante copie conservare.
- **Clonazione:** trasformate la VM in un template e createne altre già pronte.

## Documentazione

- [Download di Proxmox VE](https://www.proxmox.com/en/downloads)
- [Documentazione di Proxmox VE](https://pve.proxmox.com/pve-docs/)
- [Repository dei pacchetti](https://pve.proxmox.com/wiki/Package_Repositories)
- [QEMU Guest Agent](https://pve.proxmox.com/wiki/Qemu-guest-agent)
- [Container Linux in Proxmox](https://pve.proxmox.com/wiki/Linux_Container)
- [Download di Ubuntu Server](https://ubuntu.com/download/server)
- [Installazione di Ubuntu Server](https://documentation.ubuntu.com/server/tutorial/basic-installation/)
- [Il terminale per principianti](https://ubuntu.com/tutorials/command-line-for-beginners)
