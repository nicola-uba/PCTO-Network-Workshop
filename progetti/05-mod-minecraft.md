# 5. Mod in Java per Minecraft

[← Tutti i progetti](../README.md)

**Difficoltà:** avanzata · **Prerequisiti:** le basi di Java (variabili, condizioni, metodi) · **Da leggere prima:** [Concetti: Java e le mod di Minecraft](../concetti/05-java-mod.md)

## Che cosa realizzerete

Aggiungerete a Minecraft qualcosa che prima non esisteva: un oggetto con la vostra texture, un blocco, una ricetta per ottenerlo e un comportamento inventato da voi.

Non partirete da zero. Entrerete in un programma enorme scritto da altri, capirete dove agganciarvi e aggiungerete il vostro pezzo. Nel lavoro di un programmatore succede quasi sempre così.

![Gli strati: mod, Fabric API, Fabric Loader, Minecraft](../assets/mod-strati.svg)

## Cosa serve

- **Un PC con almeno 8 GB di RAM**, meglio 16: funzioneranno insieme l'editor e il gioco.
- **JDK 25**, richiesto dalle versioni 26.x di Minecraft.
- **IntelliJ IDEA**, l'ambiente in cui scriverete il codice, e **Git**.
- **Un programma per disegnare texture**, per esempio Blockbench.
- **Una copia originale di Minecraft Java Edition** per la prova finale.

## Fase 1: l'idea

Le mod famose sono nate piccole. Una mod minuscola e finita vale più di una enorme lasciata a metà.

1. **Descrivete la mod in tre frasi:** che cosa aggiunge, come si ottiene, che cosa fa. Per esempio: "Aggiunge la gemma del vento. Si costruisce con ametista e piume. Chi la usa corre veloce per dieci secondi."
2. **Limitatevi** a un oggetto, un blocco e un comportamento. Le altre idee vanno in una lista "per dopo".
3. **Disegnate su carta** la texture e la ricetta nella griglia 3×3. Chiedetevi se è equilibrata: un oggetto potente ma troppo facile da ottenere rovina il gioco.

## Fase 2: preparare l'ambiente

1. **Installate JDK 25 e IntelliJ IDEA.** Il JDK traduce il vostro codice in qualcosa che il computer può eseguire, IntelliJ vi aiuta a scriverlo.
2. **Aggiungete a IntelliJ il plugin *Minecraft Development***, che riconosce la struttura delle mod e segnala errori specifici.
3. **Generate il progetto con il generatore ufficiale di Fabric.** Crea una mod vuota ma già funzionante. Il plugin può fare lo stesso, ma la documentazione di Fabric lo sconsiglia perché i suoi modelli sono spesso superati. Vi verranno chiesti:
   - il *nome* della mod, che può contenere spazi;
   - l'*identificativo* (mod ID), tutto minuscolo e senza spazi, che la distingue dalle altre;
   - la *versione di Minecraft*.
4. **Annotate la versione scelta.** Tra una versione e l'altra cambiano molte cose: una guida per un'altra versione può non funzionare. Nella documentazione di Fabric selezionatela sempre dal menù.
5. **Aprite il progetto e aspettate.** Gradle scarica il gioco e le librerie. La prima volta può richiedere parecchio: attendete che finisca prima di toccare altro.
6. **Avviate il client di sviluppo** da IntelliJ. Si apre Minecraft con la vostra mod, ancora vuota.
7. Inizializzate Git, se necessario, e fate il primo commit: è il vostro punto di partenza sicuro.

> **Se non va:** se Gradle segnala un errore, verificate per prima cosa che IntelliJ usi il JDK 25 per il progetto. È la causa più comune.

## Fase 3: orientarsi nel progetto

Prima di aggiungere qualcosa bisogna sapere dove si trova ciò che c'è già.

1. Trovate questi tre elementi e scrivete a che cosa servono:
   - **`fabric.mod.json`**, la carta d'identità della mod: nome, versione e classe da cui partire;
   - **la classe principale**, il punto che Fabric esegue all'avvio;
   - **la cartella `resources`**, che contiene texture, nomi e ricette.
2. **Fate scrivere un vostro messaggio nel log** all'avvio. Avviate il gioco e cercatelo.

Sembra poco, ma dimostra una cosa importante: Minecraft sta eseguendo **il vostro codice**.

## Fase 4: il primo oggetto

Per il gioco un oggetto è fatto di più pezzi: la registrazione, l'aspetto e il nome. Se ne manca uno, l'oggetto esiste ma appare rotto.

1. **Seguite la pagina della documentazione sul primo oggetto**, nella vostra versione. Non copiate soltanto: per ogni riga chiedetevi che cosa succederebbe togliendola.
2. **Registrate l'oggetto.** State dicendo a Minecraft: "aggiungi questa voce al tuo elenco". L'identificativo deve essere minuscolo e senza spazi.
3. **Disegnate la texture**, un file PNG di 16×16 pixel con lo sfondo trasparente.

![Una texture 16 per 16 pixel ingrandita e in dimensione reale](../assets/texture-16x16.svg)

Osservate la gemma a dimensione reale: i dettagli spariscono, restano la sagoma e il contrasto. Controllate spesso come appare la vostra da piccola.

