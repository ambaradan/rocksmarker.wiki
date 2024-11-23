<!-- vale off -->
# Rocksmarker - Neovim Markdown IDE

## Introduzione

Il progetto ha come obiettivo la realizzazione di una configurazione di *Neovim* ottimizzata per la scrittura di documentazione in formato Markdown utilizzando come base una installazione *standard di Neovim*, mentre per la gestione dei plugin è stato scelto *rocks.nvim*, un progetto giovane ma molto promettente.  
L'idea nasce dalla curiosità di sviluppare una configurazione di Neovim che non sia gestita da *lazy.nvim*, il gestore di fatto di tutte le principali configurazioni attualmente disponibili (NvChad, LunarVim, LazyVim etc.).

## Componenti principali

* **Neovim** è un moderno editor di testo per terminali nato da un fork di Vim che pur condividendone le caratteristiche fondamentali amplia la sua estensibilità, consentendo di personalizzare ulteriormente Neovim in base alle proprie esigenze (plugins, aspetto, etc.)
* **rocks.nvim** un plugin manager per Neovim che si pone come obiettivo di rivoluzionare la gestione dei plugin di Neovim semplificando il modo in cui utenti e sviluppatori gestiscono plugin e dipendenze, integrandosi inoltre direttamente con luarocks  
