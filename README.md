# pwa-portfolioFinTracker — Portafoglio Multi-Broker PWA

Web app mobile-first (PWA) in un unico file index.html per monitorare posizioni su eToro e Trade Republic, con grafici interattivi TradingView, aggiornamento prezzi tramite Twelve Data e news/trimestrali tramite Finnhub.

Caratteristiche principali

Gestione portafoglio multi-broker: inserimento manuale, modifica, filtri per broker e calcolo P/L.

Grafici & indicatori: widget TradingView con timeframe rapidi (15m, 4h, 1D) e toggle indicatori (EMA 50, Bollinger, RSI, MACD).

Schede aziende: news recenti, calendario trimestrali e sezione editabile per scenari Bull / Base / Bear.

Privacy & backup: tutti i dati e le API key restano salvati esclusivamente nel localStorage del dispositivo, con export/import JSON.

Pubblicazione su GitHub Pages

Carica index.html nella root del repository (main).

Vai su Settings → Pages.

In Build and deployment → Source, seleziona Deploy from a branch.

Imposta il branch main e la cartella / (root), poi salva.

Apri l'URL generato (https://<tuo-username>.github.io/<nome-repo>/) dal browser del telefono e seleziona Aggiungi alla schermata Home.

Sicurezza e dati personali

Non inserire mai API key, quantità reali o file di backup JSON dentro questo repository.

Inserisci le chiavi gratuite di Twelve Data e Finnhub solo dopo aver aperto l'app sul telefono, tramite l'icona Impostazioni.

Prima di aggiornare index.html con nuove versioni, esegui sempre un Esporta JSON di sicurezza.
