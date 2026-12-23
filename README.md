# E.V. — Alpha 1.2.2 · Silk Spectrum
Progetto originale: React/TypeScript, FastAPI/MongoDB, shell Android Kotlin e Windows Electron.
Questa revisione indipendente conserva il progetto, le route, i dati e i moduli originali; aggiunge il nuovo nucleo visivo e provider diretti.

## Anteprima con chat locale (senza API o account)
Con Python installato, fai doppio clic su **AVVIA-ANTEPRIMA.bat**: il browser apre il nucleo già compilato. In alternativa, per modificare e ricompilare il sorgente, installa Node.js compatibile con Vite 8 e usa PowerShell nella cartella estratta:
```powershell
cd frontend
npm ci
npm run dev
```
Apri **http://127.0.0.1:3000/anteprima**. Puoi provare tutti gli stati del ragno, compreso In voce.
Il comando AVVIA-ANTEPRIMA.bat apre la chat locale sulla porta 8769. Il pulsante Ascolta Velvet originale riproduce il campione WAV approvato; non è il motore conversazionale. La modalità npm run dev offre invece solo l’anteprima grafica.
Stato In voce nell'anteprima simula l'animazione. Nel progetto reale si accende quando parte il playback.
Le animazioni rispettano le preferenze di movimento ridotto. Il nucleo presenta anelli concentrici, ragnatele sottili e filamenti rossi su canvas, animati a circa 30 FPS solo durante voce, ascolto ed elaborazione; il canvas si ferma quando non visibile. In riproduzione vocale il livello è ancora stimato dal motore esistente, non misurato dal segnale audio. Il menu nella schermata principale consente di raggiungere tutti gli strumenti. Su smartphone il nucleo usa una dimensione responsiva.

## Avvio completo su Windows
Prerequisiti: Python 3.11/3.12, Node.js compatibile con Vite 8, MongoDB (installato localmente oppure Docker Desktop), account Clerk personale per proteggere l'app.
1. Da root, avvia MongoDB se usi Docker: `docker compose up -d mongo`.
2. Copia `backend/.env.example` in `backend/.env`; configura le tue chiavi Clerk e l'indirizzo email verificato autorizzato in OWNER_EMAILS. Crea una tua applicazione Clerk con email/password. Non disabilitare l'autenticazione.
3. In PowerShell, apri il backend:
```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 8001
```
4. In un secondo terminale, dalla cartella del progetto:
```powershell
cd frontend
npm ci
npm run dev
```
5. Apri **http://127.0.0.1:3000/**, accedi con il tuo account personale. Per l'anteprima senza login usa /anteprima.
6. Apri Provider AI, scegli il modello e premi Test.

## Motori AI e voce
- Chat locale: installa Ollama, esegui `ollama pull qwen2.5:3b` (oppure un modello già presente); avvia Ollama. Nel backend imposta OLLAMA_BASE_URL=http://127.0.0.1:11434 e OLLAMA_MODEL=qwen2.5:3b. Scegli Ollama nell'interfaccia. Non esporre direttamente Ollama su Internet. L'endpoint locale è consentito solo se dichiarato dall'operatore nel backend.
- OpenAI, Anthropic, Gemini: chiavi personali nel backend; nessuna chiave universale, nessuna chiave nel browser. I modelli disponibili dipendono dal tuo account e vanno verificati con Test. Le chiamate cloud possono avere costi.
- Sintesi e trascrizione: OpenAI diretto, oppure sintesi nativa tramite fal.ai con FAL_KEY. La voce di anteprima usa il sistema locale. I servizi cloud sono opzionali ma le loro funzioni richiedono credenziali.
- Studio: immagini via Gemini, audio/video via fal.ai; richiedono i rispettivi account.
- Gmail/Calendar: OAuth Google personale. Abilita le rispettive API e ottieni refresh token con scope minimi (Gmail readonly e Calendar events); configura GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GMAIL_REFRESH_TOKEN, GCAL_REFRESH_TOKEN. Il progetto non include una nuova procedura guidata OAuth.
- Telegram: configura TELEGRAM_BOT_TOKEN e APP_URL (indirizzo HTTPS pubblico del backend), poi usa il flusso di configurazione. Il webhook deve avere il proprio segreto.
- La route cron per email esiste ancora, ma devi configurare uno scheduler esterno con WEBHOOK_CRON_SECRET. Nessuna schedulazione automatica di terzi è inclusa.
- I dati del precedente server non sono nello ZIP: per recuperarli serve un backup MongoDB autorizzato.

## Distribuzione
`cd frontend; npm ci; npm run build` crea dist. Servi i file statici con fallback SPA e inoltra /api al backend FastAPI sullo stesso dominio HTTPS. Non pubblicare il backend o MongoDB senza protezioni. Configura Clerk, callback, CORS_ORIGINS, APP_URL e i segreti direttamente nel tuo hosting.

Android e Windows sono ancora i wrapper originali: non sono un motore IA autonomo. Android richiede un URL HTTPS del tuo deployment (`-PevUrl=https://...`); configura la variabile GitHub EV_URL prima di avviare Build E.V. Android APK. Windows usa la variabile EV_URL, altrimenti http://127.0.0.1:3000. Per Windows remoto configura EV_URL con il dominio HTTPS. Vedi android/README.md. Le chiavi API non vanno negli APK, EXE, repository o workflow. La vecchia chiave di firma Android è mantenuta esclusivamente per compatibilità con gli aggiornamenti originali: conserva questo archivio privatamente e proteggi la chiave prima di pubblicare il repository.

