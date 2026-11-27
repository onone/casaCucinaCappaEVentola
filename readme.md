Il progetto mira a controllare lo stato di accensione della cappa in cucina e  controllare un altra ventola per l'immissione di aria  all'interno della cucina.
Ho homeassistant quindi voglio utilizzare espHome.

# HARDWARE
## CAPPA
ho collegato due fili al pulsante switch per l'accensione. 
A cappa spenta è a contatto chiuso.
Ho misurato la tensione ai capi:
- a cappa spenta misuro 0V
- a cappa accesa, misuro 1,64 v AC con frequenza 50Hz
## MICRO CONTROLLORE
Punto a riusare e riprogrammare un Sonoff Basic R2, trovi le foto qui: sonoffBasicR2/foto.
Voglio salvare il firmware originale per non perderlo.
Per programmarlo utilizzerò la scheda già utilizzata in questo progetto: \\wsl.localhost\Ubuntu-24.04\home\federico\projects\fslepko@gmail.com\test-esp32


# LOGICA DI FUNZIONAMENTO
Il micro controllore deve interagire con un altro progetto/microcontrollore: \\wsl.localhost\Ubuntu-24.04\home\federico\projects\fslepko@gmail.com\casaBagnoVentolaTermoarredo.
Lo scopo è quello di accendere la ventola collegata al rele del sonoff se è accesa la cappa o è accesa la ventola del bagno.
Assegnarei al sonooff l'ip statico 192.168.20.22.
Inoltre deve essere possibile accendere la ventola "manualmente" da dentro home assistant.

# PASSI DA FARE
- [x] verificare se il sonoff può essere utilizzato per questo progetto → [CIRCUITO.md §1](CIRCUITO.md#1-il-sonoff-basic-r2-è-adatto)
- [x] fornire uno schema elettrico di come collegare il sonoff al programmatore → [CIRCUITO.md §2](CIRCUITO.md#2-collegamento-al-programmatore-backup-e-primo-flash)
- [x] fornire uno schema elettrico di come collegare il sonoff ai due fili del pulsante della cappa → [CIRCUITO.md §3](CIRCUITO.md#3-collegamento-ai-fili-del-pulsante-della-cappa)
- [x] verificare tra i componenti elettronici in mio possesso ho tutto quello che serve → [CIRCUITO.md §5](CIRCUITO.md#5-componenti-cosa-hai-e-cosa-manca)
- [x] prova di carico sui fili del pulsante della cappa (CIRCUITO.md §3): 0 V sotto carico, il pulsante non può alimentare l'optoisolatore
- [x] capire che contatto è quello del pulsante: polo libero NC (8 Ω chiuso = cappa spenta, aperto = accesa), isolato da L e N
- [x] misurare isolamento GND Sonoff ↔ L/N: sempre OL → variante A (collegamento diretto); la cappa non ha terra
- [x] backup del firmware originale: `backup/sonoff_basic_r2_originale.bin` (1 MB, ESP8266EX, MAC b4:e6:2d:33:6b:e8), sha256 `b54ce414c99f9c287625949b5c3952912569ea3a0a01ad573f5d2c47529d8fe3`, verificato con doppia lettura
- [x] firmware ESPHome: [esphome/cucina.yaml](esphome/cucina.yaml) (compila: flash 437 kB su 1 MB, OTA ok); stato ventola bagno ricevuto direttamente via UDP (`packet_transport`), aggiunto il provider in `casaBagnoVentolaTermoarredo/esphome/bagno.yaml`
- [x] aggiornare "bagno" via OTA ("Bagno raggiungibile" = ON in cucina)
- [x] primo flash della cucina via cavo (con l'esptool di sistema v4 e `firmware.factory.bin`; i prossimi via OTA)
- [x] prova a banco: ponticello RX-GND → "Cappa accesa" e "Ventola" seguono il contatto; pulsante → "Ventola manuale"
- [x] prova del collegamento col bagno: ventola del bagno accesa/spenta → "Ventola" in cucina segue in 1-3 s (packet_transport UDP)
- [ ] prova del relè a 230 V (Sonoff chiuso, senza programmatore)
- [ ] costruire il circuito della cappa (CIRCUITO.md §3, variante A) e installare
