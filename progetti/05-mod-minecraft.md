# 5. Mod in Java per Minecraft

[← Tutti i progetti](../README.md)

![Progetto 5: Mod in Java per Minecraft](../assets/testate/05-mod-minecraft.svg)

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

### In pratica

1. Installate IntelliJ IDEA. Il JDK 25 si può scaricare da lì: **File → Project Structure → SDKs → + → Download JDK**, versione 25.
2. Aprite **Settings → Plugins → Marketplace**, cercate `Minecraft Development`, installatelo e riavviate IntelliJ.
3. Aprite il [generatore di Fabric](https://fabricmc.net/develop/template/) e compilate:

   | Campo | Valore |
   |---|---|
   | Mod Name | `Gemma Vento` |
   | Mod ID | `gemma-vento` |
   | Package Name | `com.esempio.gemmavento` |
   | Minecraft Version | `26.4.1` |

   Il **package** è l'indirizzo delle vostre classi, come una cartella. Di solito è un dominio scritto al contrario, per non coincidere con quello di altri.
4. Scaricate lo zip, estraetelo e apritelo con **File → Open**, scegliendo la cartella che contiene `build.gradle`. Confermate che vi fidate del progetto.
5. Aspettate che la barra in basso finisca.
6. Avviate il gioco dal terminale di IntelliJ, in basso:

   | Sistema | Comando |
   |---|---|
   | Linux e macOS | `./gradlew runClient` |
   | Windows | `.\gradlew.bat runClient` |

> [!NOTE]
> Tutti gli esempi sono stati compilati con Minecraft **26.4.1**. Se scegliete un'altra versione alcuni nomi potrebbero cambiare: confrontateli con la documentazione. Se usate nomi diversi per mod o package, sostituiteli **ovunque**, maiuscole comprese.

> **Se non va:** se Gradle segnala un errore, verificate per prima cosa che IntelliJ usi il JDK 25 per il progetto. È la causa più comune.

## Fase 3: orientarsi nel progetto

Prima di aggiungere qualcosa bisogna sapere dove si trova ciò che c'è già.

1. Trovate questi tre elementi e scrivete a che cosa servono:
   - **`fabric.mod.json`**, la carta d'identità della mod: nome, versione e classe da cui partire;
   - **la classe principale**, il punto che Fabric esegue all'avvio;
   - **la cartella `resources`**, che contiene texture, nomi e ricette.
2. **Fate scrivere un vostro messaggio nel log** all'avvio. Avviate il gioco e cercatelo.

Sembra poco, ma dimostra una cosa importante: Minecraft sta eseguendo **il vostro codice**.

### In pratica

Questa è la struttura a cui arriverete. I file segnati con `+` li creerete voi:

```text
src/main/
├── java/com/esempio/gemmavento/
│   ├── GemmaVento.java            la classe principale
│   ├── ModItems.java            + gli oggetti
│   ├── GemmaVentoItem.java      + il comportamento della gemma
│   └── ModBlocks.java           + i blocchi
└── resources/
    ├── fabric.mod.json            la carta d'identità della mod
    ├── assets/gemma-vento/        che aspetto hanno le cose
    │   ├── lang/                + i nomi nelle varie lingue
    │   ├── items/               + quale modello usa ogni oggetto
    │   ├── models/item/         + la forma degli oggetti
    │   ├── models/block/        + la forma dei blocchi
    │   ├── blockstates/         + quale modello usa ogni blocco
    │   └── textures/            + le immagini
    └── data/gemma-vento/          come funzionano le cose
        ├── recipe/              + le ricette
        └── loot_table/blocks/   + che cosa lasciano i blocchi rotti
```

Il generatore può aver creato anche altri file, per esempio nella cartella `client` o con la parola `mixin`: lasciateli dove sono, qui non servono.

Aprite la classe principale. Il suo nome dipende da quello scelto nel generatore: è quella indicata alla voce `main` in `fabric.mod.json`. Se non si chiama `GemmaVento`, rinominatela con tasto destro → **Refactor → Rename**, che aggiorna anche i file che la citano. Poi rendetela così:

```java
package com.esempio.gemmavento;

import net.fabricmc.api.ModInitializer;
import net.minecraft.resources.Identifier;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class GemmaVento implements ModInitializer {
    public static final String MOD_ID = "gemma-vento";
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);

    @Override
    public void onInitialize() {
        LOGGER.info("La mod Gemma del Vento è partita!");
    }

    // Costruisce un identificativo della nostra mod, per esempio gemma-vento:gemma_vento
    public static Identifier id(String nome) {
        return Identifier.fromNamespaceAndPath(MOD_ID, nome);
    }
}
```

- `implements ModInitializer` è una promessa: "questa classe sa che cosa fare all'avvio".
- `onInitialize` è il metodo che Fabric chiama **una volta**, quando il gioco parte.
- `MOD_ID` è una costante: scrivere il nome in un solo posto evita errori di battitura.
- `id` crea gli identificativi, come `gemma-vento:gemma_vento`. Lo useremo spesso.

Avviate il gioco e cercate il messaggio nella finestra **Run** di IntelliJ.

## Fase 4: il primo oggetto

Per il gioco un oggetto è fatto di più pezzi: la registrazione, l'aspetto e il nome. Se ne manca uno, l'oggetto esiste ma appare rotto.

1. **Create una classe per gli oggetti**, seguendo l'esempio più avanti. Non copiate soltanto: per ogni riga chiedetevi che cosa succederebbe togliendola.
2. **Registrate l'oggetto.** State dicendo a Minecraft: "aggiungi questa voce al tuo elenco". L'identificativo deve essere minuscolo e senza spazi.
3. **Disegnate la texture**, un file PNG di 16×16 pixel con lo sfondo trasparente.

![Una texture 16 per 16 pixel ingrandita e in dimensione reale](../assets/texture-16x16.svg)

Osservate la gemma a dimensione reale: i dettagli spariscono, restano la sagoma e il contrasto. Controllate spesso come appare la vostra da piccola.

4. **Create il modello**, un file che dice al gioco quale texture usare e come mostrarla in mano.
5. **Aggiungete il nome** nei file di lingua, in italiano e in inglese. Il codice contiene solo una chiave: il gioco la sostituisce con il testo nella lingua del giocatore.
6. **Inserite l'oggetto in una scheda dell'inventario creativo**, altrimenti potreste ottenerlo solo con un comando.
7. Avviate il gioco e cercatelo.

### In pratica

**1. Create la classe `ModItems`.** Tasto destro sul package `com.esempio.gemmavento` → **New → Java Class**, nome `ModItems`:

```java
package com.esempio.gemmavento;

import java.util.function.Function;

import net.fabricmc.fabric.api.creativetab.v1.CreativeModeTabEvents;
import net.minecraft.core.Registry;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceKey;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraft.world.item.Item;

public class ModItems {
    // Il nostro oggetto: nome, classe da usare, proprietà
    public static final Item GEMMA_VENTO =
            register("gemma_vento", Item::new, new Item.Properties().stacksTo(16));

    private static Item register(String nome, Function<Item.Properties, Item> costruttore,
                                 Item.Properties proprieta) {
        // 1. La chiave: in quale registro va e con quale identificativo
        ResourceKey<Item> chiave = ResourceKey.create(Registries.ITEM, GemmaVento.id(nome));
        // 2. L'oggetto Java, creato a partire dalle proprietà
        Item item = costruttore.apply(proprieta.setId(chiave));
        // 3. L'iscrizione nel registro del gioco
        return Registry.register(BuiltInRegistries.ITEM, chiave, item);
    }

    public static void initialize() {
        // Aggiunge la gemma alla scheda "Ingredienti" della modalità creativa
        CreativeModeTabEvents.modifyOutputEvent(CreativeModeTabs.INGREDIENTS)
                .register(scheda -> scheda.accept(GEMMA_VENTO));
    }
}
```

Il punto centrale è la riga di `GEMMA_VENTO`, che è **l'oggetto**: un nome, la classe da usare (`Item::new` vuol dire "crea un `Item` normale") e le proprietà, qui un massimo di 16 per casella.

Il metodo `register` fa il lavoro ripetitivo: prepara la chiave, crea l'oggetto e lo iscrive nel registro. Per aggiungere un secondo oggetto basterà un'altra riga come quella di `GEMMA_VENTO`.

**2. Richiamatela dalla classe principale**, dentro `onInitialize`, sotto il messaggio:

```java
        ModItems.initialize();
```

Senza questa riga Java non caricherebbe mai la classe e l'oggetto non esisterebbe.

**3. Aggiungete la texture** in `assets/gemma-vento/textures/item/gemma_vento.png`. Per iniziare potete usare [quella di esempio](../assets/esempi/gemma_vento.png), poi la sostituirete con la vostra.

**4. Create il modello**, `assets/gemma-vento/models/item/gemma_vento.json`:

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "gemma-vento:item/gemma_vento"
  }
}
```

`item/generated` è il modello degli oggetti piatti, `layer0` è l'immagine da mostrare.

**5. Collegate oggetto e modello** in `assets/gemma-vento/items/gemma_vento.json`:

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "gemma-vento:item/gemma_vento"
  }
}
```

