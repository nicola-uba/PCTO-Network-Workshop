# Concetti: DNS e blocco della pubblicità

[← Tutti i progetti](../README.md) · Serve per: [DNS con blocco della pubblicità](../progetti/06-dns-blocco-pubblicita.md)

Se non ricordate che cosa sono IP, gateway, DNS e porte, ripassate prima i [concetti su server e reti](01-server-reti-linux.md).

## Una pagina, tante domande

Aprire una pagina web sembra un'azione sola. In realtà il browser scarica testi, immagini, caratteri, video, pubblicità e strumenti che misurano le visite, spesso da decine di server diversi. Per ognuno deve prima chiedere al DNS: "a quale indirizzo si trova?".

Quasi sempre la pubblicità arriva da domini diversi da quello del sito. È questo che permette di riconoscerla.

## Chi risponde alle domande

- Il **client** è il dispositivo che chiede.
- Il **resolver** è il server che riceve la domanda e trova la risposta. Di solito è quello del router o del fornitore di Internet.
- L'**upstream** è il server a cui il resolver si rivolge quando non conosce la risposta.

Il resolver conserva le risposte per un po' di tempo in una **cache**, una memoria temporanea. La seconda volta risponde subito, senza chiedere a nessuno. Quanto a lungo può conservarle lo dice il **TTL** (*Time To Live*), un numero di secondi che accompagna ogni risposta.

## Un DNS che sa dire di no

![Il DNS del laboratorio risponde alle richieste normali e blocca quelle verso domini pubblicitari](../assets/dns-filtro.svg)

Un DNS con filtro confronta ogni nome con una **lista di blocco**. Se il nome non c'è, risponde normalmente. Se c'è, risponde con un indirizzo che non porta da nessuna parte, `0.0.0.0`: il browser non riesce a scaricare quella pubblicità e va avanti.

È come un centralinista con un elenco di numeri da non passare. Non ascolta le telefonate: decide solo se fornire il numero.

Il vantaggio è che la protezione vale per tutta la rete, anche per i dispositivi su cui non si può installare un blocco, come molti televisori.

## Che cosa non può fare

Il DNS vede **solo i nomi**, non le pagine. Per questo:

- non può togliere la pubblicità che arriva dallo stesso dominio dei contenuti, come accade spesso con i video;
- può lasciare uno spazio vuoto dove c'era un annuncio;
- può bloccare per errore qualcosa di utile, cioè produrre un **falso positivo**;
- viene aggirato da chi usa un altro DNS. Alcuni browser e telefoni ne hanno uno cifrato proprio, con sigle come **DoH** (*DNS over HTTPS*) o "DNS privato".

È un aiuto in più: non sostituisce aggiornamenti, attenzione e antivirus.

## Un potere da usare bene

Chi gestisce il DNS vede quali siti cerca ogni dispositivo: non le pagine lette, ma i nomi sì. Sono dati personali. Per questo si avvisano le persone, si conserva il minimo indispensabile e non si curiosa.

Ricordate anche che molti siti gratuiti vivono di pubblicità. Se un sito vi è utile, potete escluderlo dal blocco.

## Un solo punto debole

Se il DNS si ferma, Internet *sembra* rotto: la connessione funziona, ma nessun nome viene più tradotto. Più un servizio è centrale, più serve un piano per quando si guasta.

## Mettetevi alla prova

1. Perché un blocco via DNS funziona anche su un televisore?
2. Perché non riesce a togliere ogni pubblicità?
3. Il DNS del laboratorio è spento. `ping 1.1.1.1` funziona? E `ping example.com`?
4. Quali informazioni sulle persone può vedere chi gestisce il DNS?
