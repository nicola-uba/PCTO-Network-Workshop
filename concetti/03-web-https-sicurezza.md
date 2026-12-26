# Concetti: web, HTTPS e sicurezza

[← Tutti i progetti](../README.md) · Serve per: [Server web, HTTPS, reverse proxy e WAF](../progetti/03-web-server-reverse-proxy.md)

Se non ricordate che cosa sono IP, DNS e porte, ripassate prima i [concetti su server e reti](01-server-reti-linux.md).

## HTTP

HTTP è la lingua con cui browser e server web si parlano. Il browser invia una **richiesta** ("dammi questa pagina") e il server una **risposta** con il contenuto e un codice numerico:

| Codice | Significato |
|---|---|
| 200 | tutto bene, ecco la pagina |
| 301 | la pagina si è spostata, vai a quest'altro indirizzo |
| 403 | accesso vietato |
| 404 | pagina non trovata |
| 502 | il server intermedio non riceve una risposta valida da quello interno |

La prima cifra dice già molto: 2 è successo, 3 è reindirizzamento, 4 è un errore nella richiesta, 5 è un problema del server.

## Server web

Un server web è il programma che ascolta le richieste HTTP e risponde. Nel progetto usiamo **Nginx**, uno dei più diffusi. Di solito ascolta sulla porta **80** per HTTP e sulla **443** per HTTPS.

## HTTPS e TLS

HTTP viaggia in chiaro: chi controlla la rete, per esempio un Wi-Fi pubblico, può leggere e modificare tutto, password comprese. È come spedire una cartolina.

HTTPS è HTTP dentro una connessione protetta da **TLS**: una busta sigillata. TLS garantisce tre cose:

1. **riservatezza**: nessuno legge i dati lungo il percorso;
2. **integrità**: nessuno li modifica senza farsi scoprire;
3. **autenticità**: state parlando davvero con quel sito.

## Chiave pubblica e chiave privata

TLS usa coppie di chiavi legate fra loro. Quella **pubblica** si può dare a tutti, quella **privata** resta segreta sul server. Con la chiave privata il server produce una *firma*, che chiunque può controllare usando la chiave pubblica: così dimostra chi è senza rivelare il segreto.

Se qualcuno ruba la chiave privata può spacciarsi per il vostro sito. Per questo i suoi permessi devono essere molto ristretti.

## Certificati e autorità di certificazione

![Differenza tra certificato autofirmato e certificato Let's Encrypt](../assets/certificati.svg)

Una chiave pubblica da sola non dice di chi è. Il **certificato** è la carta d'identità del sito: collega una chiave pubblica a uno o più nomi di dominio e ha una scadenza.

Una carta d'identità vale perché la rilascia il Comune. Un certificato vale perché lo firma un'**autorità di certificazione (CA)**. Browser e sistemi operativi contengono già un elenco di CA di cui fidarsi.

- Un certificato **autofirmato** è firmato da chi lo ha creato, come un documento stampato in casa. La connessione è cifrata, ma il browser non può sapere con chi parla e mostra un avviso. Va bene per i test.
- **Let's Encrypt** è una CA gratuita e automatica. Prima di rilasciare il certificato controlla che il dominio sia davvero sotto il vostro controllo.

> [!NOTE]
> Il lucchetto dice che la connessione è protetta e che il dominio è quello indicato. **Non** dice che il sito sia onesto: anche un sito truffa può avere un certificato valido.

## Record DNS

Un dominio ha diversi tipi di informazioni, dette *record*:

- il record **A** collega un nome a un indirizzo IP;
- il record **TXT** contiene testo libero e serve, tra l'altro, a dimostrare di controllare il dominio.

Per le prove si può evitare il DNS usando il file `hosts`: una piccola rubrica privata che il computer legge per prima. Vale solo su quel computer.

## Virtual host

Un server web può ospitare molti siti con un solo indirizzo IP. Ogni sito è un **virtual host**. Il browser scrive nella richiesta il nome che sta cercando e il server sceglie il sito corrispondente, come un portiere che legge il nome sul campanello.

## Reverse proxy

![Il browser parla con il proxy, che smista ai siti interni](../assets/reverse-proxy.svg)

Un reverse proxy sta davanti ai server veri, riceve tutte le richieste e le passa a quello giusto. È la reception di un'azienda: i visitatori parlano solo con lei.

I vantaggi sono concreti:

- c'è un solo punto esposto e da proteggere;
- i certificati si gestiscono in un unico posto;
- i server interni si possono spostare senza che i visitatori se ne accorgano.

C'è anche uno svantaggio: se si ferma il proxy, si fermano tutti i siti.

## Firewall e WAF

![Il WAF lascia passare la richiesta normale e blocca quella sospetta](../assets/waf.svg)

Il **firewall** controlla da dove arriva una connessione e verso quale porta va, ma non che cosa contiene. Se la porta 443 è aperta, lascia passare anche una richiesta malevola.

Il **WAF** (*Web Application Firewall*) legge il contenuto delle richieste web e cerca segni di attacco. Il firewall è il cancello, il WAF è chi controlla le borse all'ingresso.

Il WAF segue delle regole. Noi usiamo quelle di **OWASP**, un'organizzazione che si occupa di sicurezza del web. Due attacchi che riconoscono:

- **XSS**: inserire uno script in una pagina per farlo eseguire al browser di altre persone;
- **SQL injection**: inserire comandi per il database in un campo, per esempio in un modulo di accesso.

Quando il WAF blocca una richiesta innocua si parla di **falso positivo**. Il WAF è una protezione in più: non corregge un sito scritto male.

## Mettetevi alla prova

1. Un certificato autofirmato cifra i dati? Allora perché il browser protesta?
2. Due siti hanno lo stesso IP. Come fa il server a sapere quale mostrare?
3. Perché un firewall non basta a fermare una SQL injection?
4. Un sito mostra il lucchetto: potete essere certi che sia affidabile?
