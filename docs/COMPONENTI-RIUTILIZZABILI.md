# Inventario dei componenti riutilizzabili — MATITA — alfabetizzazione iniziale

Analisi 2026-12-01 sul ramo main all'origine della PR. Documento di orientamento al riuso, non piano di implementazione approvato. Nessuna modifica runtime.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario.

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| MA01 | [src/curriculum.mjs](../src/curriculum.mjs) | LEVELS, LESSONS, personalizedItems, validateCurriculum (import verificato) | Sillabo graduato e personalizzazione di esempi | Corsi di alfabetizzazione e italiano L2 | D/A: contenuti specifici; validare progressione e prerequisiti |
| MA02 | [src/engine.mjs](../src/engine.mjs) | shuffle, makeChoices | Distrattori unici e ordine mescolato con random iniettato | Quiz e riconoscimento | P/A: verificare plausibilità e distribuzione; separare dal corpus specifico |
| MA03 | [src/engine.mjs](../src/engine.mjs) | makeActivities, checkChoice | Genera attività da lezione e valuta risposte chiuse | Percorsi di pratica adattabili | E/A: dipende da curriculum e pictograms; non importare pool italiano per altre lingue |
| MA04 | [src/engine.mjs](../src/engine.mjs) | scoreSession | Riepiloga evidenze delle sessioni | Avanzamento orientativo e ripetizione | E/B: soglie didattiche da tarare; non certifica competenze |
| MA05 | [src/pictograms.mjs](../src/pictograms.mjs) | PICTOGRAMS, pictureActivitiesFor, validatePicturePractice | Associazione immagini, significati, audio e frasi | Apprendimento con supporto visivo | E/A: dati e SVG separabili; controllare licenze e accessibilità |
| MA06 | [src/app.mjs](../src/app.mjs) | readStage, notebookStage | Lettura prima dell'aiuto audio e alternanza fra schermo e quaderno | Pratica manuale e recupero attivo | E/A: completamento cartaceo autodichiarato distinto da verifica del docente |
| MA07 | [src/app.mjs](../src/app.mjs) | activeSave, makeSession, resume, finish | Ripresa locale e registrazione sessioni | Percorsi autonomi su smartphone | E/B: namespace, schema, validazione e conservazione dati |
| MA08 | [src/app.mjs](../src/app.mjs) | teacherView, exportProgress, clearProgress | Storico, revisione manuale e export JSON | Revisione formativa locale | E/B: area locale non protetta; non usarla come autenticazione; minimizzare dati |
| MA09 | [src/neural-audio.mjs](../src/neural-audio.mjs) | createNeuralPlayer, prepare, play, stop, available | MP3 Piper preregistrati e fallback nativo | Audio didattico senza API a pagamento | P/A: manifest, voce, normalizzazione e licenza da parametrizzare; gesture utente e stop |
| MA10 | [sw.js](../sw.js) | SHELL e cache versionata | Cache statica e risorse offline | PWA per aule senza rete | E/A: aggiornamento cache, base path, no promessa di TTS offline |
| MA11 | [scripts/build-offline-package.py](../scripts/build-offline-package.py) | verify_site, build | Controlla inventario audio e asset e genera ZIP | Distribuzione offline di corsi statici | P/A: adattare manifest e layout, nessun dato studente nel pacchetto |
| MA12 | [docs/OFFLINE.md](../docs/OFFLINE.md) | Launcher Windows, Mac/Linux, server loopback | Avvio locale senza rete da ZIP | Distribuzione in laboratori scolastici | E/A: controllare Range MP3, policy PC e sicurezza loopback; prova fisica necessaria |

## Adozione

Priorità: rendere audio preregistrato e packaging offline riusabili da ISKRA, Corso arabofoni e altri corsi statici. MATITA è un modello di integrazione schermo/quaderno, non un test diagnostico. Non includere nomi, cronologie o dati degli utilizzatori.

## Limiti

Ispezione statica selettiva di sorgenti e documentazione; non eseguiti test, browser, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test. Non trasferire dati operativi o servizi. Aggiornare l'inventario dopo estrazioni e verifiche.
