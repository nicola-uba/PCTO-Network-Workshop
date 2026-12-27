# 10. LED comandati dal telefono

[← Tutti i progetti](../README.md)

![Progetto 10: LED comandati dal telefono](../assets/testate/10-led-telefono.svg)

**Difficoltà:** base · **Prerequisiti:** la fase 1 del [progetto 8](08-pulsante-accendi-pc.md), per preparare l'Arduino IDE · **Da leggere prima:** [Concetti: ESP32 ed elettronica di base](../concetti/08-esp32.md)

## Che cosa realizzerete

Una pagina web con dei pulsanti che accendono e spengono LED veri. L'ESP32 fa tutto da solo: crea la rete Wi-Fi, consegna la pagina e comanda i LED. **Non serve Internet**, né un router.

![Il telefono si collega al Wi-Fi dell'ESP32, apre la pagina e accende i LED](../assets/led-telefono.svg)

È lo stesso principio di molte lampadine e prese "intelligenti".

## Cosa serve

- **Una scheda ESP32** e l'Arduino IDE già pronto.
- **Tre LED**, meglio se di colori diversi. Per iniziare ne basta uno.
- **Una resistenza da 220 o 330 ohm per ogni LED.**
- **Una breadboard e qualche filo.**
- **Un telefono o un PC** con il Wi-Fi.

## Fase 1: collegare i LED

Un LED fa passare la corrente **in un solo verso**. La gamba lunga è il positivo, quella corta il negativo. Da solo assorbirebbe troppa corrente, rovinando sé stesso o la scheda: la **resistenza** la limita.

![Tre LED collegati a GPIO 25, 26 e 27, ognuno con la sua resistenza, e a GND](../assets/esp32-led.svg)

### In pratica

1. **Staccate il cavo USB.**
2. Portate `GND` della scheda su una fila lunga della breadboard: sarà la massa comune.
3. Per ogni LED collegate, in ordine: pin della scheda → resistenza → gamba **lunga** → gamba **corta** → massa.

| LED | Pin |
|---|---|
| Rosso | `25` |
| Giallo | `26` |
| Verde | `27` |

La resistenza non ha un verso e può stare prima o dopo il LED. L'importante è che ogni LED abbia **la sua**.

## Fase 2: far lampeggiare un LED

Prima di aggiungere il Wi-Fi, verificate i collegamenti. Se qualcosa non va, saprete che il problema è nei fili e non nel resto del programma.

### In pratica

Create uno sketch `prova_led` e caricatelo:

```cpp
const int PIN_LED[] = {25, 26, 27};

void setup() {
  for (int pin : PIN_LED) pinMode(pin, OUTPUT);   // il pin comanda, non legge
}

void loop() {
  for (int pin : PIN_LED) {
    digitalWrite(pin, HIGH);    // acceso
    delay(500);
    digitalWrite(pin, LOW);     // spento
  }
}
```

I LED si accendono uno dopo l'altro.

> **Se non va:** se un LED resta spento, giratelo: è l'errore più comune. Poi controllate che le due gambe siano in file diverse della breadboard e che il pin sia quello giusto.

## Fase 3: come parlano telefono e scheda

Il telefono non accende il LED: **chiede** alla scheda di farlo. La conversazione usa HTTP, come per ogni sito.

1. Il browser chiede la pagina con una richiesta **GET**, che serve a *leggere*.
2. La scheda risponde con l'HTML, scritto sul momento in base allo stato dei LED.
3. Premendo un pulsante, il browser invia una richiesta **POST**, che serve a *modificare* qualcosa. Contiene due valori: quale LED e quale stato.
4. La scheda comanda il pin e risponde "torna alla pagina iniziale", che mostra il nuovo stato.

Perché non usare un semplice link, cioè una GET? Perché i browser possono aprire i link in anticipo o ricaricarli da soli, e il LED si accenderebbe senza che nessuno abbia premuto.

## Fase 4: il programma

I LED stanno in un elenco. Pulsanti e collegamenti si adattano da soli: per aggiungere un LED basta **una riga**.

Questa volta la rete ha una password, perché chi si collega può comandare qualcosa.

### In pratica

1. Create un nuovo sketch e salvatelo come `led_telefono`.
2. Con **⋯ → Nuova scheda** create `segreti.h`. La password deve avere **almeno 8 caratteri**:

   ```cpp
   #define RETE_NOME "LED-Gruppo1"
   #define RETE_PASSWORD "scegliete-una-password"
   ```

3. Nella scheda principale scrivete:

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include "segreti.h"

struct Led {
  const char* nome;
  int pin;
  bool acceso;
};

// L'elenco dei LED: aggiungete o togliete una riga
Led led[] = {
  {"Rosso", 25, false},
  {"Giallo", 26, false},
  {"Verde", 27, false},
};
const int QUANTI = sizeof(led) / sizeof(led[0]);

WebServer server(80);       // 80 è la porta di HTTP

const char INIZIO[] = R"HTML(<!DOCTYPE html>
<html lang="it"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>I miei LED</title>
<style>
body { font-family: sans-serif; max-width: 420px; margin: auto; padding: 20px; background: #f4f1e6; color: #10231f; }
form { display: flex; justify-content: space-between; align-items: center; margin: 16px 0; font-size: 1.2em; }
button { font-size: 1em; padding: 14px 24px; border: 0; border-radius: 8px; background: #1c3a33; color: #fff; }
button.acceso { background: #ffc145; color: #10231f; }
</style></head><body>
<h1>I miei LED</h1>
)HTML";

// GET / : scrive la pagina in base allo stato attuale
void mostraPagina() {
  String pagina = INIZIO;
  for (int i = 0; i < QUANTI; i++) {
    pagina += "<form method=\"post\" action=\"/led\"><span>";
    pagina += led[i].nome;
    pagina += led[i].acceso ? ": acceso" : ": spento";
    pagina += "</span><input type=\"hidden\" name=\"numero\" value=\"" + String(i) + "\">";
    // il pulsante propone il contrario dello stato attuale
    pagina += led[i].acceso
      ? "<button class=\"acceso\" name=\"stato\" value=\"0\">Spegni</button>"
      : "<button name=\"stato\" value=\"1\">Accendi</button>";
    pagina += "</form>\n";
  }
  pagina += "</body></html>";
  server.sendHeader("Cache-Control", "no-store");    // sempre lo stato aggiornato
  server.send(200, "text/html", pagina);
}

// POST /led : cambia un LED, poi rimanda alla pagina
void cambiaLed() {
  int i = server.arg("numero").toInt();
  if (!server.hasArg("numero") || !server.hasArg("stato") || i < 0 || i >= QUANTI) {
    server.send(400, "text/plain", "Richiesta non valida");
    return;
  }
  led[i].acceso = server.arg("stato") == "1";
  digitalWrite(led[i].pin, led[i].acceso ? HIGH : LOW);
  Serial.printf("%s: %s\n", led[i].nome, led[i].acceso ? "acceso" : "spento");

  server.sendHeader("Location", "/");
  server.send(303, "text/plain", "");                // 303 = vai a vedere la pagina
}

void setup() {
  Serial.begin(115200);
  for (int i = 0; i < QUANTI; i++) pinMode(led[i].pin, OUTPUT);

  if (!WiFi.softAP(RETE_NOME, RETE_PASSWORD)) {
    Serial.println("Rete non creata: la password ha almeno 8 caratteri?");
    return;
  }
  server.on("/", HTTP_GET, mostraPagina);
  server.on("/led", HTTP_POST, cambiaLed);
  server.begin();

  Serial.print("Pagina pronta su http://");
  Serial.println(WiFi.softAPIP());
}

void loop() {
  server.handleClient();    // risponde a chi si collega
  delay(5);
}
```

4. Caricate e aprite il Monitor seriale: deve comparire `Pagina pronta su http://192.168.4.1`.

Notate il controllo in `cambiaLed()`: un server non deve **mai** fidarsi di ciò che riceve. Se qualcuno chiedesse il LED numero 50, il programma andrebbe a scrivere in una zona di memoria che non è sua.

## Fase 5: accendere i LED dal telefono

### In pratica

1. Nelle impostazioni Wi-Fi del telefono scegliete la rete `LED-Gruppo1` e inserite la password.
2. Il telefono avvisa che **non c'è Internet**. È giusto: scegliete di restare collegati.
3. Aprite il browser e scrivete `http://192.168.4.1`, con `http://`.
4. Premete **Accendi**: il LED si accende e il pulsante diventa *Spegni*.

La rete accetta di norma quattro dispositivi insieme. Più gruppi nella stessa stanza devono usare **nomi di rete diversi**.

> **Se non va:** se la pagina non si apre, spegnete i **dati mobili**: il telefono potrebbe usarli al posto di una rete senza Internet. Controllate anche che il browser non abbia cambiato `http` in `https`. Se la rete non compare, leggete il Monitor seriale. Se la pagina funziona ma il LED no, tornate alla fase 2.

## Fase 6: guardare la conversazione

### In pratica

1. Collegate un PC alla rete della scheda e aprite la pagina.
2. Premete **F12** e scegliete la scheda **Rete** (*Network*).
3. Premete un pulsante della pagina. Compaiono due righe: la **POST** a `/led`, con risposta **303**, e la **GET** della pagina, con risposta **200**.
4. Aprite la pagina anche dal telefono e accendete un LED dal PC. Il telefono **non** se ne accorge finché non ricaricate: in HTTP è sempre il browser a chiedere, il server non può avvisarlo da solo.

## Verifica finale

- [ ] Ogni LED ha la sua resistenza.
- [ ] La pagina si apre senza Internet e senza router.
- [ ] Ogni pulsante comanda il LED giusto.
- [ ] Ricaricando la pagina, lo stato mostrato corrisponde ai LED.
- [ ] Tutto funziona anche con la scheda alimentata da un caricatore.
- [ ] Sapete spiegare la differenza tra GET e POST.

## Per andare oltre

- **Provate voi:** aggiungete un quarto LED al pin `32`. Quante righe avete dovuto cambiare?
- **Tutti insieme:** aggiungete un pulsante *Accendi tutti* e uno *Spegni tutti*.
- **Un semaforo:** un pulsante avvia la sequenza verde, giallo, rosso.
- **Aggiornamento automatico:** aggiungete `<meta http-equiv="refresh" content="5">` nella parte `<head>`, così la pagina si ricarica ogni 5 secondi.
- **Sulla rete di casa:** usate `WiFi.begin()` come nel [progetto 8](08-pulsante-accendi-pc.md), così potete comandare i LED restando collegati al vostro Wi-Fi.

> [!WARNING]
> Restate sui LED. Non collegate **mai** lampade o apparecchi a 230 volt: la corrente di rete può uccidere.

## Documentazione

- [Espressif: API Wi-Fi](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html)
- [Espressif: esempi ufficiali di WebServer](https://github.com/espressif/arduino-esp32/tree/master/libraries/WebServer/examples)
- [MDN: i metodi di richiesta HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN: inviare dati con un form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data)
