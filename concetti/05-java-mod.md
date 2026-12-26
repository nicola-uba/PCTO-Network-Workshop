# Concetti: Java e le mod di Minecraft

[← Tutti i progetti](../README.md) · Serve per: [Mod in Java per Minecraft](../progetti/05-mod-minecraft.md)

## Classi e oggetti

Java è un linguaggio **a oggetti**: il programma è fatto di elementi che hanno delle caratteristiche e sanno fare delle cose.

- Una **classe** è il progetto, come lo stampo dei biscotti.
- Un **oggetto** è ciò che si crea dal progetto, come il singolo biscotto.
- I **campi** sono le caratteristiche: il colore, la durata.
- I **metodi** sono le azioni: "usa", "rompi".

In Minecraft esiste una classe che descrive come funziona un blocco. La pietra e la terra sono oggetti diversi creati da classi di questo tipo, con caratteristiche diverse.

> [!NOTE]
> Attenzione alle parole: in Java "oggetto" ha il significato appena visto. In Minecraft un "oggetto" (*item*) è ciò che tenete nell'inventario.

## Ereditarietà

Una classe può partire da un'altra e **ereditarne** tutto, aggiungendo o cambiando solo ciò che serve. Se volete un oggetto che dà velocità non dovete spiegare a Minecraft che cos'è un oggetto: partite dalla classe `Item` e cambiate ciò che accade quando lo si usa.

Sostituire un metodo ereditato si chiama **override**.

## Che cos'è una mod

![Gli strati: mod, Fabric API, Fabric Loader, Minecraft](../assets/mod-strati.svg)

Una mod è un programma che modifica il gioco. Minecraft Java non nasce per caricare mod, quindi servono degli intermediari:

- **Fabric Loader** è il *mod loader*: si avvia insieme al gioco, trova le mod e le carica.
- **Fabric API** è una raccolta di strumenti pronti per le operazioni più comuni. Evita che ogni mod modifichi il gioco a modo suo, causando conflitti.

Ogni versione di Minecraft cambia qualcosa all'interno. Per questo mod, Fabric e gioco devono essere **della stessa versione**.

## IDE, JDK e Gradle

- L'**IDE** è il programma in cui si scrive il codice. IntelliJ IDEA segnala gli errori, completa i nomi e avvia il gioco per le prove.
- Il **JDK** contiene gli strumenti per creare programmi Java, compreso il **compilatore**, che traduce il codice in una forma eseguibile.
- **Gradle** automatizza il lavoro ripetitivo: scarica le librerie, compila il codice e crea il file finale.

![Dal codice e dalle risorse al file jar](../assets/mod-build.svg)

## Registri e identificativi

Minecraft tiene degli elenchi, detti **registri**, di tutto ciò che esiste: blocchi, oggetti, suoni. Un oggetto non registrato per il gioco non esiste.

Ogni voce ha un **identificativo** unico in due parti, per esempio `minecraft:stone`. Prima dei due punti c'è il *namespace*, cioè chi lo ha creato, dopo c'è il nome. La vostra mod avrà il suo namespace: così due mod possono avere entrambe un oggetto `gemma` senza confondersi. Si usano solo lettere minuscole, numeri e pochi simboli come `_`.

## Codice e risorse

Una mod è fatta di due parti:

- il **codice** dice come si comportano le cose;
- le **risorse** dicono che aspetto hanno: texture, modelli, suoni e nomi nelle varie lingue.

Le ricette e gli oggetti lasciati dai blocchi rotti sono **dati**: si descrivono in file JSON, senza programmare. Il JSON è spiegato nei [concetti sulle API](02-api-bot.md#json).

Il gioco trova questi file in base alla cartella e al nome. Una lettera sbagliata basta a far apparire la texture viola e nera, che significa "non ho trovato il file".

## Texture

![Una texture 16 per 16 pixel ingrandita e in dimensione reale](../assets/texture-16x16.svg)

Le texture classiche di Minecraft sono immagini di 16×16 pixel in formato PNG. Con così pochi quadretti contano soprattutto la sagoma e il contrasto: disegnate prima il contorno, poi luci e ombre. Lo sfondo di un oggetto deve essere trasparente.

## Client e server

![Il client mostra e chiede, il server decide](../assets/mod-client-server.svg)

Il **client** mostra il gioco, il **server** decide che cosa succede. La cosa sorprendente è che **anche in giocatore singolo esistono entrambi**: Minecraft avvia un server nascosto dentro il gioco.

Un effetto importante, come dare un oggetto o cambiare la vita, va eseguito sul lato server. Se lo eseguite solo sul client, vedrete qualcosa che per il server non è mai accaduto.

## Eventi

Un evento è un avviso: "un giocatore ha rotto un blocco", "il server è partito". La mod può chiedere di essere avvisata ed eseguire del codice in quel momento. È come attivare una notifica sul telefono.

## Log e debugger

Il **log** è il diario del gioco: quando qualcosa si rompe, l'errore è scritto lì. Leggetelo dall'alto e cercate la prima riga che nomina la vostra mod.

Il **debugger** permette di mettere in pausa il programma in un punto scelto, detto *breakpoint*, e guardare i valori in quel momento. È molto più efficace che procedere per tentativi.

## Mettetevi alla prova

1. Che differenza c'è tra una classe e un oggetto?
2. Perché l'identificativo contiene anche il nome della mod?
3. Il vostro oggetto appare viola e nero: da dove iniziate a cercare?
4. L'effetto della gemma si vede, ma sparisce subito. Che cosa potrebbe essere successo tra client e server?
