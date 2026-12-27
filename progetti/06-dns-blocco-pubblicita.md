# 6. DNS con blocco della pubblicità

[← Tutti i progetti](../README.md)

![Progetto 6: DNS con blocco della pubblicità](../assets/testate/06-dns.svg)

**Difficoltà:** base · **Prerequisiti:** [progetto 1](01-homeserver-proxmox.md) · **Da leggere prima:** [Concetti: DNS e blocco della pubblicità](../concetti/06-dns-filtro.md)

## Che cosa realizzerete

Un server DNS vostro, che traduce i nomi in indirizzi e si rifiuta di farlo per i domini pubblicitari. Vedrete in diretta le domande che un dispositivo fa mentre navigate: di solito sono molte più di quante si immagini.

![Il DNS del laboratorio risponde alle richieste normali e blocca quelle verso domini pubblicitari](../assets/dns-filtro.svg)

## Pi-hole o AdGuard Home?

Sono i due programmi gratuiti più conosciuti e fanno quasi la stessa cosa.

| | AdGuard Home | Pi-hole |
|---|---|---|
| Installazione | un solo programma, configurazione dal browser | uno script che fa alcune domande |
| Pannello web | sì, anche in italiano | sì, in inglese |
| DNS cifrato verso l'esterno | già incluso | richiede un programma in più |

Qui usiamo **AdGuard Home**, perché ha meno pezzi da configurare. I concetti valgono per entrambi: rifare il progetto con Pi-hole è un ottimo esercizio.

## Cosa serve

