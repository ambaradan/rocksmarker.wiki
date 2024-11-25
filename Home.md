<!-- vale off -->
# Rocksmarker - Neovim Markdown IDE

## Introduzione

Il progetto ha come obiettivo la realizzazione di una configurazione di *Neovim* ottimizzata per la scrittura di documentazione in formato Markdown utilizzando come base una installazione *standard di Neovim*, mentre per la gestione dei plugin è stato scelto *rocks.nvim*, un progetto giovane ma molto promettente.  
L'idea nasce dalla curiosità di sviluppare una configurazione di Neovim che non sia gestita da *lazy.nvim*, il gestore di fatto di tutte le principali configurazioni attualmente disponibili (NvChad, LunarVim, LazyVim etc.).

### Motivazione del cambio gestore

*Lazy.nvim* è un valido strumento per la gestione dei plugin di Neovim ma introduce alcune limitazioni, per funzionare correttamente necessita della completa disabilitazione dei plugin built-in di Neovim rendendo ad esempio molto complicata l'integrazione delle funzionalità di localizzazione (*spell*). Di contro *rocks.nvim* risulta molto meno invasivo e non richiede nessuna impostazione particolare della configurazione base di Neovim.

*Rocks.nvim* utilizza un file centralizzato per le operazioni sui plugin (installazione, rimozione, aggiornamento) separando in questo modo queste operazioni dalla logica di configurazione dei plugin stessi rendendone la loro gestione più semplice. Anche *lazy.nvim* include un meccanismo per escludere il plugin dalla configurazione ma deve sempre essere impostato nel file di configurazione corrispondente risultando meno agevole da gestire.

## Componenti principali

* **Neovim** - moderno editor di testo per terminali nato da un fork di Vim che pur condividendone le caratteristiche fondamentali amplia la sua estensibilità, consentendo di personalizzare ulteriormente Neovim in base alle proprie esigenze (plugins, aspetto, etc.)
* **rocks.nvim** - plugin manager per Neovim che si pone come obiettivo di rivoluzionare la gestione dei plugin di Neovim semplificando il modo in cui utenti e sviluppatori gestiscono plugin e dipendenze, integrandosi direttamente con luarocks

**Neovim** è un progetto che non ha bisogno di presentazioni, fornisce un editor stabile e performante che può essere personalizzato per sviluppare praticamente tutti i linguaggi di programmazione. Il linguaggio utilizzato per la sua realizzazione (*lua*) lo rende portabile su più architetture ed estremamente veloce, l'uso di *lua* consente inoltre di iniettare blocchi di codice per modificarne le proprietà come aspetto, funzionalità, etc.

**Rocks.nvim** al contrario è un progetto giovane ma in pieno sviluppo, il suo utilizzo si è rivelato stabile e conforme alle indicazioni contenute nella documentazione, le sue principali caratteristiche sono:

* Interfaccia utente minimale e non intrusiva
* Gestione automatica delle dipendenze e degli script di compilazione
* Completamento dei comandi
* Plugin forniti in versione binaria, senza bisogno quindi di compilazione, prelevati da luarocks.org
* Modularità

> [!NOTE]
> Questo ultimo aspetto è molto interessante, è possibile partendo dal plugin principale *rocks.nvim* estenderne le funzionalità mediante dei plugin aggiuntivi che introducono nuove possibilità di configurazione e di installazione. La modularità consente inoltre di escludere dalla configurazione codice non utilizzato che potrebbe creare problemi o conflitti.

## Aspetto e UI

L'editor fornisce una sola interfaccia basata sul tema [bamboo.nvim](https://github.com/ribru17/bamboo.nvim) tema sulle tonalità verde scuro, scritto in Lua con l'evidenziazione della sintassi di Tree-sitter e l'evidenziazione semantica di LSP, lo stile è stato applicato anche ai plugin aggiuntivi per uniformarli all'interfaccia.  
È stato creato un set di colori per evidenziare il buffer markdown in `lua/plugins/bamboo.lua`, il set è stato creato con l'obiettivo di agevolare il riconoscimento dei marcatori senza però risultare invasivo.

## Componenti aggiuntivi

Sono stati integrati vari plugin per la gestione del flusso di lavoro, il flusso si compone principalmente di scrittura o modifica di documenti Markdown di conseguenza sono presenti strumenti per la gestione dei file, per la ricerca e sostituzione di parole o frasi, per la gestione dei file in un repository *Git* e altre utilità.

## Markdown set

Nella configurazione sono stati inseriti tutti i plugin disponibili in Neovim per la manipolazione e la visualizzazione di documenti markdown, i plugin sono stati accuratamente testati per funzionare con *rocks.nvim* e se non ancora disponibili in versione *luarocks* sono stati installati con con l'utilità aggiuntiva *rocks-git.nvim*.

> [!NOTE]
> Il plugin *markdown.nvim* è l'unico con un funzionamento parziale in quanto la chiave di attivazione **gs** per la modifica degli attributi in modalità NORMAL non viene riconosciuta dal server linguistico.