Attenzione alle cartelle: questa è `items`, al plurale, quella di prima è `models/item`.

**6. Aggiungete i nomi.** In `assets/gemma-vento/lang/it_it.json`:

```json
{
  "item.gemma-vento.gemma_vento": "Gemma del vento"
}
```

e in `en_us.json`, nella stessa cartella:

```json
{
  "item.gemma-vento.gemma_vento": "Wind Gem"
}
```

**7. Provate.** Avviate il gioco, create un mondo in creativa e cercate la gemma tra gli ingredienti. Con i comandi attivi potete anche scrivere:

```text
/give @s gemma-vento:gemma_vento
```

Se funziona, fate un commit.

> **Se non va:**
> - *Texture viola e nera:* il gioco non trova un file. Controllate cartella, nome e maiuscole.
> - *Un nome strano con dei punti:* manca la traduzione o la chiave è sbagliata.
> - *Il gioco non parte:* leggete il log e cercate la prima riga che nomina la vostra mod.

## Fase 5: ricetta e blocco

### La ricetta

1. Create il file della ricetta. È in formato JSON e **non richiede codice**: descrive la griglia, il significato di ogni simbolo e il risultato.
2. Provatela in modalità **sopravvivenza**, con gli ingredienti veri. In creativa non vi accorgereste di un errore.

