# Concetti: Wi-Fi aperti e portali di accesso

[← Tutti i progetti](../README.md) · Serve per: [Portale Wi-Fi dimostrativo](../progetti/09-portale-wifi.md)

Se non ricordate che cosa sono IP e DNS, ripassate i [concetti su server e reti](01-server-reti-linux.md). Per HTTPS e certificati ci sono i [concetti sul web](03-web-https-sicurezza.md).

## Chi crea una rete Wi-Fi

L'apparecchio che trasmette una rete Wi-Fi si chiama **access point**. Può essere un router, un telefono in modalità hotspot o una scheda da pochi euro come l'ESP32.

Il nome che vedete nell'elenco è l'**SSID**. Lo sceglie chi crea la rete e **nessuno controlla che sia vero**: chiunque può usare il nome di un bar o di un aeroporto. È come un cartello scritto a mano: dice qualcosa, ma non lo dimostra.

## Reti aperte e reti protette

Una rete con il lucchetto usa una password e cifra i dati tra il dispositivo e l'access point. In una rete **aperta** tradizionale questa cifratura manca, quindi chi è nelle vicinanze può captare ciò che viaggia in chiaro.

Alcune reti aperte recenti cifrano comunque il collegamento, con una tecnica chiamata *Enhanced Open*. Nemmeno questa, però, dimostra **chi** gestisce la rete.

## Come funziona un captive portal

Il **captive portal** è la pagina che si apre da sola quando vi collegate al Wi-Fi di un hotel o di una stazione.

![Il telefono chiede un sito, ma il DNS dell'access point lo porta alla pagina del portale](../assets/portale-wifi.svg)

1. Appena collegato, il telefono prova ad aprire una pagina di controllo per capire se c'è Internet.
2. L'access point fa anche da DNS e risponde a **ogni** nome con il proprio indirizzo.
3. Il telefono riceve una pagina diversa da quella attesa, capisce che c'è un portale e lo mostra.

È una tecnica normale e legittima. Mostra però una cosa importante: **chi controlla la rete può decidere dove portano i nomi**.

## Dov'è il rischio

Un malintenzionato può creare una rete con un nome credibile e un portale che imita una pagina conosciuta, per farsi scrivere email e password. Si chiama **evil twin**, gemello cattivo. Non serve violare il telefono: basta che la persona si fidi.

## Che cosa protegge HTTPS

Con HTTPS il browser controlla il certificato del sito. Un portale che risponde al posto di `banca.example` non può avere il suo certificato: il browser mostra un errore oppure non si collega.

Per questo oggi usare un Wi-Fi pubblico è meno pericoloso di un tempo, **a patto di non ignorare gli avvisi**. HTTPS però non vi protegge se siete voi a scrivere la password nella pagina sbagliata.

## Come difendersi

- Chiedete al personale il nome esatto della rete.
- In un portale non scrivete **mai** la password dell'email, dei social o della banca.
- Non proseguite davanti a un avviso sul certificato.
- Per le operazioni delicate usate la rete del telefono.
- Fate dimenticare al telefono le reti aperte che non usate più, così non si ricollega da solo.
- Attivate la verifica in due passaggi: una password rubata, da sola, non basta.

## Il confine da non superare

Creare una rete dimostrativa, nel vostro laboratorio e con persone informate, è didattica. Imitare una rete o un servizio reale per raccogliere credenziali è un **reato**, anche se è "solo uno scherzo". La differenza non è nella tecnica, ma nel consenso e nell'uso che se ne fa.

## Mettetevi alla prova

1. Il nome `WiFi-Stazione` dimostra che la rete è della stazione?
2. Perché il telefono apre da solo la pagina del portale?
3. In un portale compare "Accedi con la tua email e la tua password". Che cosa fate?
4. Contro quale parte dell'attacco vi aiuta HTTPS, e contro quale no?
