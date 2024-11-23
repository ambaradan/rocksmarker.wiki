<!-- vale off -->
# Rocksmarker - Neovim Markdown IDE

## Introduzione

Il progetto ha come obiettivo la realizzazione di una configurazione di *Neovim* ottimizzata per la scrittura di documentazione in formato Markdown utilizzando come base una installazione *standard di Neovim*, mentre per la gestione dei plugin è stato scelto *rocks.nvim*, un progetto giovane ma molto promettente.  
L'idea nasce dalla curiosità di sviluppare una configurazione di Neovim che non sia gestita da *lazy.nvim*, il gestore di fatto di tutte le principali configurazioni attualmente disponibili (NvChad, LunarVim, LazyVim etc.).

### Motivazione del cambio gestore

*Lazy.nvim* è un valido strumento per la gestione dei plugin di Neovim ma introduce alcune limitazioni, per funzionare correttamente necessita della completa disabilitazione dei plugin built-in di Neovim rendendo ad esempio molto complicata l'integrazione delle funzionalità di localizzazione (*spell*). Di contro *rocks.nvim* risulta molto meno invasivo e non richiede nessuna impostazione particolare della configurazione base di Neovim.

*Rocks.nvim* utilizza un file centralizzato per le operazioni sui plugin (installazione, rimozione, aggiornamento) separando in questo modo queste operazioni dalla logica di configurazione dei plugin stessi rendendone la loro gestione più semplice. Anche *lazy.nvim* include un meccanismo per escludere il plugin dalla configurazione ma deve sempre essere impostato nel file di configurazione corrispondente risultando meno agevole da gestire.

## Componenti principali

* **Neovim** è un moderno editor di testo per terminali nato da un fork di Vim che pur condividendone le caratteristiche fondamentali amplia la sua estensibilità, consentendo di personalizzare ulteriormente Neovim in base alle proprie esigenze (plugins, aspetto, etc.)
* **rocks.nvim** è un plugin manager per Neovim che si pone come obiettivo di rivoluzionare la gestione dei plugin di Neovim semplificando il modo in cui utenti e sviluppatori gestiscono plugin e dipendenze, integrandosi direttamente con luarocks
