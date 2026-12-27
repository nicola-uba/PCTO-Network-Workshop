# 3. Server web, HTTPS, reverse proxy e WAF

[← Tutti i progetti](../README.md)

![Progetto 3: Server web, HTTPS e WAF](../assets/testate/03-web-server.svg)

**Difficoltà:** intermedia · **Prerequisiti:** [progetto 1](01-homeserver-proxmox.md) · **Da leggere prima:** [Concetti: web, HTTPS e sicurezza](../concetti/03-web-https-sicurezza.md)

## Che cosa realizzerete

Metterete in linea due siti su due server diversi, raggiungibili attraverso un unico ingresso protetto. L'ingresso smisterà i visitatori, cifrerà le connessioni e respingerà gli attacchi più comuni.

Molti dei siti che usate ogni giorno sono organizzati così. Costruirete un pezzo alla volta: prima i siti, poi l'ingresso, poi la cifratura, infine la protezione.

![Il browser parla con il proxy, che smista ai siti interni](../assets/reverse-proxy.svg)

## Cosa serve

| Macchina | Tipo | Compito | Chi può raggiungerla |
|---|---|---|---|
| `proxy` | VM Ubuntu Server | riceve e smista le richieste | la rete del laboratorio |
| `web1` | container Ubuntu | ospita il primo sito | solo il proxy |
| `web2` | container Ubuntu | ospita il secondo sito | solo il proxy |

Create le tre macchine come nel [progetto 1](01-homeserver-proxmox.md), ognuna con il suo IP statico.

Per la fase su Let's Encrypt serve anche **un dominio reale** e l'aiuto del tutor. Se non lo avete saltatela: con il certificato autofirmato potete completare tutto il resto.

## Fase 1: i due siti

Partiamo dalla parte più semplice: due server web che mostrano una pagina ciascuno.

1. Su `web1` e `web2` installate il pacchetto `nginx`. Il servizio parte da solo: controllatene lo stato con `systemctl`.
2. Dal vostro PC aprite nel browser l'IP di `web1`. Vedrete la pagina di benvenuto di Nginx: il server funziona.
3. **Trovate il file di quella pagina.** Di solito sta in `/var/www/html`, la cartella da cui Nginx prende i contenuti.
4. **Sostituitela con una pagina vostra**, diversa sui due server per titolo e colore. Più avanti vi servirà per capire a colpo d'occhio quale dei due sta rispondendo.

### In pratica

Negli esempi useremo questi indirizzi. Sostituiteli sempre con i vostri:

| Macchina | Indirizzo |
|---|---|
| `proxy` | `192.168.1.25` |
| `web1` | `192.168.1.21` |
| `web2` | `192.168.1.22` |

Nella console di `web1`, come `root`:

```bash
apt update
apt install nginx
systemctl status nginx
```

Aprite `http://192.168.1.21` dal vostro PC: c'è la pagina di benvenuto. Ora sostituitela con `nano /var/www/html/index.html`:

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <title>Sito 1</title>
</head>
<body style="background: #cdeae0; font-family: sans-serif; text-align: center">
  <h1>Questo è il sito 1</h1>
  <p>Risponde il container web1.</p>