4. **Create il modello**, un file che dice al gioco quale texture usare e come mostrarla in mano.
5. **Aggiungete il nome** nei file di lingua, in italiano e in inglese. Il codice contiene solo una chiave: il gioco la sostituisce con il testo nella lingua del giocatore.
6. **Inserite l'oggetto in una scheda dell'inventario creativo**, altrimenti potreste ottenerlo solo con un comando.
7. Avviate il gioco e cercatelo.

> **Se non va:**
> - *Texture viola e nera:* il gioco non trova un file. Controllate cartella, nome e maiuscole.
> - *Un nome strano con dei punti:* manca la traduzione o la chiave è sbagliata.
> - *Il gioco non parte:* leggete il log e cercate la prima riga che nomina la vostra mod.

## Fase 5: ricetta e blocco

### La ricetta

1. Create il file della ricetta. È in formato JSON e **non richiede codice**: descrive la griglia, il significato di ogni simbolo e il risultato.
2. Provatela in modalità **sopravvivenza**, con gli ingredienti veri. In creativa non vi accorgereste di un errore.

### Il blocco

1. **Registrate il blocco e il relativo oggetto.** Sono due cose diverse: il blocco è quello posato nel mondo, l'oggetto è quello che tenete in mano.
2. Aggiungete modello, texture e nome, come prima.
3. **Definite il carattere del blocco:** quanto è duro, che suono fa, con quale attrezzo si rompe.
4. **Decidete che cosa lascia cadere** quando viene rotto, attraverso una *loot table*. Senza, il blocco sparisce e basta.
5. Fate un commit dopo ogni parte che funziona.

## Fase 6: il comportamento

Finora avete aggiunto cose da guardare. Ora fanno qualcosa.

1. **Scegliete un effetto semplice.** Per esempio: usando la gemma si ottiene velocità per dieci secondi.
2. **Scrivetelo prima a parole**, passo per passo: quando il giocatore usa l'oggetto → controlla che non sia in attesa → applica l'effetto → consuma l'oggetto → avvia l'attesa. Programmare significa soprattutto questo; il codice viene dopo.
3. **Trovate il punto giusto.** Create una classe che parte da quella dell'oggetto e cambia solo ciò che accade quando lo si usa.
4. **Eseguite l'effetto sul lato server.** È il server a decidere che cosa è vero. Anche giocando da soli ce n'è uno, nascosto dentro il gioco.

![Il client mostra e chiede, il server decide](../assets/mod-client-server.svg)

5. **Usate il debugger.** Mettete un punto di interruzione nel vostro metodo, usate l'oggetto e il gioco si fermerà lì. Avanzate una riga alla volta e guardate come cambiano i valori.
6. **Cercate i casi limite:** che cosa succede usando l'oggetto due volte di fila? E se l'effetto è già attivo?

## Fase 7: distribuire la mod

La mod funziona nel vostro ambiente di sviluppo. Ora deve funzionare nel gioco di un'altra persona.

![Dal codice e dalle risorse al file jar](../assets/mod-build.svg)

1. **Compilate** con l'attività `build` di Gradle. Il risultato è un file `.jar` nella cartella `build/libs`. Se ne trovate più di uno, quello con `sources` contiene il codice e non va installato.
2. **Installate Fabric Loader** in una normale copia di Minecraft, poi mettete nella cartella `mods` la vostra mod e Fabric API.
3. **Fatela provare a un compagno** senza dargli aiuto, e annotate che cosa non capisce.
4. **Provatela in multiplayer.** Serve un server Fabric con la mod installata, e anche i giocatori devono averla. Il server ufficiale del [progetto 4](04-server-minecraft.md) non carica le mod.
5. **Scrivete un README** con che cosa fa la mod, per quale versione, come si installa e almeno un'immagine.

> [!IMPORTANT]
> Usate solo texture e suoni creati da voi o con una licenza che lo permetta. Trovare un'immagine su Internet non significa poterla usare.

## Verifica finale

- [ ] La mod funziona fuori dall'ambiente di sviluppo.
- [ ] Oggetto e blocco hanno nome e texture corretti.
- [ ] La ricetta funziona in modalità sopravvivenza.
- [ ] Il comportamento funziona anche in multiplayer.
- [ ] La storia di Git racconta il lavoro passo per passo.
- [ ] Sapete spiegare che cosa avviene sul client e che cosa sul server.

## Per andare oltre

- **Un comando di gioco** che attiva una funzione della mod.
- **Data generation:** fate generare al codice modelli e ricette, invece di scriverli a mano.
- **Un progresso** (advancement) che premia chi ottiene il vostro oggetto.
- **Un aggiornamento:** portate la mod a una versione più recente di Minecraft e annotate che cosa è cambiato.

## Documentazione

- [Fabric: creare un progetto](https://docs.fabricmc.net/it_it/develop/getting-started/creating-a-project)
- [Generatore di progetti Fabric](https://fabricmc.net/develop/template/)
- [Fabric: il primo oggetto](https://docs.fabricmc.net/it_it/develop/items/first-item)
- [Fabric: il primo blocco](https://docs.fabricmc.net/develop/blocks/first-block)
- [Fabric: eventi](https://docs.fabricmc.net/develop/events)
- [Imparare Java (dev.java)](https://dev.java/learn/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
- [Blockbench](https://www.blockbench.net)