#### In pratica

Create `data/gemma-vento/recipe/gemma_vento.json`:

```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "pattern": [
    " P ",
    "PAP",
    " P "
  ],
  "key": {
    "P": "minecraft:feather",
    "A": "minecraft:amethyst_shard"
  },
  "result": {
    "id": "gemma-vento:gemma_vento",
    "count": 1
  }
}
```

`pattern` è la griglia vista dall'alto, una riga per volta: lo spazio è una casella vuota. `key` spiega che cosa significa ogni lettera: quattro piume (`P`) intorno a un frammento di ametista (`A`).

Provatela in sopravvivenza con un banco da lavoro.

### Il blocco

1. **Registrate il blocco e il relativo oggetto.** Sono due cose diverse: il blocco è quello posato nel mondo, l'oggetto è quello che tenete in mano.
2. Aggiungete modello, texture e nome, come prima.
3. **Definite il carattere del blocco:** quanto è duro, che suono fa, con quale attrezzo si rompe.
4. **Decidete che cosa lascia cadere** quando viene rotto, attraverso una *loot table*. Senza, il blocco sparisce e basta.
5. Fate un commit dopo ogni parte che funziona.

#### In pratica

**1. Create la classe `ModBlocks`:**

```java
package com.esempio.gemmavento;

import net.fabricmc.fabric.api.creativetab.v1.CreativeModeTabEvents;
import net.minecraft.core.Registry;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceKey;
import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraft.world.item.Item;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.state.BlockBehaviour;

public class ModBlocks {
    // strength(durezza, resistenza alle esplosioni); lightLevel va da 0 a 15
    public static final Block BLOCCO_VENTO = register("blocco_vento",
            BlockBehaviour.Properties.of().strength(3.0f, 6.0f).lightLevel(stato -> 7));

    private static Block register(String nome, BlockBehaviour.Properties proprieta) {
        // Il blocco, cioè quello posato nel mondo
        ResourceKey<Block> chiaveBlocco = ResourceKey.create(Registries.BLOCK, GemmaVento.id(nome));
        Block blocco = Registry.register(BuiltInRegistries.BLOCK, chiaveBlocco,
                new Block(proprieta.setId(chiaveBlocco)));

        // L'oggetto, cioè quello che si tiene in mano
        ResourceKey<Item> chiaveItem = ResourceKey.create(Registries.ITEM, GemmaVento.id(nome));
        Registry.register(BuiltInRegistries.ITEM, chiaveItem,
                new BlockItem(blocco, new Item.Properties().useBlockDescriptionPrefix().setId(chiaveItem)));
        return blocco;
    }

    public static void initialize() {
        CreativeModeTabEvents.modifyOutputEvent(CreativeModeTabs.BUILDING_BLOCKS)
                .register(scheda -> scheda.accept(BLOCCO_VENTO.asItem()));
    }
}
```

