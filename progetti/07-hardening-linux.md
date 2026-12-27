# 7. Hardening di un server Linux

[← Tutti i progetti](../README.md)

![Progetto 7: Hardening di un server Linux](../assets/testate/07-hardening.svg)

**Difficoltà:** intermedia · **Prerequisiti:** [progetto 1](01-homeserver-proxmox.md) · **Da leggere prima:** [Concetti: proteggere un server Linux](../concetti/07-hardening-linux.md)

## Che cosa realizzerete

Prenderete un server appena installato e lo renderete più difficile da attaccare. Prima ne misurerete i punti deboli, poi li correggerete uno alla volta e alla fine ripeterete le stesse misure. Il risultato non è solo un server più sicuro, ma un **confronto prima e dopo** che lo dimostra.

![Aggiornamenti, firewall, chiavi SSH e Fail2ban sono strati successivi di protezione](../assets/hardening-strati.svg)

## Cosa serve

- **Una VM nuova con Ubuntu Server** e OpenSSH, creata come nel [progetto 1](01-homeserver-proxmox.md#fase-4-la-prima-macchina-virtuale). Negli esempi si chiama `sicuro`, ha indirizzo `192.168.1.41` e utente `mario`.
- **La console di Proxmox a portata di mano.** Se sbagliate una regola potreste chiudervi fuori da SSH: la console funziona sempre.
- **Il vostro PC** con `nmap`, un programma che controlla le porte dall'esterno. Si scarica da [nmap.org](https://nmap.org/download.html) oppure, su Ubuntu, con `sudo apt install nmap`.

> [!WARNING]
> Controllate **solo la vostra VM**. Usare `nmap` o provare accessi su sistemi altrui senza autorizzazione può essere un reato. Chiedete al tutor prima di usare `nmap` in una rete scolastica o aziendale.

**Fate subito uno snapshot** della VM, con nome `prima-hardening`.

## Fase 1: la fotografia iniziale

Un medico misura la pressione prima di dare una medicina. Qui raccogliete le informazioni di partenza e le salvate in due file.

Per rendere il controllo più interessante accenderete anche un **servizio dimenticato**: un piccolo sito di prova lasciato acceso da qualcuno. Capita spesso davvero.

### In pratica

**1. Accendete il servizio dimenticato.** Collegatevi alla VM in SSH e lasciate aperta questa finestra:

```bash
mkdir prova-web
python3 -m http.server 8080 --directory prova-web
```

**2. Fotografate la situazione dall'interno.** In una seconda finestra collegata alla VM:

```bash
sudo ss -lntup | tee prima-porte.txt
sudo sshd -T | sort > prima-ssh.txt
grep -E '^(passwordauthentication|permitrootlogin|x11forwarding|maxauthtries)' prima-ssh.txt
```

- `ss` elenca le porte in ascolto e il programma che le usa.
- `tee` mostra il risultato e intanto lo salva.
- `sshd -T` mostra le impostazioni di SSH davvero in uso, non solo quelle scritte in un file.

Nell'elenco delle porte `0.0.0.0` o `*` significa "raggiungibile dalla rete", mentre `127.0.0.1` e gli altri indirizzi `127.` significano "solo da questa macchina".

**3. Guardate dall'esterno.** Dal vostro PC:

```bash
nmap 192.168.1.41
```

Troverete aperte la 22 (SSH) e la 8080 (il servizio dimenticato).

**4. Compilate la prima colonna** di questa tabella. La seconda la riempirete alla fine:

| Controllo | Prima | Dopo |
|---|---|---|
| Porte aperte viste da `nmap` | | |
| SSH accetta le password? | | |
| `root` può entrare con SSH? | | |
| Tentativi di accesso permessi per connessione | | |
| Che cosa succede dopo molti errori? | | |
| Aggiornamenti in attesa | | |

## Fase 2: gli aggiornamenti

Molti attacchi sfruttano falle già corrette, su server che nessuno ha aggiornato. È la protezione più semplice e tra le più efficaci.

Ubuntu installa da solo gli aggiornamenti di sicurezza con `unattended-upgrades`. Non fidatevi però: controllate.

### In pratica

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

Il secondo comando elenca gli aggiornamenti in attesa: il numero va nella tabella. Ora verificate quelli automatici:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl list-timers apt-daily-upgrade.timer
```

Le due righe del file devono finire con `"1"`, cioè attivo. Il timer mostra il prossimo controllo. Se il file non esiste:

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

Alcuni aggiornamenti, come quelli del kernel, valgono solo dopo un riavvio. Se esiste il file `/var/run/reboot-required`, riavviate la VM e riaccendete il servizio di prova.

## Fase 3: entrare con una chiave

![La chiave privata resta sul PC, quella pubblica viene copiata sul server](../assets/chiavi-ssh.svg)

1. **Create una coppia di chiavi sul vostro PC**, non sul server.
2. **Copiate quella pubblica** sulla VM.
3. **Provate ad accedere.** Le password funzionano ancora: le toglierete solo quando la chiave funziona di sicuro.

### In pratica

**1. Sul vostro PC** (in Windows usate PowerShell):

```bash
ssh-keygen -t ed25519
```

Premete Invio per accettare la posizione proposta. **Se dice che il file esiste già, rispondete `n`**: avete già una chiave e sovrascrivendola perdereste gli accessi che la usano. Poi scegliete una passphrase.

Nella cartella `.ssh` ci sono ora due file: `id_ed25519` è la chiave **privata**, `id_ed25519.pub` quella **pubblica**.

**2. Copiate la chiave pubblica.** Su Linux e macOS:

```bash
ssh-copy-id mario@192.168.1.41
```

Su Windows questo comando non c'è. In PowerShell:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh mario@192.168.1.41 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Crea la cartella sul server, aggiunge la chiave all'elenco di quelle autorizzate e ne limita i permessi: se il file fosse modificabile da altri, SSH lo ignorerebbe.

**3. Provate:**

```bash
ssh mario@192.168.1.41
```

Ora viene chiesta la **passphrase della chiave** e non più la password dell'utente. Leggete bene la domanda: se nomina `id_ed25519` è la passphrase.

## Fase 4: chiudere la porta alle password

> [!CAUTION]
> Proseguite solo se l'accesso con la chiave funziona. **Tenete aperta una sessione SSH** finché non avete verificato di poter entrare da una nuova finestra.

1. Create un file di configurazione separato. Quello principale resta intatto e per tornare indietro basta cancellare il vostro.
2. **Il nome conta.** SSH legge i file in ordine alfabetico e per ogni impostazione tiene **il primo valore che trova**. Ubuntu può averne già creato uno, `50-cloud-init.conf`, che permette le password: il vostro deve venire prima, quindi inizia con `10`.
3. Controllate la sintassi prima di applicare.

### In pratica

Sulla VM:

```bash
ls /etc/ssh/sshd_config.d
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

Scrivete:

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
X11Forwarding no
MaxAuthTries 3
```

| Impostazione | Effetto |
|---|---|
| `PasswordAuthentication no` | niente accesso con password |
| `KbdInteractiveAuthentication no` | chiude un'altra strada da cui si può chiedere la password |
| `PermitRootLogin no` | `root` non entra da SSH: si usa il proprio utente e poi `sudo` |
| `X11Forwarding no` | disattiva le finestre grafiche a distanza, inutili su un server |
| `MaxAuthTries 3` | al massimo tre tentativi per connessione |

Controllate e applicate:

```bash
sudo sshd -t
sudo systemctl reload ssh
sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'
```

Se `sshd -t` non scrive nulla, la sintassi è corretta. Il terzo comando deve mostrare due volte `no`.

**Da una nuova finestra del PC** provate i due casi:

```bash
ssh mario@192.168.1.41
ssh -o PubkeyAuthentication=no mario@192.168.1.41
```

Il primo entra. Il secondo rinuncia apposta alla chiave e riceve `Permission denied (publickey)`: la password non viene nemmeno chiesta.

> **Se non va:** se siete rimasti fuori, aprite la console di Proxmox, cancellate `10-hardening.conf` con `sudo rm`, ricaricate SSH e ricominciate.

## Fase 5: il firewall

Il servizio dimenticato è ancora raggiungibile da tutti. La cosa giusta sarebbe spegnerlo, e lo farete. Prima però guardate come il firewall protegge **anche da ciò che non sapete di avere acceso**.

### In pratica

Sulla VM. L'ordine è importante: **prima SSH, poi l'attivazione**:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

Aprite una nuova finestra e verificate di poter ancora entrare. Poi, dal PC:

```bash
nmap -Pn -p 22,8080 192.168.1.41
```

La 22 è `open`, la 8080 è passata a `filtered`: il programma è ancora acceso, ma il firewall non lascia arrivare nessuno.

Ora spegnetelo davvero, con **Ctrl+C** nella finestra in cui gira, e cancellate la cartella vuota con `rmdir prova-web`. Il firewall è una rete di sicurezza, non una scusa per lasciare accesi servizi inutili.

## Fase 6: Fail2ban

Restano i programmi che bussano all'infinito. Fail2ban li riconosce dai log e li blocca per un po'.

### In pratica

**1. Installate e configurate:**

```bash
sudo apt install fail2ban
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 3

[sshd]
enabled = true
```

Si legge così: chi sbaglia **3** volte in **10 minuti** resta fuori per **10 minuti**. Una *jail* ("prigione") è l'insieme delle regole per un servizio. Si usa `jail.local` perché `jail.conf` può essere sostituito dagli aggiornamenti.

```bash
sudo fail2ban-client -t
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

**2. Fatevi bloccare.** Verrà bloccato **il vostro PC**, e anche le sessioni SSH già aperte smetteranno di rispondere. Aprite quindi prima la **console di Proxmox** ed entrate da lì.

Dal PC provate quattro volte con un utente che non esiste, aspettando un paio di secondi tra un tentativo e l'altro:

```bash
ssh intruso@192.168.1.41
```

I primi tre rispondono `Permission denied`, poi arriva `Connection refused`: non vi viene più data nemmeno la possibilità di provare.

**3. Osservate e liberatevi.** Dalla console di Proxmox, con l'IP del vostro PC al posto di `192.168.1.20`:

```bash
sudo fail2ban-client status sshd
sudo journalctl -u ssh -n 20
sudo fail2ban-client set sshd unbanip 192.168.1.20
```

Il primo mostra il vostro indirizzo tra quelli bloccati, il secondo le tracce lasciate (`Invalid user intruso`), il terzo vi riammette.

> **Se non va:** se venite respinti ma l'elenco dei bloccati è vuoto, aspettate un minuto. Le versioni recenti di OpenSSH hanno una protezione propria, che rallenta chi sbaglia spesso.

## Fase 7: la fotografia finale

Ripetete **gli stessi controlli** della fase 1. Se cambiate il modo di misurare, il confronto non vale.

### In pratica

Sulla VM:

```bash
sudo ss -lntup | tee dopo-porte.txt
sudo sshd -T | sort > dopo-ssh.txt
diff prima-ssh.txt dopo-ssh.txt
```

`diff` mostra solo le differenze: `<` è il valore di prima, `>` quello di adesso.

Dal PC:

```bash
nmap -Pn 192.168.1.41
```

Il controllo può essere più lento di prima, perché le porte filtrate non rispondono. Deve restare aperta solo la 22.

Completate la tabella e aggiungete due righe di commento: quale modifica ha contato di più? Che cosa resta da proteggere?

Infine **riavviate la VM** e verificate che tutto sia ancora attivo:

```bash
sudo ufw status
sudo fail2ban-client status sshd
```

Una protezione che sparisce al riavvio non è una protezione.

## Verifica finale

- [ ] Entrate con la chiave, mentre la password viene rifiutata.
- [ ] `root` non può accedere via SSH.
- [ ] Dall'esterno è aperta solo la porta 22.
- [ ] Fail2ban vi ha bloccati e sapete come sbloccarvi.
- [ ] Gli aggiornamenti automatici sono attivi.
- [ ] Dopo il riavvio le protezioni funzionano ancora.
- [ ] La tabella prima e dopo è completa.
- [ ] Sapete spiegare a che cosa serve ogni strato.

## Per andare oltre

- **Lynis:** installate `lynis`, eseguite `sudo lynis audit system` e scegliete tre suggerimenti. Prima di applicarli cercate di capirli.
- **Una jail per Nginx:** proteggete il proxy del [progetto 3](03-web-server-reverse-proxy.md) da chi insiste.
- **SSH solo da un indirizzo:** permettete la porta 22 soltanto dal PC di chi amministra.
- **Automatizzare:** scrivete uno script che ripeta i controlli della fotografia e salvi il risultato con la data.

## Documentazione

- [Ubuntu Server: OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu Server: firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Ubuntu Server: aggiornamenti automatici](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [Manuale di sshd_config](https://man.openbsd.org/sshd_config)
- [Fail2ban](https://github.com/fail2ban/fail2ban/wiki)
- [Nmap: guida di riferimento](https://nmap.org/book/man.html)
