# Smart Irrigation

Questo progetto nasce per ottimizzare un impianto di irrigazione rendendolo smart.

## :sparkles: **Come nasce l'idea**

L'idea nasce dal poter gestire al meglio i programmi di irrigazione del giardino senza dover ogni volta andare fisicamente nel posto dove la centralina è stata installata per verificare i dettagli dei programmi e/o modificarli.

Con le tecnologie presenti ai giorni d'oggi risulta molto semplice sviluppare una centralina di controllo che sia controllabile da uno smartphone o da un qualsiasi dispositivo che si collega in rete.

## :pencil2: Schema

Ecco uno schema a blocchi che descrive il progetto:

![alt text](./Smart%20Home.png)

### Descrizione

Il progetto si suddivide in due macro blocchi, il primo, di controllo a basso livello delle pompe e dei sensori inerenti all'impianto di irrigazione. Il secondo, di controllo dei flussi e della gestione di un'interfaccia utente che possa guidare l'utente ad effettuare le proprie modifiche ai vari programmi nel modo più semplice possibile.

**:one: Blocco 1:**

Il controllo è eseguito da un [`Arduino Nano ESP32`](https://docs.arduino.cc/hardware/nano-esp32/), la scelta è stata fatta per la sua versatilità e per il fatto che predispone un modulo WiFi/Bluetooth integrato, inoltre occorreza un modulo che non consumasse molto.
Il modulo Arduino è fissato su di una carrier che integra i moduli come valvole e sensori già presenti nell'impianto in modo tale che possano essere gestiti dal micro.

**:two: Blocco 2:**

Il secondo blocco è compreso da una `Raspberry Pi4`, è stata preferita rispetto alla 5 per disponibilità e anche per il fatto che è più che sufficiente per gestire un server Angular.

## :link: **Vincoli tecnici:**

- Trasformatore già presente con output a 24VAC
- Elettro Valvole a 24 VAC
- Ingombro massimo centralina (14cm x 14cm)

## ToDo

Per un futuro potrebbe venire aggiunto uno schermo al `modulo 2` (Raspberry) per renderlo la centralina di casa dove possono essere controllate tutte la automazioni integrate con essa.

## Autori

<p align="left">
  <a href="https://github.com/matz-v">
    <img src="https://github.com//matz-v.png" width="80" style="border-radius:100%"/>
  </a>
  <a href="https://github.com/stebarile">
    <img src="https://github.com//stebarile.png" width="80" style="border-radius:100%"/>
  </a>
</p>