La struttura è la stessa di `ModItems`, ma le registrazioni sono due: `Block` per il mondo e `BlockItem` per l'inventario. `stato -> 7` è una piccola funzione: qualunque sia lo stato del blocco, la luce vale 7.

**2. Richiamatela** in `onInitialize`:

```java
        ModBlocks.initialize();
```

**3. Aggiungete la texture** in `textures/block/blocco_vento.png` ([esempio](../assets/esempi/blocco_vento.png)).

**4. Create i tre file dell'aspetto** in `assets/gemma-vento`.

`models/block/blocco_vento.json`: un cubo con la stessa immagine su tutte le facce.

```json
{
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "gemma-vento:block/blocco_vento"
  }
}
```

`blockstates/blocco_vento.json`: quale modello usare quando il blocco è posato.

```json
{
  "variants": {
    "": { "model": "gemma-vento:block/blocco_vento" }
  }
}
```

`items/blocco_vento.json`: quale modello usare quando è in mano.

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "gemma-vento:block/blocco_vento"
  }
}
```

**5. Aggiungete il nome** nei file di lingua. In JSON le voci sono separate da una virgola, ma dopo l'ultima non va messa:

```json
{
  "item.gemma-vento.gemma_vento": "Gemma del vento",
  "block.gemma-vento.blocco_vento": "Blocco del vento"
}
```

Fate lo stesso in `en_us.json` con `Wind Block`.

**6. Decidete che cosa lascia cadere**, in `data/gemma-vento/loot_table/blocks/blocco_vento.json`:

```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        { "type": "minecraft:item", "name": "gemma-vento:blocco_vento" }
      ],
      "conditions": [
        { "condition": "minecraft:survives_explosion" }
      ]
    }
  ]
}
```

Si legge così: "una volta, lascia un `blocco_vento`, se non è stato distrutto da un'esplosione".

**7. Indicate l'attrezzo adatto.** Questo file sta nella cartella di **minecraft**, perché aggiunge una voce a un suo elenco: `data/minecraft/tags/block/mineable/pickaxe.json`

```json
{
  "replace": false,
  "values": ["gemma-vento:blocco_vento"]
}
```

`"replace": false` è importante: significa "aggiungi", non "sostituisci".

**8. Provate** a posare il blocco, romperlo in sopravvivenza e raccoglierlo.

**Provate voi:** scrivete una ricetta che trasformi nove gemme in un blocco.

## Fase 6: il comportamento

Finora avete aggiunto cose da guardare. Ora fanno qualcosa.

1. **Scegliete un effetto semplice.** Per esempio: usando la gemma si ottiene velocità per dieci secondi.
2. **Scrivetelo prima a parole**, passo per passo: quando il giocatore usa l'oggetto → controlla che non sia in attesa → applica l'effetto → consuma l'oggetto → avvia l'attesa. Programmare significa soprattutto questo; il codice viene dopo.
3. **Trovate il punto giusto.** Create una classe che parte da quella dell'oggetto e cambia solo ciò che accade quando lo si usa.
4. **Eseguite l'effetto sul lato server.** È il server a decidere che cosa è vero. Anche giocando da soli ce n'è uno, nascosto dentro il gioco.

![Il client mostra e chiede, il server decide](../assets/mod-client-server.svg)

5. **Usate il debugger.** Mettete un punto di interruzione nel vostro metodo, usate l'oggetto e il gioco si fermerà lì. Avanzate una riga alla volta e guardate come cambiano i valori.
6. **Cercate i casi limite:** che cosa succede usando l'oggetto due volte di fila? E se l'effetto è già attivo?

### In pratica

**1. Create la classe `GemmaVentoItem`:**

```java
package com.esempio.gemmavento;

