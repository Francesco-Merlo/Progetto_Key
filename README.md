#Keylogger


## Come funziona

Lo script è un keylogger software multi-funzione scritto in Python. All'avvio
esegue tre raccolte "one-shot" e poi avvia un listener di tastiera in
background:

    main()
     ├── system_info()   → info CPU, architettura, OS, versione → file `system`
     ├── get_ip()        → IP locale + pubblico (ipify) → file `ip.txt`
     ├── screenshot()    → cattura schermo → file `screenshot.png`
     └── keyboard.Listener(on_press=handle_keys)
                          → cattura tasti → file `keys.txt`

### Cattura dei tasti
`pynput.keyboard.Listener` installa un hook di input a livello di sistema e
richiama `handle_keys` a ogni pressione di tasto, indipendentemente
dall'applicazione in primo piano. I tasti stampabili vengono letti da
`key.char`; i tasti speciali (invio, spazio, shift…) da `str(key)`; i tasti
senza carattere vengono ignorati. Ogni tasto viene scritto in append su
`keys.txt`, uno per riga.

### Registrazione audio
`microphone()` apre lo stream del microfono con `pyaudio` (16 bit, mono,
44100 Hz, chunk 1024) e registra 5 secondi, poi salva i frame in `output.wav`
tramite il modulo `wave`. Nel codice attuale la funzione è definita ma non
viene chiamata dal `main`.

### Screenshot
`pyautogui.screenshot()` cattura lo schermo e lo salva come `screenshot.png`.

### IP e info di sistema
`get_ip()` risolve l'IP locale con `socket` e interroga `api.ipify.org` per
l'IP pubblico; `system_info()` raccoglie i dati con il modulo `platform`.
Entrambi scrivono su file di testo.

### File prodotti
Tutti i file vengono creati nella **current working directory** (cartella da
cui si lancia lo script), non nella cartella del codice:

| File             | Contenuto                          | Generato da          |
|------------------|------------------------------------|----------------------|
| `keys.txt`       | tasti premuti, uno per riga        | listener tastiera    |
| `output.wav`     | 5 s di audio dal microfono         | `microphone()`       |
| `screenshot.png` | cattura dello schermo              | `screenshot()`       |
| `ip.txt`         | IP locale e pubblico               | `get_ip()`           |
| `system`         | info OS/hardware                   | `system_info()`      |

### Come si ferma
Il listener di `pynput` può assorbire `Ctrl+C` su alcune piattaforme.
Metodi affidabili: tasto **ESC** come kill switch (`handle_keys` ritorna
`False`), thread `daemon=True` con loop `while listener.running` nella main
thread, oppure terminazione del processo dall'esterno (`pkill` / `taskkill`).

> ⚠️ Progetto a scopo didattico e di ricerca sulla sicurezza. Usare solo su
> macchine proprie o con consenso esplicito dell'utente. L'uso su sistemi
> altrui integra i reati di accesso abusivo (art. 615-bis c.p.) e
> intercettazione illecita (art. 617-sexies c.p.) e viola il GDPR.
