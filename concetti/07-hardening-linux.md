# Concetti: proteggere un server Linux

[← Tutti i progetti](../README.md) · Serve per: [Hardening di un server Linux](../progetti/07-hardening-linux.md)

Se non ricordate che cosa sono porte, servizi, permessi e SSH, ripassate prima i [concetti su server e reti](01-server-reti-linux.md).

## Che cosa significa hardening

*Hardening* vuol dire "indurimento": rendere un sistema più difficile da attaccare. Non esiste un server inviolabile. L'obiettivo è togliere le occasioni facili e accorgersi in tempo dei problemi.

Un server raggiungibile da Internet riceve tentativi di accesso quasi subito. Di solito non è qualcuno che ce l'ha con voi: sono programmi automatici che provano indirizzi a caso, come chi passa in un parcheggio e tira tutte le maniglie.

## La superficie di attacco

È l'insieme dei punti da cui si potrebbe entrare: porte aperte, programmi installati, utenti, password. Ogni servizio acceso ne aggiunge uno. La prima regola è quindi semplice: **ciò che non serve va spento o tolto**.

## La difesa a strati

![Aggiornamenti, firewall, chiavi SSH e Fail2ban sono strati successivi di protezione](../assets/hardening-strati.svg)

Nessuna protezione è perfetta. Se ne usano diverse, in modo che dove una fallisce ne resti un'altra. Una banca ha la porta blindata, la cassaforte e l'allarme, non una sola delle tre.

| Strato | A quale problema risponde |
|---|---|
| Aggiornamenti | falle già note nei programmi |
| Firewall | servizi esposti senza motivo |
| Chiavi SSH | password deboli o rubate |
| Fail2ban | tentativi ripetuti |
| Permessi | danni dopo un'intrusione |

## Password e forza bruta

Un attacco a **forza bruta** prova una password dopo l'altra. Un programma può farne moltissime senza stancarsi e parte dalle più usate. Finché SSH accetta le password, la sicurezza dipende dalla più debole tra quelle degli utenti.

## Le chiavi SSH

![La chiave privata resta sul PC, quella pubblica viene copiata sul server](../assets/chiavi-ssh.svg)

Al posto della password si usa una **coppia di chiavi**:

- la chiave **privata** resta sul vostro PC e non si dà a nessuno;
- la chiave **pubblica** si copia sui server a cui volete accedere.

Immaginate la chiave pubblica come un lucchetto: potete montarne copie identiche su molte porte. Solo la vostra chiave privata le apre. Durante l'accesso il PC dimostra di possederla **senza inviarla**: chi osserva la rete non ruba nulla e indovinarla per tentativi non è realistico.

La chiave privata è un file, quindi potrebbe essere copiata. Per questo la si protegge con una **passphrase**, una password che serve a usarla.

## Il firewall

Un firewall decide quali connessioni possono entrare. La strategia più sicura è **negare tutto e permettere solo ciò che serve**. In Ubuntu si usa `ufw`.

Una porta vista dall'esterno può essere:

- **aperta** (*open*): c'è un servizio che risponde;
- **chiusa** (*closed*): non c'è nessun servizio e il computer lo dice;
- **filtrata** (*filtered*): un firewall scarta la richiesta senza rispondere.

## Fail2ban

Fail2ban legge i log, conta gli accessi falliti e **blocca per un certo tempo** l'indirizzo da cui arrivano. È il buttafuori che, dopo tre documenti falsi, vi fa aspettare fuori.

Con le sole chiavi SSH gli attacchi alle password non possono più riuscire. Fail2ban resta utile perché riduce i tentativi, il rumore nei log e protegge anche altri servizi.

## Misurare prima e dopo

Dire "adesso è più sicuro" non basta: bisogna **dimostrarlo**. Si fotografa la situazione iniziale, si cambia una cosa per volta e si ripetono gli stessi controlli. Così si scopre anche se una modifica non ha avuto effetto o ha rotto qualcosa.

## Sicurezza e legge

Cercare porte aperte e provare accessi si fa **solo sui propri sistemi o con un'autorizzazione**. Entrare senza permesso in un sistema altrui è un reato, anche senza fare danni.

## Mettetevi alla prova

1. Perché è meglio negare tutto e aprire le eccezioni, invece del contrario?
2. Quale delle due chiavi potete inviare per e-mail senza rischi?
3. Avete perso il PC con la chiave privata. Che cosa fate sul server?
4. Che differenza c'è tra una porta chiusa e una filtrata?
