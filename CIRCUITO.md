# Circuito elettrico – Cucina: cappa + ventola di immissione

Risposte ai "PASSI DA FARE" del [readme](readme.md).

## 1. Il Sonoff Basic R2 è adatto?

**Sì**, con una sola avvertenza sull'ingresso della cappa (§3).

### Cosa si vede dalle foto

| Elemento | Dato rilevato | Note |
| --- | --- | --- |
| Scheda | **Sonoff Basic R2 V1.0, 2017-10-11** (PCB condiviso con la versione "RF R2") | Le piazzole `VCC RST C2D GND` e TP1-TP4 sul retro servono al chip RF, che qui non è montato |
| MCU | ESP8266 (QFN sul retro) | ESPHome: `esp8266`, `board: esp01_1m` |
| Flash | U6 **PN25F08B = 8 Mbit = 1 MB** | Basta per ESPHome e per l'OTA (con una configurazione snella) |
| Relè | Bobina pilotata da GPIO12, contatti 10 A | Commuta solo la **fase** della ventola |
| Pulsante | GPIO0 | Serve anche per entrare in programmazione |
| LED | GPIO13 (attivo basso) | LED di stato |
| J1 | 5 fori in colonna vicino al pulsante, quadrato in basso | Vedi §2 |
| Alimentazione | 230 V con alimentatore interno | Niente alimentatore esterno |

### GPIO liberi (il punto critico)

Il Sonoff Basic R2 non ha GPIO liberi "comodi". Le fonti non sono d'accordo sul quinto foro di J1: sulle prime Basic era GPIO14, su molte R2 non è collegato.

**Scelta: leggere la cappa su GPIO3 (RX)**, il pin RX di J1.

