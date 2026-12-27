# 8. Pulsante "accendi il PC"

[← Tutti i progetti](../README.md)

![Progetto 8: Pulsante "accendi il PC"](../assets/testate/08-accendi-pc.svg)

**Difficoltà:** base · **Prerequisiti:** nessuno, se non avete mai usato un ESP32 iniziate da qui · **Da leggere prima:** [Concetti: ESP32 ed elettronica di base](../concetti/08-esp32.md)

## Che cosa realizzerete

Un pulsante senza fili che accende un computer dall'altra parte della stanza. Lo premete, l'ESP32 invia un messaggio speciale sulla rete e il PC si avvia.

![L'ESP32 invia il pacchetto magico a tutta la rete, ma si accende solo il PC con il MAC indicato](../assets/wake-on-lan.svg)

È un progetto piccolo, ma tocca con mano indirizzi MAC, broadcast, UDP e porte.

## Cosa serve

- **Una scheda ESP32.** La guida usa una comune *ESP32 DevKit* a 30 o 38 pin. Con altri modelli (S3, C3...) il codice è lo stesso, ma scheda da selezionare e pin possono cambiare.
- **Un cavo USB che trasporti anche i dati.** Alcuni cavi servono solo per la ricarica.
- **Un pulsante, una breadboard e due fili.** Se non li avete, potete usare il pulsante **BOOT** della scheda.
- **Un PC da accendere**, collegato al router **con il cavo di rete**. Da spento, il Wi-Fi di solito non basta.
- **Un Wi-Fi a 2,4 GHz**, sulla stessa rete del PC. L'ESP32 classico non vede le reti a 5 GHz.

> [!IMPORTANT]
> Usate un PC vostro o assegnato dal tutor. Prima di spegnerlo salvate il lavoro e assicuratevi che nessuno lo stia usando.

## Fase 1: preparare l'ambiente

Il programma si scrive nell'**Arduino IDE**, un editor gratuito che sa anche compilare e caricare. All'inizio conosce solo le schede Arduino: bisogna insegnargli a lavorare con l'ESP32.

### In pratica

1. Scaricate e installate l'Arduino IDE dal [sito ufficiale](https://www.arduino.cc/en/software).
2. Aprite *Strumenti → Scheda → Gestore schede*, cercate `esp32` e installate **esp32 by Espressif Systems**. È un download grande, serve qualche minuto.
3. Collegate la scheda con il cavo USB.
4. In *Strumenti → Scheda → esp32* scegliete **ESP32 Dev Module**.
5. In *Strumenti → Porta* scegliete la porta comparsa quando avete collegato la scheda: `COM` più un numero su Windows, `/dev/cu.` su macOS, `/dev/ttyUSB0` o `/dev/ttyACM0` su Linux.

Provate subito con un programma minimo. Create un nuovo sketch e scrivete:

```cpp
void setup() {
  Serial.begin(115200);   // apre il collegamento con il PC
}

void loop() {
  Serial.println("Ciao, sono vivo!");
  delay(1000);            // aspetta 1000 millisecondi
}
```

Premete **→ (Carica)**, poi aprite *Strumenti → Monitor seriale* e impostate la velocità **115200 baud**. Deve comparire un messaggio al secondo.

> **Se non va:** se la porta non compare, provate un altro cavo; se non basta può mancare il driver del chip USB, di solito CP210x o CH340. Se il caricamento si ferma su `Connecting...`, tenete premuto **BOOT** finché non riparte. Su Linux, se leggete `Permission denied`, aggiungete il vostro utente al gruppo `dialout` e rientrate. Se nel monitor vedete simboli strani, la velocità non è 115200.

## Fase 2: preparare il PC

Il Wake-on-LAN è spesso disattivato. Va abilitato in **due punti**: nel firmware del computer, che decide se tenere accesa la scheda di rete, e nel sistema operativo.

### In pratica

1. **Nel BIOS/UEFI.** Riavviate il PC ed entrate nelle impostazioni, di solito con **Canc** o **F2**. Cercate una voce come *Wake on LAN*, *Power On By PCI-E* o *Resume by LAN* e attivatela. Se trovate *ErP* o *Deep Sleep*, disattivateli: tolgono corrente alla scheda di rete.
2. **Nel sistema operativo.**

   **Windows:** in *Gestione dispositivi → Schede di rete* aprite le proprietà della scheda via cavo. In *Avanzate* attivate **Wake on Magic Packet**; in *Risparmio energia*, se presente, consentite al dispositivo di riattivare il computer. Se il PC non si accende, disattivate anche l'**avvio rapido** in *Pannello di controllo → Opzioni risparmio energia → Specifica comportamento pulsanti di alimentazione*.

   **Ubuntu:** trovate il nome della scheda con `ip link` (per esempio `enp3s0`), poi:

   ```bash
   sudo apt install ethtool
   sudo ethtool enp3s0 | grep Wake-on
   sudo ethtool -s enp3s0 wol g
   ```

   `g` significa "svegliati con il pacchetto magico", `d` disattivato. L'ultimo comando vale fino al riavvio: ripetetelo prima di ogni prova.

3. **Annotate il MAC** della scheda **via cavo**: su Windows è l'*Indirizzo fisico* mostrato da `ipconfig /all`, su Ubuntu il valore dopo `link/ether` in `ip link`.

## Fase 3: collegare il pulsante

Un lato del pulsante va al pin **GPIO 4**, l'altro a **GND**. Non serve una resistenza: useremo quella interna dell'ESP32.

![Pulsante collegato tra GPIO 4 e GND](../assets/esp32-pulsante.svg)

### In pratica

1. **Staccate il cavo USB.**
2. Mettete il pulsante a cavallo del canale centrale della breadboard.
3. Collegate un piedino al pin `4` (a volte scritto `D4` o `IO4`) e quello **in diagonale** a `GND`. In diagonale siete sicuri di prendere i due lati opposti del pulsante.

Senza pulsante saltate questa fase e nel codice scrivete `PULSANTE = 0`: è il pin del tasto BOOT.

## Fase 4: il programma

Il programma si collega al Wi-Fi, aspetta la pressione e invia il pacchetto magico. I dati della rete stanno in un file separato, `segreti.h`: così potete mostrare il codice a tutti senza mostrare la password.

### In pratica

1. Create un nuovo sketch e salvatelo come `accendi_pc`.
2. Aprite il menu **⋯** in alto a destra, scegliete **Nuova scheda** e chiamatela `segreti.h`. Scrivete, con i vostri dati:

   ```cpp
   #define WIFI_NOME "NomeDellaRete"
   #define WIFI_PASSWORD "password-della-rete"
   ```

3. Nella scheda principale scrivete:

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include "segreti.h"

const int PULSANTE = 4;       // 0 per usare il tasto BOOT
const int PORTA_WOL = 9;      // porta usata di solito per il Wake-on-LAN

// Il MAC del PC da accendere: 3C:52:82:1A:2B:3C diventa
byte macPC[6] = {0x3C, 0x52, 0x82, 0x1A, 0x2B, 0x3C};

WiFiUDP udp;

bool accendiPC() {
  byte pacchetto[102];
  memset(pacchetto, 0xFF, 6);               // i primi 6 byte valgono FF
  for (int i = 1; i <= 16; i++) {
    memcpy(pacchetto + i * 6, macPC, 6);    // poi il MAC, 16 volte
  }

  // broadcast: il messaggio arriva a tutta la rete locale
  if (!udp.beginPacket(WiFi.broadcastIP(), PORTA_WOL)) return false;
  udp.write(pacchetto, sizeof(pacchetto));
  return udp.endPacket();
}

void setup() {
  Serial.begin(115200);
  pinMode(PULSANTE, INPUT_PULLUP);          // rilasciato = HIGH, premuto = LOW

  WiFi.begin(WIFI_NOME, WIFI_PASSWORD);
  Serial.print("Mi collego al Wi-Fi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.print("\nCollegato, il mio IP è ");
  Serial.println(WiFi.localIP());
}

void loop() {
  if (digitalRead(PULSANTE) == HIGH) return;    // nessuno preme

  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi assente, riprovate tra poco");
  } else if (accendiPC()) {
    Serial.println("Pacchetto magico inviato!");
  } else {
    Serial.println("Invio non riuscito");
  }

  delay(50);                                    // antirimbalzo
  while (digitalRead(PULSANTE) == LOW) delay(10); // aspetta il rilascio
  delay(50);
}
```

4. Sostituite il MAC con il vostro: ogni coppia di caratteri va preceduta da `0x`.
5. Caricate, aprite il Monitor seriale e premete il pulsante.

> [!CAUTION]
> Se salvate il progetto con Git, scrivete `segreti.h` nel file `.gitignore` **prima** del primo commit. La password resta comunque nella memoria della scheda: chi la ha in mano può estrarla. Prima di regalarla, caricate un altro programma con *Strumenti → Erase All Flash Before Sketch Upload* su *Enabled*.

> **Se non va:** se compaiono solo puntini, controllate nome, password e che la rete sia a 2,4 GHz. Le reti che chiedono utente e password o una pagina di accesso non funzionano con questo codice.

## Fase 5: vedere il pacchetto

"Inviato" non significa "ricevuto". Prima di spegnere il PC, controllate **con i vostri occhi** che il messaggio arrivi. Se qualcosa non va, saprete già se il problema è nella rete o nel PC.

### In pratica

Con il PC **acceso**, su Ubuntu:

```bash
sudo apt install tcpdump
sudo tcpdump -n -X udp port 9
```

Su Windows usate [Wireshark](https://www.wireshark.org/): scegliete la scheda via cavo e scrivete il filtro `udp.port == 9`.

Premete il pulsante. Dovete riconoscere `ffff ffff ffff` e poi il vostro MAC ripetuto. Contate le ripetizioni: sono sedici.

> **Se non va:** se non arriva nulla, PC ed ESP32 sono probabilmente in reti diverse. Controllate di non usare la rete ospiti e che sul router non sia attivo l'*isolamento dei client*.

## Fase 6: la prova vera

### In pratica

1. Spegnete il PC dal sistema operativo, **senza staccare la corrente**.
2. Guardate la presa di rete: su molti PC una spia resta accesa. È la scheda in ascolto.
3. Aspettate una decina di secondi e premete il pulsante.

Il PC si accende. Ora fate un esperimento: cambiate una cifra del MAC nel codice e riprovate. Il pacchetto parte lo stesso, ma il PC lo ignora.

> **Se non va:** se la fase 5 funzionava, il problema è nel PC: ricontrollate BIOS e sistema operativo. Provate anche dalla **sospensione**: se da lì funziona, il blocco riguarda solo lo spegnimento completo.

## Verifica finale

- [ ] Il Monitor seriale mostra l'IP della scheda.
- [ ] Una pressione invia **un solo** pacchetto.
- [ ] Avete visto il pacchetto arrivare e riconosciuto il MAC.
- [ ] Il PC si accende da spento o, almeno, dalla sospensione.
- [ ] Funziona anche con l'ESP32 alimentato da un caricatore, lontano dal PC.
- [ ] Sapete spiegare perché si usa il broadcast.

## Per andare oltre

- **Provate voi:** aggiungete un secondo pulsante per un secondo PC. Conviene passare il MAC alla funzione: `accendiPC(macPC2)`.
- **Un segnale visibile:** accendete un LED quando il pacchetto parte. Serve una resistenza da 220-330 ohm in serie.
- **È acceso davvero?** Dopo l'invio, provate a collegarvi a una porta del PC e scrivete se risponde.
- **HomeServer:** accendete così il server del [progetto 1](01-homeserver-proxmox.md), se usa il cavo.

## Documentazione

- [Espressif: Arduino per ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [Espressif: installazione nell'Arduino IDE](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)
- [Arduino: guida all'IDE 2](https://docs.arduino.cc/software/ide/)
- [Ubuntu: manuale di ethtool](https://manpages.ubuntu.com/manpages/noble/man8/ethtool.8.html)