## Controlli
Frontend: `npm run build`. Backend: `python -m compileall -q backend` dalla root, oppure test unitari dalla cartella backend con `python -m unittest test_provider_adapters`. I test end-to-end richiedono MongoDB, Clerk e provider reali. I wrapper nativi richiedono build su Windows/Android.

## Alpha 1.2 — Voce Velvet 3.4 (locale)
Questa versione deriva dallo ZIP Silk Spectrum con cerchi rotanti. L'anteprima
riproduce il campione approvato (primi 10 secondi esatti). In chat, Velvet usa Chatterbox Multilingual 0.1.6 con questo campione
come riferimento acustico; non è lo stesso modello generativo che ha creato l'anteprima,
quindi timbro, ritmo e pronuncia possono differire. Il modello non è incluso.

Windows, prima installazione:
1. Installa Python 3.11 a 64 bit (con launcher py), se non presente.
2. Dalla cartella estratta, esegui INSTALLA-VOCE-VELVET.bat. L'ambiente .velvet-venv
   è separato dal backend. Servono Internet e spazio su disco per pacchetti e pesi.
3. Esegui AVVIA-VOCE-VELVET.bat e lascia aperto il terminale.
4. Avvia il backend e frontend come spiegato sopra. Apri Impostazioni > Voce,
   seleziona Velvet 3.4 · locale, salva e premi Ascolta la voce. Nelle nuove
   configurazioni Velvet è la voce predefinita. Le preferenze esistenti sono preservate.
5. Il primo testo richiede il download e il caricamento dei pesi del modello.
   Se il terminale indica CUDA, viene usata la GPU; altrimenti CPU. Su CPU
   le risposte possono essere lente. Per forzare CPU in PowerShell:
   `$env:VELVET_DEVICE="cpu"` prima di avviare il worker.
6. La sintesi locale non richiede chiavi API né abbonamenti. La trascrizione,
   la chat cloud e gli altri servizi mantengono le configurazioni originali.

Il worker ascolta solo 127.0.0.1:8766. Non esporre questa porta a Internet.
Per Android/Windows remoto, avvia worker e backend sullo stesso server e usa
l'app con il normale URL HTTPS protetto. Se il PC/server è spento, questa
voce non è disponibile. Il motore selezionato non ripiega su un timbro diverso
quando Velvet fallisce: il testo resta leggibile e viene segnalato l'errore.
Italiano e inglese usano lo stesso riferimento, in base alla lingua impostata.
Il passaggio di lingua all'interno della stessa frase dipende dal modello.
Il controllo velocità è applicato al parlato generato. Il campo stile vocale
testuale agisce sui precedenti motori, mentre Velvet trae il timbro dal campione.

Sorgente e licenza Chatterbox: https://github.com/resemble-ai/chatterbox
Pacchetto fissato: https://pypi.org/project/chatterbox-tts/0.1.6/

## Alpha 1.2.2 - Chat vocale locale e transizioni
Avvia AVVIA-ANTEPRIMA.bat: la schermata locale apre http://127.0.0.1:8769/anteprima
e offre un vero campo di chat. Avvia Ollama e assicurati che `ollama list` contenga
qwen2.5:3b o qwen3:4b. Se necessario, esegui `ollama pull qwen2.5:3b`.
Il server usa solo Ollama su loopback, senza autenticazione cloud, senza cronologia
persistente, senza strumenti esterni. Non espone questa modalità in rete.
Ascolta Velvet originale riproduce il WAV a 48 kHz stereo esatto dei primi dieci
secondi della 3.4 approvata. Non usa Chatterbox né la voce del browser.
La voce automatica della chat locale è attiva per impostazione predefinita. Il
testo compare appena ricevuto da Ollama; poi Velvet genera l'audio. La voce
usa il motore Chatterbox locale, non la registrazione fissa. Il timbro generato
può differire dal campione Velvet originale. Nessuna voce di sistema sostitutiva.
Per attivarla:
1. Se non hai Python 3.11 a 64 bit, installalo. Se usi Python Install Manager
   puoi provare `py install 3.11`, poi `py -3.11 --version`.
2. Esegui INSTALLA-VOCE-VELVET.bat nella nuova cartella. Se avevi già installato
   il motore Velvet nella 1.2.1, puoi invece avviare AVVIA-VOCE-VELVET.bat da
   quella cartella (non spostare l'ambiente virtuale).
3. AVVIA-ANTEPRIMA.bat avvia automaticamente Velvet se installato nella nuova
   cartella, oppure riutilizza il worker locale già attivo sulla porta 8766.
   Lascia aperti i terminali. Il primo avvio può scaricare i pesi e richiedere
   alcuni minuti. Il testo rimane disponibile in caso di errore.
4. Scrivi un messaggio; se il browser blocca l'audio automatico, premi Riproduci
   audio. Puoi disattivare Voce automatica o usare Leggi ultima risposta.
   Annulla voce interrompe l'attesa nell'interfaccia, ma una generazione già
   avviata nel worker deve terminare prima di accettarne una nuova.
5. Le animazioni mantengono la fase degli anelli e dissolvono gradualmente
   colori, ragnatele e filamenti. Durante il parlato l'ampiezza segue il
   segnale audio se il browser supporta Web Audio; altrimenti è stimata.
   Rimane il supporto alle preferenze di movimento ridotto.
Per le altre funzioni apri l'app completa, seguendo la configurazione precedente.
# EV.1.5.-Alpha
