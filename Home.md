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
> Questo ultimo aspetto è molto interessante, è possibile partendo dal plugin principale rocks.nvim estenderne le funzionalità mediante dei plugin aggiuntivi che introducono nuove possibilità di configurazione e di installazione. La modularità inoltre consente di escludere dalla configurazione codice non utilizzato che potrebbe creare problemi o conflitti.

## Aspetto e UI