import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResult;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.Level;

public class GemmaVentoItem extends Item {
    // Il gioco fa 20 tick al secondo: 10 secondi = 200 tick
    private static final int DURATA = 10 * 20;

    public GemmaVentoItem(Properties proprieta) {
        super(proprieta);
    }

    @Override
    public InteractionResult use(Level level, Player giocatore, InteractionHand mano) {
        // Le regole del gioco si applicano solo sul server
        if (!level.isClientSide()) {
            ItemStack gemma = giocatore.getItemInHand(mano);
            // Velocità II: i livelli si contano da zero, quindi 1 significa "secondo livello"
            giocatore.addEffect(new MobEffectInstance(MobEffects.SPEED, DURATA, 1));
            // Prima l'attesa, poi il consumo: con una sola gemma, dopo il consumo la mano è vuota
            giocatore.getCooldowns().addCooldown(gemma, DURATA);
            gemma.consume(1, giocatore);
        }
        return InteractionResult.SUCCESS;
    }
}
```

Riga per riga:

- `extends Item`: eredita tutto da `Item`, quindi scriviamo solo ciò che cambia.
- Il **costruttore** passa le proprietà alla classe di partenza con `super`.
- `@Override` dichiara che stiamo sostituendo un metodo esistente. Se sbagliate il nome, il compilatore vi avvisa.
- `use` viene chiamato quando il giocatore fa clic destro con l'oggetto in mano.
- `isClientSide()` è vero sul client. Il `!` significa "non": entriamo solo sul server.
- `consume(1, giocatore)` toglie una gemma, ma non a chi è in creativa.

**2. Usate la nuova classe** in `ModItems`, cambiando `Item::new` in `GemmaVentoItem::new`:

```java
    public static final Item GEMMA_VENTO =
            register("gemma_vento", GemmaVentoItem::new, new Item.Properties().stacksTo(16));
```

**3. Provate** in sopravvivenza: con il clic destro correte più veloci, una gemma sparisce e le altre restano in attesa per dieci secondi.

**4. Osservate il codice in azione.** Fate clic a sinistra della riga con `addEffect`: compare un punto rosso. Avviate `runClient` in modalità **Debug** (tasto destro sull'attività nel pannello Gradle) e usate la gemma. Il gioco si ferma e IntelliJ mostra i valori delle variabili. Con **F8** avanzate di una riga, con **F9** riprendete.

**Provate voi:**

- Cambiate la durata o il livello dell'effetto.
- Sostituite `SPEED` con un altro effetto. Scrivete `MobEffects.` e guardate i suggerimenti di IntelliJ.
- Fate in modo che la gemma funzioni solo se il giocatore non è già veloce. Un indizio: `giocatore.hasEffect(...)`.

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

### In pratica

1. Compilate la mod:

   | Sistema | Comando |
   |---|---|
   | Linux e macOS | `./gradlew build` |
   | Windows | `.\gradlew.bat build` |

   Se leggete `BUILD SUCCESSFUL`, il file è `build/libs/gemma-vento-1.0.0.jar`.
2. Scaricate l'installer dal [sito di Fabric](https://fabricmc.net/use/installer/), scegliete la stessa versione di Minecraft e installate. Nel launcher compare un nuovo profilo Fabric.
3. Scaricate [Fabric API](https://modrinth.com/mod/fabric-api) per la stessa versione.
4. Aprite la cartella `mods` nella cartella del gioco. Se non c'è, createla:

   | Sistema | Cartella |
   |---|---|
   | Windows | `%APPDATA%\.minecraft\mods` |
   | macOS | `~/Library/Application Support/minecraft/mods` |
   | Linux | `~/.minecraft/mods` |

5. Copiateci i due file `.jar`, scegliete il profilo Fabric e avviate.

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
