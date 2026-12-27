# 9. Portale Wi-Fi dimostrativo

[← Tutti i progetti](../README.md)

![Progetto 9: Portale Wi-Fi dimostrativo](../assets/testate/09-portale-wifi.svg)

**Difficoltà:** intermedia · **Prerequisiti:** la fase 1 del [progetto 8](08-pulsante-accendi-pc.md) · **Da leggere prima:** [Concetti: Wi-Fi aperti e portali di accesso](../concetti/09-wifi-aperti.md)

## Che cosa realizzerete

Una rete Wi-Fi creata dall'ESP32. Chi si collega vede aprirsi una pagina che **sembra** un accesso, ma non lo è: toccandola compare la spiegazione di quello che sarebbe potuto succedere.

![Il telefono chiede un sito, ma il DNS dell'access point lo porta alla pagina del portale](../assets/portale-wifi.svg)

È una dimostrazione sulla sicurezza da mostrare a compagni, famiglie o visitatori. La pagina **non ha campi in cui scrivere** e il programma non registra nulla.

## Le regole, prima di iniziare

> [!CAUTION]
> Raccogliere credenziali altrui, anche per scherzo, è un reato. In questo progetto:
>
> - si lavora **solo con il permesso del tutor**, nel luogo concordato;
> - la rete si chiama `PCTO-DEMO`: **non usate** il nome di una rete, un'azienda o un servizio esistente;
> - **non aggiungete moduli**, loghi o pagine che imitano siti reali;
> - chi partecipa deve sapere, al più tardi nella pagina stessa, che è una dimostrazione;
> - finita la prova, la scheda si spegne.

## Cosa serve

- **Una scheda ESP32** e l'Arduino IDE già pronto. Nessun altro componente.
- **Un telefono** per le prove.

## Fase 1: creare la rete

Finora l'ESP32 si collegava a un Wi-Fi. Ora fa il contrario: diventa lui l'**access point**, assegna gli indirizzi e risponde ai telefoni.

### In pratica

Create uno sketch `prova_rete`:

```cpp
#include <WiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.softAP("PCTO-DEMO");         // senza password: rete aperta
  Serial.print("Rete creata, il mio IP è ");
  Serial.println(WiFi.softAPIP());
}

void loop() {}
```

Caricatelo e cercate `PCTO-DEMO` tra le reti del telefono. Collegatevi: il telefono avvisa che non c'è Internet, ed è giusto così. L'IP della scheda è `192.168.4.1`.

Notate quanto è stato facile. Il nome lo avete scelto voi e nessuno lo ha controllato: vale per **ogni** rete che vedete in giro.

## Fase 2: scrivere le pagine

Le pagine sono due, in HTML:

1. la **prima** ricorda un accesso Wi-Fi. I riquadri "Email" e "Password" sono solo disegnati: toccandoli non si apre la tastiera. In alto c'è sempre la scritta che è una dimostrazione;
2. la **seconda** spiega il rischio e come difendersi.

Stanno in un file separato, così il programma resta leggibile.

### In pratica

Create un nuovo sketch `portale_demo`. Con **⋯ → Nuova scheda** create `pagine.h` e scrivete:

```cpp
// R"HTML( ... )HTML" permette di scrivere un testo su più righe
const char STILE[] = R"HTML(<!DOCTYPE html>
<html lang="it"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dimostrazione PCTO</title>
<style>
body { font-family: sans-serif; margin: 0; background: #f4f1e6; color: #10231f; line-height: 1.5; }
header { background: #ffc145; padding: 12px; text-align: center; font-weight: bold; }
main { max-width: 420px; margin: auto; padding: 20px; }
.campo { border: 1px solid #55706a; border-radius: 8px; padding: 12px; margin: 12px 0; background: #fff; color: #55706a; }
.bottone { display: block; background: #1c3a33; color: #fff; text-align: center; padding: 14px; border-radius: 8px; text-decoration: none; }
</style></head><body>
<header>DIMOSTRAZIONE DIDATTICA PCTO</header><main>
)HTML";

const char PAGINA_ACCESSO[] = R"HTML(
<h1>Wi-Fi gratis!</h1>
<p>Per navigare accedi con il tuo account.</p>
<div class="campo">Email</div>
<div class="campo">Password</div>
<a class="bottone" href="/spiegazione">Accedi</a>
</main></body></html>
)HTML";

const char PAGINA_SPIEGAZIONE[] = R"HTML(
<h1>Avresti scritto la password?</h1>
<p><strong>Niente paura: qui non si poteva scrivere nulla e non abbiamo registrato niente.</strong></p>
<p>Questa rete è creata da una scheda da pochi euro. Il nome lo abbiamo inventato noi e nessuno lo ha controllato.
Un malintenzionato potrebbe mostrarti una pagina simile e tenersi i tuoi dati.</p>
<h2>Come difendersi</h2>
<ul>
<li>Chiedi al personale il nome esatto della rete.</li>
<li>Non scrivere in un portale la password di email, social o banca.</li>
<li>Se il browser avvisa di un problema con il certificato, fermati.</li>
<li>Per le cose importanti usa la rete del telefono.</li>
<li>Attiva la verifica in due passaggi.</li>
</ul>
<p>Ora scollegati e fai dimenticare al telefono la rete PCTO-DEMO.</p>
</main></body></html>
)HTML";
```

Potete cambiare testi e colori, ma non aggiungete elementi `<input>` o `<form>`: **è la loro assenza a rendere innocua la dimostrazione**.

## Fase 3: il portale

Servono due servizi che lavorano insieme:

- un **DNS** che risponde a qualsiasi nome con l'indirizzo della scheda. È lo stesso strumento del [progetto 6](06-dns-blocco-pubblicita.md), usato in un altro modo;
- un **server web** che consegna le due pagine e, per ogni altro indirizzo, risponde "vai alla pagina iniziale". È un **reindirizzamento**, codice 302.

### In pratica

Nella scheda principale di `portale_demo`:

```cpp
#include <WiFi.h>
#include <DNSServer.h>
#include <WebServer.h>
#include "pagine.h"

DNSServer dns;
WebServer server(80);       // 80 è la porta di HTTP

void invia(const char* pagina) {
  server.sendHeader("Cache-Control", "no-store");   // il telefono non la conserva
  server.send(200, "text/html", String(STILE) + pagina);
}

void setup() {
  Serial.begin(115200);
  WiFi.softAP("PCTO-DEMO");

  // "*" = qualsiasi nome; 53 è la porta del DNS
  dns.start(53, "*", WiFi.softAPIP());

  server.on("/", []() { invia(PAGINA_ACCESSO); });
  server.on("/spiegazione", []() { invia(PAGINA_SPIEGAZIONE); });
  server.onNotFound([]() {
    server.sendHeader("Location", "http://" + WiFi.softAPIP().toString() + "/");
    server.send(302, "text/plain", "");
  });
  server.begin();

  Serial.println("Portale pronto su http://" + WiFi.softAPIP().toString());
}

void loop() {
  server.handleClient();    // il DNS invece lavora da solo
  delay(5);
}
```

Caricate, fate dimenticare al telefono la rete precedente e ricollegatevi. Dopo qualche secondo la pagina si apre da sola oppure compare una notifica come *Accedi alla rete*. Toccate **Accedi** e leggete la spiegazione.

> **Se non va:** se non compare nulla, aprite il browser e scrivete `http://192.168.4.1`, con `http://`. Se nemmeno così si apre, spegnete i **dati mobili** durante la prova: il telefono potrebbe usarli al posto di una rete senza Internet. Anche una VPN o il *DNS privato* di Android possono impedire l'apertura automatica.

## Fase 4: osservare che cosa succede

### In pratica

Collegate un PC a `PCTO-DEMO` e fate tre prove.

1. **Il DNS risponde sempre la stessa cosa:**

   ```bash
   nslookup example.com
   nslookup un-nome-inventato.test
   ```

   Entrambi danno `192.168.4.1`, anche il nome che non esiste.

2. **HTTP viene deviato.** Aprite `http://example.com` in una finestra anonima: compare la vostra pagina.
3. **HTTPS non ci casca.** Aprite `https://example.com`: il browser mostra un errore.

Nella terza prova la nostra scheda non risponde affatto su HTTPS. Ma anche se lo facesse non avrebbe il certificato di `example.com`, e il browser avviserebbe. Ecco perché **non bisogna mai ignorare quell'avviso**.

## Fase 5: preparare la dimostrazione

Un buon progetto si sa anche raccontare. Preparate una presentazione di tre minuti.

### In pratica

1. Mettete accanto alla scheda un cartello: "Dimostrazione PCTO sulla sicurezza Wi-Fi. Nessun dato viene raccolto".
2. Chiedete a chi partecipa: "Vi fidereste di questa rete? Perché?".
3. Fatelo collegare e lasciategli leggere la seconda pagina.
4. Spiegate il ruolo del DNS e ciò che HTTPS protegge.
5. Ricordategli di **far dimenticare la rete** al telefono, poi spegnete la scheda.

La rete accetta pochi dispositivi insieme, di norma quattro: fate provare a turno.

## Verifica finale

- [ ] Collegandosi compare la prima pagina, da sola o aprendo `http://192.168.4.1`.
- [ ] Toccando "Email" e "Password" non si apre la tastiera.
- [ ] Il pulsante porta alla spiegazione.
- [ ] La scritta "dimostrazione" si vede in entrambe le pagine.
- [ ] Sapete spiegare perché HTTP viene deviato e HTTPS no.
- [ ] Finita la prova, la scheda è spenta.

## Per andare oltre

- **Provate voi:** aggiungete una terza pagina con un quiz fatto di soli link: ogni risposta porta alla sua spiegazione.
- **Più lingue:** aggiungete la versione inglese per i visitatori.
- **Confronto:** proteggete la rete con `WiFi.softAP("PCTO-DEMO", "una-password-lunga")` e osservate che cosa cambia sul telefono. Una password scritta su un cartello dimostra chi gestisce la rete?

## Documentazione

- [Espressif: API Wi-Fi](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html)
- [Espressif: esempi ufficiali di DNSServer](https://github.com/espressif/arduino-esp32/tree/master/libraries/DNSServer/examples)
- [MDN: basi di HTML](https://developer.mozilla.org/it/docs/Learn_web_development/Core/Structuring_content)
- [Garante privacy: sito ufficiale](https://www.garanteprivacy.it/)