- GPIO3 non è un pin di strapping, quindi un segnale presente all'accensione non blocca l'avvio.
- Dopo il primo flash via cavo, gli aggiornamenti si fanno via OTA. La seriale non serve più e in ESPHome si disattiva il logger su UART (`logger: baud_rate: 0`).
- Durante la programmazione via cavo, **il circuito della cappa va scollegato da RX**.
- Se il quinto foro risultasse collegato a un GPIO (prova di continuità verso il piedino dell'ESP), si può usare quello e lasciare RX libero. Non è indispensabile.

Le altre richieste sono coperte senza altro hardware:

| Requisito | Come |
| --- | --- |
| Ventola accesa se cappa accesa | Ingresso GPIO3 (§3) |
| Ventola accesa se è accesa la ventola del bagno | Via rete: stato di `bagno` letto da HA (`platform: homeassistant`), oppure direttamente da ESP a ESP con `packet_transport` UDP (si modifica anche `bagno.yaml`). Da decidere quando si scrive il firmware |
| Accensione manuale da HA | Switch template esposto all'API |
| IP statico 192.168.20.22 | `wifi: manual_ip` (come `bagno.yaml`, che usa .21) |

## 2. Collegamento al programmatore (backup e primo flash)

> ⚠️ **Il Sonoff deve essere STACCATO dalla 230 V** per tutta la durata del collegamento al programmatore. Non collegare mai insieme la rete e la USB.

Il programmatore è quello di `test-esp32`: Adafruit CP2102N Friend + AMS1117 3,3 V, connettore J2 sulla millefori. **Con il Sonoff TX e RX vanno incrociati**: RX0 del programmatore (G24) va al TX del Sonoff, TX0 (H24) al RX. Verificato sul campo il 27/11/2026: il flash funziona solo così, e la prova del ponticello ha confermato che il 2° foro di J1 è RX (GPIO3). La nota "già incrociati" di `test-esp32` non vale per questo collegamento.

### Piedinatura di J1 (Sonoff visto dal lato componenti, pulsante in basso)

```text
            ┌──────────────────────────────┐
            │   ○  5° foro  (non usare)    │  ← il più lontano dal pulsante
            │   ○  GND                     │
            │   ○  TX   (GPIO1)            │
            │   ○  RX   (GPIO3)            │
            │   □  3V3  (pad quadrato)     │  ← il più vicino al pulsante
            │                              │
            │  [PULSANTE]   U6   LED       │
            └──────────────────────────────┘
```

**Verifica prima di collegare** (multimetro in continuità, scheda staccata da tutto):

1. Pad quadrato di J1 ↔ piazzola **VCC** sul retro (vicino a `RST C2D GND`): deve suonare. È il 3V3.
2. Quarto foro ↔ piazzola **GND** sul retro: deve suonare.
3. Se uno dei due controlli non torna, fermati e rifai la mappatura: un 3V3 sul pin sbagliato può danneggiare l'ESP.
4. RX e TX non si verificano così, ma scambiarli non fa danni: esptool non si connette (`No serial data received`) e basta invertire i due fili.

> L'ordine 3V3-RX-TX-GND viene dalla documentazione Tasmota delle Basic, non dalle scritte del PCB (nelle foto non si leggono). Per questo le verifiche 1 e 2 vanno fatte.

Salda in J1 una strip maschio a 4 pin (passo 2,54 mm). Il quinto foro resta vuoto.

### Fili

| J2 programmatore | Segnale | Sonoff J1 |
| --- | --- | --- |
| E24 | 3V3 | 3V3 (quadrato) |
| F24 | GND | GND |
| G24 | RX0 | **TX** (3° foro) |
| H24 | TX0 | **RX** (2° foro) |
| I24 | EN | *non collegato* |
| J24 | IO0 | *non collegato* (si usa il pulsante del Sonoff) |

```text
 PROGRAMMATORE (J2)                SONOFF BASIC R2 (J1, ordine fisico)
 ┌──────────────┐                  ┌───────────────────────────┐
 │              │                  │  ○  5° foro  (libero)     │
 │ F24  GND  ───┼──────────────────┼─ ○  GND                   │
 │ G24  RX0  ───┼──────────────────┼─ ○  TX                    │
 │ H24  TX0  ───┼──────────────────┼─ ○  RX                    │
 │ E24  3V3  ───┼──────────────────┼─ □  3V3  (pad quadrato)   │
 │ I24  EN       (libero)          │                           │
 │ J24  IO0      (libero)          │  [PULSANTE] ← GPIO0 a GND │
 └──────────────┘                  └───────────────────────────┘
       fili Dupont corti (< 10 cm); i fili si incrociano
       perché su J2 l'ordine è diverso da quello di J1
```

L'AMS1117 del programmatore regge i picchi del Wi-Fi dell'ESP8266 (circa 350 mA). Il relè con ogni probabilità non scatta a 3,3 V: è normale.

### Entrare in modalità download

Con la USB già collegata e la porta agganciata a WSL (`usbipd attach`):

1. Stacca il filo **3V3**.
2. Tieni premuto il **pulsante** del Sonoff.
3. Ricollega il filo 3V3, aspetta 1-2 secondi e rilascia il pulsante.

Così la porta seriale non sparisce da WSL, come succederebbe staccando la USB.

### Backup del firmware originale

```bash
mkdir -p backup && cd backup

# 1. verifica: deve rispondere ESP8266 e "Detected flash size: 1MB"
esptool --chip esp8266 --port /dev/ttyUSB0 flash_id

# 2. lettura completa (1 MB = 0x100000), due volte
esptool --chip esp8266 --port /dev/ttyUSB0 --baud 115200 read_flash 0 0x100000 sonoff_basic_r2_originale.bin
esptool --chip esp8266 --port /dev/ttyUSB0 --baud 115200 read_flash 0 0x100000 sonoff_basic_r2_verifica.bin

# 3. le due letture devono essere identiche
sha256sum sonoff_basic_r2_*.bin
```

Rientra in download (passi 1-3) prima di ogni comando: dopo ogni operazione esptool riavvia il chip.

- Se gli hash sono diversi, la lettura è instabile: accorcia i fili e riprova.
- Il backup contiene le credenziali eWeLink e il Wi-Fi di casa: **non va su git** (`backup/` e `*.bin` sono in `.gitignore`). Tienine una copia fuori dal PC.
- Per ripristinarlo: `esptool --chip esp8266 --port /dev/ttyUSB0 write_flash 0x0 sonoff_basic_r2_originale.bin`.

Il primo flash di ESPHome si fa con lo stesso collegamento (`esphome run cucina.yaml --device /dev/ttyUSB0`); i successivi via OTA.

## 3. Collegamento ai fili del pulsante della cappa

### Misure

| Misura | Risultato | Significato |
| --- | --- | --- |
| Tensione a vuoto, cappa accesa | 1,64 V AC | Tensione **fantasma** (accoppiamento capacitivo letto dai 10 MΩ del multimetro) |
| Tensione con 1 kΩ e 470 Ω, cappa accesa | 0 V, la cappa continua a funzionare | Non c'è nessuna sorgente reale e nessuna elettronica legge quei fili |
| Resistenza tra i due fili, cappa spenta | **8 Ω** | Contatto chiuso (gli 8 Ω sono fili e contatto) |
| Resistenza tra i due fili, cappa accesa | aperto | Contatto aperto |
| Resistenza tra i fili e L / N | aperto | Il contatto non è collegato alla rete |
| Resistenza tra i fili e terra (PE) | la cappa non ha il filo di terra | Nessun vincolo in più |

**Conclusione:** quei due fili sono un **polo libero dell'interruttore**, un contatto pulito normalmente chiuso: **chiuso = cappa spenta, aperto = cappa accesa**. Non serve prelevare niente dalla cappa: il Sonoff legge il contatto come se fosse un pulsante, con una sua piccola corrente. Lo schema con il 4N25 alimentato dal pulsante (la prima versione di questa sezione) è scartato.

Il polo accanto dello stesso interruttore porta 230 V. Per questo i fili del contatto vanno sempre trattati come vicini alla rete.

### Verifica: l'alimentatore del Sonoff è isolato dalla rete?

La scelta tra variante A e variante B dipende da questo. Con il Sonoff **staccato da tutto** (rete e programmatore), multimetro in **prova diodi** e poi in **Ω**:

| Puntale rosso | Puntale nero | Poi inverti i puntali |
| --- | --- | --- |
| GND di J1 (4° foro dal pad quadrato, oppure la piazzola **GND** sul retro) | morsetto **L IN** | ✓ |
| GND di J1 | morsetto **N IN** | ✓ |

- **Sempre "OL" / aperto** in tutte e quattro le misure: l'alimentatore (quello col trasformatorino giallo) è isolato → **variante A**.
- **Qualsiasi lettura** (una caduta di 0,4-0,7 V in prova diodi, o una resistenza finita): GND è collegato alla rete → **variante B**.

> **Esito (27/11/2026):** OL in tutte le misure tra GND di J1 e L IN / N IN → alimentatore isolato → **si usa la variante A**.

### Variante A – collegamento diretto (Sonoff isolato) ✅ SCELTA

```text
   SONOFF (J1)                                 INTERRUTTORE CAPPA
                                               (polo libero, NC)
   3V3 ──[10k] R2──┐
                   │
   RX / GPIO3 ─────┼──[1k] R1──── filo A ────────o──┐
                   │                                 /   chiuso = cappa spenta
                 ═╪═ C1 100 nF                     o──┘   aperto = cappa accesa
                   │                                │
   GND ────────────┴──────────── filo B ────────────┘
```

- **Cappa spenta** (contatto chiuso): GPIO3 è a circa 0,3 V (partitore 10k / 1k) → **basso**.
- **Cappa accesa** (contatto aperto): R2 porta GPIO3 a 3,3 V → **alto**.
- **Filo interrotto**: viene letto come "cappa accesa", quindi la ventola resta accesa. È l'errore meno grave e si vede subito in HA.
- R1 limita la corrente se il cavo raccoglie disturbi. C1 (vicino al pin) li filtra. Il firmware aggiunge un antirimbalzo di 50-100 ms.
- Corrente nel contatto: 0,3 mA. Gli 8 Ω sono ininfluenti.

### Variante B – isolata (Sonoff non isolato) – non necessaria, tenuta per riferimento

Se GND del Sonoff è collegato alla rete, i fili verso l'interruttore sarebbero anche loro a potenziale di rete. Allora il contatto si alimenta con un **piccolo alimentatore isolato** e passa attraverso un **4N25**.

```text
  LATO CONTATTO (isolato)                 ┊  LATO SONOFF
                                          ┊
  L ──┐   ┌──────────┐                    ┊   3V3 ──[10k] R2──┐
      ├───┤ HLK-PM01 │ +5V ──[1k] R3──┐   ┊                   │
  N ──┘   │   5 V    │                │   ┊                   │
          │          │        ┌───────┴──┐┊                   │
          │          │        │1 A    C 5├┊───────────────────┼──► RX / GPIO3
          │          │        │  4N25    │┊                 ═╪═ C1 100 nF
          │          │        │2 K    E 4├┊──────┐            │
          │          │        └───────┬──┘┊      └────────────┴──► GND
          │          │                │   ┊
          │          │ -5V ──┐   filo A
          └──────────┘       │        │
                             │       o─┐  contatto (NC)
                             │          /
                             └─ filo B o─┘
```

- **Cappa spenta** (contatto chiuso): circa 3,8 mA nel LED, il transistor conduce → GPIO3 **basso**.
- **Cappa accesa** (contatto aperto): LED spento → GPIO3 **alto**.
- Logica identica alla variante A: **il firmware è lo stesso**.
- L'HLK-PM01 (34 × 20 × 15 mm) non entra nel contenitore del Sonoff: serve una scatoletta di derivazione accanto.

### Montaggio

- R1, R2 e C1 (più 4N25 e R3 nella variante B) su un pezzetto di millefori. Nella variante A ci stanno nello spazio libero vicino al morsetto J4 del Sonoff.
- **Cavo verso l'interruttore: bipolare con isolamento 300/500 V** (es. H05V-K o H05VV-F 2 × 0,5 mm²). Passa dentro la cappa vicino ai fili del motore, e il polo accanto del contatto è a 230 V.
- Il filo verso GPIO3 va con un connettore Dupont: per riprogrammare via cavo si stacca, altrimenti il contatto chiuso disturba la seriale. GPIO3 non è un pin di boot, quindi a funzionamento normale il contatto chiuso all'accensione non dà problemi.

## 4. Collegamenti a 230 V (riepilogo)

```text
  L rete ──► L IN  ┌──────────────┐  L OUT ──► L VENTOLA
                   │ SONOFF BASIC │
  N rete ──► N IN  │      R2      │  N OUT ──► N VENTOLA
                   └──────────────┘
  PE rete ─────────────────────────────────► PE VENTOLA (fuori dal Sonoff)
```

Il Sonoff Basic regge 10 A: una ventola di immissione (decine di W) è molto sotto il limite.

## 5. Componenti: cosa hai e cosa manca

Confronto con la [distinta](https://docs.google.com/spreadsheets/d/1OpsA7tAJAoYbWopAo4tnZ5mDZklcUg7fZECQCUerz1k/edit).

| Componente | Uso | In distinta |
| --- | --- | --- |
| Sonoff Basic R2 | MCU + relè + alimentazione | ✅ |
| Programmatore CP2102N Friend + AMS1117 | Backup e primo flash | ✅ (millefori di `test-esp32`) |
| Resistenze 10 kΩ e 1 kΩ | R2, R1 (e R3 nella variante B) | ✅ |
| Condensatore ceramico 100 nF | C1 | ✅ |
| 4N25 (o 4N35) | Solo variante B | ✅ entrambi |
| HLK-PM01 5 V | Solo variante B | ⚠️ in distinta ce n'è uno: verifica che non sia quello del bagno |
| Strip maschio 2,54 mm (4 pin) | J1 del Sonoff | ❓ non in distinta |
| Fili Dupont femmina-femmina | Programmatore ↔ Sonoff | ❓ non in distinta |
| Millefori (pezzetto) | Circuito opto | ❓ non in distinta (usata in `test-esp32`) |
| Cavo bipolare 300/500 V (es. H05VV-F 2 × 0,5 mm²) | Sonoff → interruttore della cappa | ❓ |
| Guaina termorestringente | Isolamento | ❓ |

**Elettronica: hai già tutto.** Restano da controllare solo i materiali di consumo segnati con ❓, che di solito sono nel cassetto.