</body>
</html>
```

Ripetete su `web2`, cambiando testo e colore.

> **Se non va:** se la pagina non cambia, forse il browser mostra una copia conservata. Ricaricate con Ctrl+F5.

## Fase 2: il reverse proxy

Ora i visitatori devono conoscere due indirizzi IP. Con il proxy ne basterà uno: sarà lui a leggere il **nome** richiesto e a scegliere il server.

### Dare un nome ai siti

1. Scegliete due nomi, per esempio `sito1.lab.test` e `sito2.lab.test`. La terminazione `.test` è riservata alle prove, quindi non esisterà mai su Internet.
2. **Associate entrambi i nomi all'IP del proxy** nel file `hosts` del vostro PC. È una rubrica privata che il computer consulta prima del DNS. Si trova in `/etc/hosts` su Linux e macOS, in `C:\Windows\System32\drivers\etc\hosts` su Windows, e si modifica come amministratore.

#### In pratica

Aprite il file `hosts` del vostro PC. Su Linux e macOS:

```bash
sudo nano /etc/hosts
```

Su Windows cercate *Blocco note* nel menu Start, apritelo con *Esegui come amministratore* e da lì aprite il file. Aggiungete in fondo questa riga, con l'IP del **proxy**:

```text
192.168.1.25  sito1.lab.test sito2.lab.test
```

Controllate con `ping sito1.lab.test`: deve rispondere l'indirizzo del proxy.

### Configurare Nginx

1. Installate `nginx` anche sulla VM `proxy`. È lo stesso programma, ma qui farà un altro mestiere.
2. **Create un file di configurazione per ogni sito** in `/etc/nginx/sites-available`. In ognuno servono almeno:
   - `listen`: la porta su cui ascoltare;
   - `server_name`: il nome a cui questo blocco risponde;
   - `proxy_pass`: l'indirizzo del server interno a cui passare la richiesta.
3. **Attivate i siti** creando un collegamento in `sites-enabled`. Nginx legge solo quella cartella: così si può spegnere un sito senza cancellarne la configurazione.
4. **Passate ai siti le informazioni sul visitatore** con `proxy_set_header`: nome richiesto, IP di provenienza e protocollo. Altrimenti i server interni vedrebbero arrivare tutto dal proxy, senza sapere chi c'è dietro.
5. **Controllate la configurazione** con `sudo nginx -t`, poi ricaricate il servizio. Prendetela come abitudine: un errore di battitura può fermare tutti i siti.
6. Aprite i due nomi nel browser. L'indirizzo IP è lo stesso, ma i siti sono diversi.

#### In pratica

Collegatevi alla VM `proxy` e installate Nginx:

```bash
sudo apt update
sudo apt install nginx
sudo nano /etc/nginx/sites-available/sito1
```

Scrivete la configurazione del primo sito:

```nginx
server {
    listen 80;
    server_name sito1.lab.test;

    location / {
        proxy_pass http://192.168.1.21;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- `location /` significa "per qualsiasi pagina di questo sito".
- Le parole con `$` sono **variabili**: Nginx le sostituisce con i dati della richiesta. `$host` è il nome richiesto, `$remote_addr` l'IP del visitatore, `$scheme` vale `http` o `https`.

Per il secondo sito copiate il file, poi cambiate **nome** e **indirizzo** (`sito2.lab.test` e `192.168.1.22`):

```bash
sudo cp /etc/nginx/sites-available/sito1 /etc/nginx/sites-available/sito2
sudo nano /etc/nginx/sites-available/sito2
```

Attivate i due siti, togliete quello predefinito e controllate:

```bash
sudo ln -s /etc/nginx/sites-available/sito1 /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/sito2 /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
```

Se leggete `test is successful`, ricaricate:

```bash
sudo systemctl reload nginx
```

Aprite `http://sito1.lab.test` e `http://sito2.lab.test`.

### Chiudere le porte secondarie

I siti si possono ancora aprire scrivendo direttamente il loro IP, saltando il proxy e ogni protezione.

1. Su `web1` e `web2` configurate il firewall `ufw` in modo che la porta 80 accetti connessioni **solo dall'IP del proxy**.
2. **Se amministrate la macchina via SSH, autorizzate SSH prima di attivare il firewall**, altrimenti vi chiuderete fuori. In quel caso resta la console di Proxmox.
3. Provate ad aprire l'IP di `web1` dal vostro PC: non deve rispondere. Attraverso il proxy sì.

#### In pratica

Nella console di `web1` e di `web2`, con l'IP del proxy:

```bash
apt install ufw
ufw allow from 192.168.1.25 to any port 80 proto tcp
ufw enable
ufw status
```

Si legge quasi come una frase: "permetti da 192.168.1.25 verso la porta 80". Se usate SSH su queste macchine, date `ufw allow OpenSSH` **prima** di `ufw enable`.

Dal vostro PC `http://192.168.1.21` ora non risponde più, mentre `http://sito1.lab.test` funziona.

> **Se non va:** l'errore 502 significa che il proxy funziona ma non riceve risposta dal server interno. Controllate l'indirizzo in `proxy_pass`, il servizio su `web1` e il firewall. I dettagli sono in `/var/log/nginx/error.log`.

## Fase 3: il certificato autofirmato

Per ora tutto viaggia in chiaro: chiunque sia sulla rete può leggere. Aggiungiamo la cifratura usando un certificato creato da noi.

1. Sul proxy usate `openssl` per generare una **chiave privata** e un **certificato autofirmato**. Il certificato deve contenere entrambi i nomi nel campo *Subject Alternative Name* (SAN): è lì che i browser li cercano.
2. **Proteggete la chiave privata**: solo `root` deve poterla leggere. Chi la copia può spacciarsi per il vostro sito.
3. In entrambi i siti attivate l'ascolto sulla **porta 443** e indicate i percorsi di certificato e chiave.
4. **Reindirizzate HTTP verso HTTPS** con il codice 301. Molti scrivono l'indirizzo senza `https`: così finiscono comunque sulla versione protetta.
5. Controllate con `sudo nginx -t`, ricaricate e aprite i siti.

Il browser mostra un avviso. **È il comportamento corretto.** Aprite i dettagli del certificato e rispondete: chi lo ha emesso? Per quali nomi? Fino a quando vale?

![Differenza tra certificato autofirmato e certificato Let's Encrypt](../assets/certificati.svg)

La connessione è cifrata, ma nessuno di cui il browser si fidi garantisce che quel server sia davvero vostro. Su un sito sconosciuto lo stesso avviso potrebbe indicare che qualcuno sta intercettando la connessione.

### In pratica

Sulla VM `proxy` create chiave e certificato. Il simbolo `\` a fine riga indica che il comando continua:

```bash
sudo mkdir -p /etc/nginx/certificati
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/nginx/certificati/lab.key \
  -out /etc/nginx/certificati/lab.crt \
  -subj "/CN=sito1.lab.test" \
  -addext "subjectAltName=DNS:sito1.lab.test,DNS:sito2.lab.test"
sudo chmod 600 /etc/nginx/certificati/lab.key
```

| Opzione | Significato |
|---|---|
| `-x509` | crea subito un certificato autofirmato |
| `-newkey rsa:2048` | genera una chiave nuova di 2048 bit |
| `-nodes` | non protegge la chiave con una password, che Nginx chiederebbe a ogni avvio |
| `-days 365` | vale un anno |
| `-keyout`, `-out` | dove salvare chiave e certificato |
| `subjectAltName` | i nomi per cui è valido |

Riaprite `/etc/nginx/sites-available/sito1` e sostituite tutto il contenuto:

```nginx
# HTTP: rimanda tutti alla versione protetta
server {
    listen 80;
    server_name sito1.lab.test;
    return 301 https://$host$request_uri;
}

# HTTPS: la versione vera del sito
server {
    listen 443 ssl;
    server_name sito1.lab.test;

    ssl_certificate     /etc/nginx/certificati/lab.crt;
    ssl_certificate_key /etc/nginx/certificati/lab.key;

    location / {
        proxy_pass http://192.168.1.21;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

I blocchi `server` ora sono due: il primo riceve chi arriva in HTTP e lo rimanda alla versione sicura, il secondo fa il lavoro vero. Fate lo stesso per `sito2`, poi:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Aprite `http://sito1.lab.test`: passa da solo a `https` e compare l'avviso. Potete leggere il certificato anche dal terminale:

```bash
openssl x509 -in /etc/nginx/certificati/lab.crt -noout -subject -issuer -dates
```

`subject` è il titolare, `issuer` chi lo ha emesso: sono uguali. Ecco che cosa vuol dire *autofirmato*.

## Fase 4: il certificato Let's Encrypt

Let's Encrypt è un'autorità già riconosciuta dai browser. Prima di firmare il certificato vuole una prova: **dimostrami che controlli questo dominio**. Per questo serve un dominio reale. Nessuno può dimostrare di controllare un nome `.test`.

1. **Scegliete con il tutor il tipo di prova:**
   - **HTTP-01**: Let's Encrypt chiede al vostro sito un file particolare. Il dominio deve puntare al vostro IP pubblico e la porta 80 deve essere raggiungibile da Internet.
   - **DNS-01**: inserite un codice in un record TXT del dominio. Il server non deve essere raggiungibile dall'esterno, quindi è adatto a un laboratorio.
2. **Installate `certbot`**, il programma che parla con Let's Encrypt. Per HTTP-01 aggiungete `python3-certbot-nginx`, che configura Nginx al posto vostro.
3. **Fate le prime prove con l'ambiente di staging.** È una copia di Let's Encrypt per esercitarsi. Quello vero limita il numero di richieste: sbagliando più volte rischiate di dover aspettare.
4. Richiedete il certificato vero e aprite il sito: l'avviso è sparito. Confrontate i dettagli con quelli del certificato precedente.
5. **Provate il rinnovo** con l'opzione `--dry-run`, che simula senza cambiare nulla. Trovate poi il timer di sistema che lo esegue da solo. Con DNS-01 il rinnovo è automatico solo usando un plugin per il vostro fornitore DNS.

Questi certificati durano al massimo pochi mesi e la durata verrà ridotta ancora. Sembra scomodo, ma se una chiave viene rubata resta utile per poco tempo. Ecco perché il rinnovo deve essere automatico.

### In pratica

Sostituite `sito1.vostrodominio.it` con il nome reale. Prima di tutto mettetelo anche in `server_name`, nel file del sito, e ricaricate Nginx.

**Con HTTP-01**, se il server è raggiungibile da Internet sulle porte 80 e 443:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot certonly --nginx --dry-run -d sito1.vostrodominio.it
```

Il secondo comando è solo una prova, fatta nell'ambiente di staging. Se riesce, richiedete il certificato vero:

```bash
sudo certbot --nginx -d sito1.vostrodominio.it
```

Certbot chiede un indirizzo e-mail e l'accettazione delle condizioni, da leggere con il tutor. Poi modifica da solo la configurazione di Nginx: riaprite il file del sito e cercate che cosa è cambiato.

**Con DNS-01**, se il server resta interno:

```bash
sudo apt install certbot
sudo certbot certonly --manual --preferred-challenges dns -d sito1.vostrodominio.it
```

Certbot mostra un codice e si ferma. Nel pannello del dominio create un record **TXT** con il nome `_acme-challenge.sito1` e quel codice come valore. Prima di premere Invio verificate **da un altro terminale** che sia visibile:

```bash
nslookup -type=TXT _acme-challenge.sito1.vostrodominio.it
```

Infine indicate a Nginx i nuovi file:

```nginx
ssl_certificate     /etc/letsencrypt/live/sito1.vostrodominio.it/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/sito1.vostrodominio.it/privkey.pem;
```

Con questo metodo manuale il certificato **non si rinnova da solo**.

**Controllate il rinnovo**, se avete usato HTTP-01:

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

## Fase 5: il WAF

Il firewall lascia passare tutto ciò che arriva sulla porta 443, attacchi compresi. Il WAF legge ogni richiesta e la confronta con una serie di regole.

![Il WAF lascia passare la richiesta normale e blocca quella sospetta](../assets/waf.svg)

### Installazione

1. **Fate uno snapshot** della VM `proxy`. State per modificare un pezzo delicato.
2. Installate `libnginx-mod-http-modsecurity`, il **motore** che analizza le richieste, e `modsecurity-crs`, le **regole** di OWASP. Senza regole il motore non saprebbe che cosa cercare.
3. **Leggete il file `README.Debian`** del primo pacchetto, in `/usr/share/doc`. Ubuntu deriva da Debian e ne usa gli stessi pacchetti. Il file spiega come attivare il modulo e caricare le regole, e avverte che le direttive `IncludeOptional` non sono supportate. I passaggi che seguono ne tengono conto.
4. Controllate con `sudo nginx -t` e ricaricate.

#### In pratica

```bash
sudo apt install libnginx-mod-http-modsecurity modsecurity-crs
sudo nano /etc/nginx/modsecurity_includes.conf
```

Il file elenca le regole da caricare. Sostituite il contenuto con:

```nginx
include modsecurity.conf
include /etc/modsecurity/crs/crs-setup.conf
include /etc/modsecurity/crs/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
include /usr/share/modsecurity-crs/rules/*.conf
include /etc/modsecurity/crs/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf
```

Nell'ordine: impostazioni del motore, impostazioni delle regole, eccezioni da applicare prima, le regole vere e proprie, eccezioni da applicare dopo. Elencandole qui non dovete modificare il file `owasp-crs.load`, che usa le direttive `IncludeOptional` non supportate.

Attivate il WAF nel file di ogni sito, dentro il blocco che contiene `listen 443 ssl`, subito sotto quella riga:

```nginx
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity_includes.conf;
```

Controllate e riavviate:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

Nel messaggio di `nginx -t` compare `rules loaded` seguito da tre numeri: quello centrale, vicino a 900, sono le regole caricate.

### Osservare prima di bloccare

1. Lasciate il motore in **DetectionOnly**: segnala, ma non blocca. Un WAF attivato di colpo può fermare anche i visitatori onesti.
2. Navigate normalmente sui vostri siti, poi leggete il log di audit. Se compaiono segnalazioni su richieste innocue, sono **falsi positivi**.
3. **Simulate un attacco**: aggiungete all'indirizzo di un vostro sito un parametro inventato che contenga un tag `script`. È la forma tipica di un XSS. La pagina si apre lo stesso, ma nel log trovate la segnalazione.
4. Nella segnalazione cercate il numero della regola, il motivo e la parte sospetta.

#### In pratica

Il motore parte già in `DetectionOnly`. Simulate l'attacco dal vostro PC, scrivendo nel browser:

```text
https://sito1.lab.test/?prova=<script>alert(1)</script>
```

La pagina si apre. Sulla VM `proxy` leggete che cosa ha notato il WAF:

```bash
sudo grep -E '941100|941110' /var/log/nginx/modsec_audit.log
```

Troverete messaggi come `XSS Attack Detected via libinjection`. Il numero in `id` identifica la regola: quelle che iniziano con 941 riguardano gli XSS.

### Attivare il blocco

1. Impostate `SecRuleEngine` su `On`, controllate e ricaricate.
2. Ripetete l'attacco: ora il server risponde **403**. La richiesta non è mai arrivata al sito.
3. Navigate di nuovo normalmente. Se qualcosa di legittimo viene bloccato, escludete **solo la regola responsabile**. Spegnere il WAF per un falso positivo è come togliere la porta perché cigola.

> [!WARNING]
> Provate gli attacchi **solo sui server del vostro laboratorio**. Farlo su sistemi altrui senza autorizzazione è un reato, anche se non causate danni.

#### In pratica

Aprite la configurazione del motore:

```bash
sudo nano /etc/nginx/modsecurity.conf
```

Cercate `SecRuleEngine DetectionOnly` (**Ctrl+W** per cercare) e cambiatelo in:

```apache
SecRuleEngine On
```

Riavviate e riprovate i due indirizzi:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

| Indirizzo | Risposta |
|---|---|
| `https://sito1.lab.test/?id=5` | 200, la pagina si apre |
| `https://sito1.lab.test/?prova=<script>alert(1)</script>` | 403, bloccata |

Se dovete escludere una regola per un falso positivo, aggiungete una riga con il suo numero in `/etc/modsecurity/crs/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf`. **È solo un esempio, non applicatelo ora**, perché indebolireste la protezione:

```apache
SecRuleRemoveById 941100
```

## Verifica finale

- [ ] I due siti rispondono in HTTPS con nomi diversi e lo stesso IP.
- [ ] HTTP reindirizza a HTTPS.
- [ ] I siti interni non sono raggiungibili saltando il proxy.
- [ ] La simulazione del rinnovo riesce, se avete usato Let's Encrypt.
- [ ] La richiesta sospetta riceve un 403 e compare nel log.
- [ ] Sapete spiegare che cosa protegge il certificato e che cosa il WAF.

## Per andare oltre

- **Una CA di laboratorio:** create una vostra autorità e installatela sui PC, così l'avviso sparisce anche per i nomi interni.
- **Limite di richieste:** rallentate chi ne fa troppe in poco tempo.
- **Blocco automatico:** usate Fail2ban o CrowdSec per fermare gli IP insistenti.
- **Un'applicazione vera:** pubblicate dietro il proxy un wiki o un blog.

## Documentazione

- [Nginx: modulo proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Nginx: server HTTPS](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [Firewall in Ubuntu Server](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Generatore di configurazioni TLS di Mozilla](https://ssl-config.mozilla.org)
- [Let's Encrypt: metodi di verifica](https://letsencrypt.org/it/docs/challenge-types/)
- [Let's Encrypt: ambiente di staging](https://letsencrypt.org/docs/staging-environment/)
- [Let's Encrypt: durata dei certificati](https://letsencrypt.org/docs/cert-lifetimes/)
- [Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html)
- [OWASP Core Rule Set](https://coreruleset.org/docs/)
- [HTTP spiegato da MDN, in italiano](https://developer.mozilla.org/it/docs/Web/HTTP)