- **Una VM con Ubuntu Server**, creata come nel [progetto 1](01-homeserver-proxmox.md#fase-4-la-prima-macchina-virtuale). Bastano 1 core, 1 GB di RAM e 10 GB di disco. Negli esempi si chiama `dns` e ha indirizzo `192.168.1.40`.
- **Un IP statico**: se il DNS cambia indirizzo, nessuno lo trova più.
- **Un PC** su cui fare le prove.

> [!IMPORTANT]
> Provate **solo sul vostro PC**. Non cambiate il DNS del router della scuola o dell'azienda: un errore toglierebbe Internet a tutti. Chi gestisce il DNS vede i siti cercati, quindi usatelo con dispositivi vostri o di persone che lo sanno e sono d'accordo.

## Fase 1: guardare come funziona ora

Prima di cambiare qualcosa, osservate la situazione di partenza. Interrogherete il DNS a mano, facendo ciò che il browser fa di nascosto.

### In pratica

Sul vostro PC, nel terminale (il comando esiste su Windows, macOS e Linux):

```bash
nslookup example.com
nslookup doubleclick.net
```

`Server` è il DNS che ha risposto, `Address` sotto il nome è l'indirizzo trovato. `doubleclick.net` è un dominio usato per la pubblicità: per ora riceve una risposta normale. **Annotate i risultati**, li confronterete alla fine.

## Fase 2: installare AdGuard Home

### Scaricare e verificare

Non si installa con `apt`: si scarica dal sito del progetto. Quando un programma arriva da fuori conviene controllarne l'impronta, come avete fatto con la ISO di Proxmox.

#### In pratica

Collegatevi alla VM in SSH. Aggiornate il sistema, poi scaricate il programma e l'elenco delle impronte:

```bash
sudo apt update
sudo apt upgrade
sudo apt install curl
curl -sSLO https://github.com/AdguardTeam/AdGuardHome/releases/latest/download/AdGuardHome_linux_amd64.tar.gz
curl -sSLO https://github.com/AdguardTeam/AdGuardHome/releases/latest/download/checksums.txt
sha256sum --check --ignore-missing checksums.txt
```

L'ultima riga deve finire con `OK`. Se compare `FAILED`, cancellate il file e scaricatelo di nuovo. Poi estraete il programma e spostatelo in `/opt`, la cartella per i programmi aggiunti a mano:

```bash
tar -xzf AdGuardHome_linux_amd64.tar.gz
sudo mv AdGuardHome /opt/
```

### Liberare la porta 53

I DNS rispondono sulla **porta 53**. In Ubuntu è già occupata da `systemd-resolved`, un piccolo DNS interno. Due programmi non possono usare la stessa porta sullo stesso indirizzo, quindi bisogna chiedergli di lasciarla libera.

#### In pratica

Guardate chi la sta usando:

```bash
sudo ss -lntup | grep ':53 '
```

Compare `systemd-resolve`. Create un file di configurazione:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo nano /etc/systemd/resolved.conf.d/adguardhome.conf
```

Scrivete:

```ini
[Resolve]
DNS=127.0.0.1
DNSStubListener=no
```

La prima impostazione dice alla VM di usare sé stessa come DNS, la seconda libera la porta. Applicate:

```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
sudo ss -lntup | grep ':53 '
```

L'ultimo comando ora non mostra nulla: la porta è libera. Finché AdGuard Home non è configurato la VM potrebbe non risolvere i nomi. È normale, e per questo avete scaricato tutto prima.

### Avviarlo come servizio

#### In pratica

```bash
cd /opt/AdGuardHome
sudo ./AdGuardHome -s install
systemctl status AdGuardHome
```

Deve comparire `active (running)`. Da ora parte da solo a ogni accensione.

## Fase 3: la configurazione guidata

1. Dal vostro PC aprite `http://192.168.1.40:3000`.
2. Scegliete la lingua e premete **Esegui**.
3. **Create nome utente e password** del pannello. Chi entra qui può leggere le ricerche e deviare i siti: usate una password lunga e unica. Leggete con il tutor l'informativa e le condizioni prima di accettarle.
4. Per l'**interfaccia web** lasciate *Tutte le interfacce* e la porta **80**.
5. Per il **server DNS** lasciate *Tutte le interfacce* e la porta **53**.
6. Proseguite fino alla fine. Il pannello ora risponde su `http://192.168.1.40`, senza `:3000`.

> **Se non va:** se la porta 53 risulta occupata, ripetete il controllo con `ss`. Se la pagina non si apre, guardate i log con `sudo journalctl -u AdGuardHome -n 30`.

### Chiudere le porte che non servono

Il servizio deve rispondere alla rete del laboratorio e a nessun altro. Un DNS aperto a tutta Internet può essere sfruttato per attaccare altri.

#### In pratica

Sostituite `192.168.1.0/24` con la vostra rete. **SSH va autorizzato per primo**:

```bash
sudo ufw allow OpenSSH
sudo ufw allow from 192.168.1.0/24 to any port 53
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw enable
sudo ufw status
```

> [!WARNING]
> Non inoltrate mai la porta 53 dal router verso questa VM.

## Fase 4: la prova sul vostro PC

### Una domanda alla volta

Con `nslookup` si può indicare **a quale DNS** fare la domanda. È il modo più sicuro per provare: il PC continua a usare quello di prima.

#### In pratica

```bash
nslookup example.com 192.168.1.40
nslookup doubleclick.net 192.168.1.40
```

| Nome | Risposta attesa |
|---|---|
| `example.com` | un indirizzo vero |
| `doubleclick.net` | `0.0.0.0`, cioè bloccato |

Confrontate con la fase 1: stessa domanda, risposta diversa.

### Usarlo davvero

Se le prove funzionano, dite al PC di usare il nuovo DNS. **Scrivete da qualche parte l'impostazione attuale**, per poterla ripristinare.

#### In pratica

| Sistema | Dove si trova |
|---|---|
| Windows 11 | *Impostazioni → Rete e Internet*, proprietà della connessione, *Assegnazione server DNS → Modifica → Manuale* |
| macOS | *Impostazioni di Sistema → Rete*, la connessione, *Dettagli → DNS* |
| Ubuntu Desktop | *Impostazioni → Rete*, la connessione, scheda *IPv4* |

Inserite solo `192.168.1.40`. Non aggiungete un secondo DNS: il PC potrebbe usarlo quando vuole, saltando il filtro.

Chiudete e riaprite il browser, visitate un sito di notizie, poi guardate il pannello di AdGuard Home.

> **Se non va:** se la pubblicità compare ancora, il browser può avere un DNS proprio: cercate *DNS sicuro* o *DNS su HTTPS* nelle sue impostazioni. Può anche dipendere da una copia conservata o da un DNS assegnato in IPv6.

## Fase 5: osservare e regolare

1. **Guardate il Registro richieste.** Aprite una sola pagina e contate quante domande compaiono, quante sono bloccate e verso quali domini.
2. **Provocate un falso positivo.** Bloccate un sito innocuo, verificate che non si apra e poi sbloccatelo: è ciò che farete quando qualcuno dirà "non mi funziona più un sito".
3. **Create un nome di laboratorio.** Il vostro DNS può rispondere anche per nomi inventati. Se avete fatto il [progetto 3](03-web-server-reverse-proxy.md), non serve più modificare il file `hosts` su ogni PC.
4. **Riducete i dati conservati.** Tenete il registro solo per il tempo necessario.

### In pratica

**Regole personalizzate.** In *Filtri → Regole personalizzate* scrivete e salvate:

```text
||example.org^
@@||doubleclick.net^
```

- `||example.org^` blocca il dominio e tutti i suoi sottodomini.
- `@@` all'inizio significa **eccezione**: quel dominio passa anche se è in una lista.

Controllate con `nslookup` che le risposte si siano invertite: `example.org` dà `0.0.0.0` e `doubleclick.net` un indirizzo vero. Poi cancellate le due righe.

**Nomi del laboratorio.** In *Filtri → Riscrittura DNS* aggiungete il dominio `sito1.lab.test` con risposta `192.168.1.25`, l'indirizzo del proxy. Verificate:

```bash
nslookup sito1.lab.test 192.168.1.40
```

**Conservazione dei dati.** In *Impostazioni → Generali* cercate *Rotazione dei registri* e scegliete un periodo breve, per esempio 24 ore. Potete anche attivare *Anonimizzare gli indirizzi IP dei client*. Alla fine del progetto cancellate il registro.

**Altre liste.** In *Filtri → Liste blocchi* se ne possono aggiungere altre. Aggiungetene **una alla volta**: più liste non significa sempre meglio, perché aumentano i falsi positivi.

## Fase 6: che cosa succede se si ferma

Avete costruito un servizio da cui dipende la navigazione. Provate a spegnerlo apposta.

### In pratica

Sulla VM:

```bash
sudo systemctl stop AdGuardHome
```

Dal vostro PC:

```bash
ping 1.1.1.1
ping example.com
```

Su Linux e macOS `ping` si ferma con **Ctrl+C**. Il primo comando di solito funziona, il secondo no: **la connessione c'è, manca solo chi traduce i nomi**. È una diagnosi che vi servirà spesso. Se il secondo riesce, il PC ha conservato la risposta in cache: provate un nome mai visitato.

Riaccendete il servizio:

```bash
sudo systemctl start AdGuardHome
```

Finito il progetto, **rimettete sul PC il DNS originale** prima di spegnere la VM.

## Verifica finale

- [ ] `nslookup` mostra risposte diverse dal vecchio e dal nuovo DNS.
- [ ] Un dominio pubblicitario riceve `0.0.0.0`.
- [ ] Sapete bloccare e sbloccare un dominio.
- [ ] Un nome `.lab.test` porta al server giusto.
- [ ] Dopo un riavvio della VM il servizio riparte da solo.
- [ ] Il registro conserva i dati per poco tempo.
- [ ] Sapete spiegare perché alcune pubblicità restano visibili.

## Per andare oltre

- **Pi-hole:** installatelo su un'altra VM e confrontate i due programmi.
- **Due DNS:** preparate un secondo server, così uno può fermarsi senza conseguenze.
- **Statistiche:** raccogliete i dati di un giorno, solo dai vostri dispositivi, e fate un grafico delle richieste bloccate.
- **Backup:** salvate `/opt/AdGuardHome/AdGuardHome.yaml`, che contiene tutta la configurazione, e ripristinatela su una VM nuova.

## Documentazione

- [AdGuard Home: primi passi](https://adguard-dns.io/kb/adguard-home/getting-started/)
- [AdGuard Home: domande frequenti, porta 53 compresa](https://adguard-dns.io/kb/adguard-home/faq/)
- [AdGuard: come si scrivono le regole](https://adguard-dns.io/kb/general/dns-filtering-syntax/)
- [Pi-hole: documentazione](https://docs.pi-hole.net/)
