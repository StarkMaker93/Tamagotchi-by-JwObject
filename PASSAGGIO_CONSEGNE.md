# Passaggio di consegne – JO Tamagotchi

## Obiettivo
Creare un README.md per il repository GitHub di Sheepy Tamagotchi (app HTML, V9), partendo dalla guida utente PDF (Sheepy_Tamagotchi_Guida_utente.pdf, 3 pagine).

## Richieste e preferenze
- README ricavato dalle istruzioni del PDF, da caricare nel repository.
- Condividere il gioco: ognuno (es. sorella, mamma) con il proprio animaletto e i salvataggi sul proprio dispositivo.
- NON modificare l'HTML funzionante (sheepy_tamagotchi_v9.html).
- Utente alle prime armi (HTML e un po' di Python).
- Lavorare a tappe; dopo ogni tappa ZIP scaricabile e questo documento. Fermarsi all'80% della soglia (non misurabile: si usano le tappe) o se l'utente scrive CHECKPOINT. Se carica lo ZIP, leggere prima questo file e riprendere dal primo passo mancante.

## Nuova richiesta
App installabile su Chrome Android e Safari, icona a forma di Tamagotchi (non una pecora), ZIP completo e procedura passo passo. L'utente non ha ancora condiviso il link e accetta modifiche.

## Nome
L’app si chiama JO Tamagotchi (non Sheepy). Cambiati titolo, nome sotto l’icona, nome predefinito, messaggi, file di backup, README. Restano volutamente le chiavi interne sheepy-save-v9 e il formato backup sheepy-v6 per non perdere i salvataggi. Il PDF guida dell’utente dice ancora Sheepy.

## Stato
- Completato: manifest, icone, service worker, index.html, README, test.
- A metà: nulla.
- Mancante (utente): caricare i file su GitHub e provare su Android e iPhone.

## File (tutti nella radice del repository)
- index.html: il file v9 con sole righe aggiunte prima di </head> (manifest, icone, meta Apple, registrazione sw). Logica del gioco invariata; nome visibile cambiato.
- manifest.json: nome, avvio, modalità standalone, icone.
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png: icone.
- sw.js: offline; prima rete, poi cache.
- README.md, PASSAGGIO_CONSEGNE.md: documentazione. build.py non serve nel repository.

## Decisioni
- Percorsi relativi perché il sito è in una sottocartella di github.io.
- Rete prima della cache, per far arrivare gli aggiornamenti. Se si aggiungono file, inserirli in FILES di sw.js.

## Da non modificare
- Chiave di salvataggio sheepy-save-v9; nome e indirizzo del repository (cambiandoli si perde il collegamento ai salvataggi).

## Test ed errori noti
- Chromium locale: nessun errore di manifest o installabilità, salvataggio creato, ricarica offline riuscita.
- Non provato su telefoni reali né su Safari. 

## Avvio e prossimi passi
1. Esporta backup dal gioco, se serve.
2. Estrai lo ZIP; su GitHub: Add file > Upload files, carica tutti i file, Commit changes.
3. Attendi la pubblicazione (Actions, spunta verde). Pages: main, / (root).
4. Elimina la vecchia scorciatoia, apri il link, installa; prova chiusura/riapertura e modalità aereo.

## Frase per riprendere
"Leggi PASSAGGIO_CONSEGNE.md in questo ZIP e riprendi dal primo passo mancante, senza rifare ciò che è completo."
