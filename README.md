# 📊 Node-RED - Telegram Bot - Bitcoin Node Monitor

Un flusso Node-RED che monitora quotidianamente lo stato di salute di un nodo Bitcoin (Bitcoin Core + Electrs) su un server remoto (es. Odroid, Raspberry Pi) e invia un report riassuntivo tramite Telegram.

**Architettura:** Il progetto è pensato per una configurazione in cui **Node-RED e il nodo Bitcoin girano su due macchine fisiche o virtuali diverse** ma collegate alla stessa rete locale (LAN). La comunicazione tra le due macchine avviene in modo sicuro tramite SSH.

## 🚀 Funzionalità

Il flusso si attiva in automatico ogni mattina alle 08:00 (tramite un nodo cron) e raccoglie i seguenti dati tramite connessione SSH:

- **Monitoraggio Hardware:** Utilizzo CPU, utilizzo RAM, spazio su disco e temperatura della CPU.
- **Stato dei Servizi:** Verifica che i processi `bitcoind` ed `electrs` siano in esecuzione (`RUNNING` o `STOPPED`).
- **Statistiche Blockchain:** Calcola l'altezza del blocco attuale e fa una stima dei blocchi, dei giorni mancanti e della data esatta del prossimo halving.
- **Network Fees:** Interroga Bitcoin Core per stimare le commissioni di rete attuali in sat/vB (alta, media e bassa priorità).

## 🛠️ Prerequisiti

Per utilizzare questo flusso, hai bisogno di:
1. **Due macchine in rete locale:** Una con **Node-RED** installato e un'altra che fa da **Nodo Bitcoin** (es. un Odroid o Raspberry Pi).
2. Il modulo aggiuntivo **`node-red-contrib-telegrambot-plus`** installato nel tuo ambiente Node-RED.
3. Accesso **SSH basato su chiavi asimmetriche** (senza password) dal server Node-RED al nodo Bitcoin.
4. Un **Bot Telegram** attivo e il tuo **Chat ID** per ricevere i messaggi.

## ⚙️ Installazione e Configurazione

1. Copia il contenuto del file JSON del flusso.
2. In Node-RED, apri il menu in alto a destra, clicca su **Import** e incolla il codice.
3. **Aggiorna i parametri SSH:** 
   In tutti i nodi di tipo `exec` (quelli che eseguono i comandi bash), sostituisci:
   - `/percorso/della/tua/chiave_ssh` con il percorso reale della tua chiave privata.
   - `UTENTE@INDIRIZZO_IP` con le credenziali reali del tuo server (es. `admin@192.168.1.50`).
4. **Configura Telegram:**
   - Apri il nodo funzione chiamato **"Messaggio"** e sostituisci `123456789` con il tuo Chat ID reale.
   - Apri il nodo di configurazione del Bot Telegram e inserisci il Token fornito da BotFather.
5. Clicca su **Deploy** per salvare le modifiche.

## 💬 Comandi Interattivi (Bot Telegram)

Questo progetto include anche un secondo flusso opzionale (`interactive-flow.json`) che permette di interrogare il nodo on-demand direttamente da Telegram.

I comandi supportati dal Bot sono:
- `/nodo` : Restituisce istantaneamente l'utilizzo di CPU, RAM, Spazio su disco, Temperatura e lo stato dei servizi Bitcoin Core ed Electrs.
- `/blockchain` : Restituisce l'altezza del blocco attuale e la stima del tempo mancante al prossimo halving.
- `/fee` : Interroga la mempool del nodo per restituire le stime delle fee aggiornate (Alta, Media, Bassa priorità).
- `/tx <txid>` : Permette di cercare una specifica transazione e vederne lo stato di conferma e gli output, interrogando direttamente il proprio nodo. (Nota: per cercare transazioni storiche arbitrarie è necessario avere `txindex=1` nel proprio `bitcoin.conf`).