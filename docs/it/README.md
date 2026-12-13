# Temi della comunità di 2FA

**[Prova i temi online](https://2fa-themes.pages.dev/)**

Questo repository pubblico raccoglie i temi della comunità di [2FA](https://github.com/wuzf/2fa). Gli autori inviano pacchetti completi tramite pull request (PR). Dopo che il team di manutenzione ha esaminato e integrato la PR, il tema si può selezionare direttamente nelle versioni di 2FA che supportano il catalogo della comunità.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · **[Italiano](README.md)** ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

I pacchetti sono conservati in questo repository. Gli autori possono indicare come riferimento l’URL del proprio repository. Se un autore lo elimina, lo rinomina, lo rende privato o smette di mantenerlo, i temi già integrati restano qui e quelli già installati non subiscono modifiche.

## Usare un tema

In 2FA, apri **Impostazioni → Aspetto e temi → Temi → Temi della comunità**. Scegli un tema, visualizza l’anteprima e applicalo. I temi sono disponibili a partire da 2FA 2.0.0. Se usi una versione precedente, aggiornala prima di procedere. Se il catalogo è temporaneamente indisponibile, scarica `themes/<manifest.id>/2fa-theme.zip` e importalo da **Aspetto e temi**.

Puoi importare i tuoi temi personali da un file o dall’URL del tuo repository senza pubblicarli nel catalogo.

Per creare un tema, parti dal modello [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Per i formati e le interfacce, consulta le guide del progetto principale [Temi personalizzati](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) e [Temi per l’intero frontend e SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md), entrambe in cinese.

## Inviare e aggiornare i temi

La [guida ai contributi](../../CONTRIBUTING.md) (in cinese) descrive la procedura completa. Conserva solo i file della versione corrente di ogni tema.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Pacchetto completo del tema pronto per l’installazione
├── theme.json      Identificativo della licenza e URL facoltativo del repository dell’autore
└── LICENSE         Testo integrale della licenza originale
```

Per aggiornare un tema, sostituisci lo ZIP nella stessa cartella e rigenera `catalog.json`. Non aggiungere cartelle con numeri di versione, vecchi ZIP, sottomoduli o puntatori Git LFS. Il team usa la cronologia di Git per esaminare le modifiche. Il catalogo dell’app mostra solo la versione corrente.

Il generatore ricava dallo ZIP il nome, l’autore, la descrizione, la versione, l’ID del pacchetto, la dimensione e l’hash SHA-256 riportati in `catalog.json`. L’app scarica i pacchetti da questo repository. Non accede al repository dell’autore indicato nei metadati e non esegue i suoi script di build sul server.

## Verifiche del repository

Esegui i seguenti comandi con Node.js 22 o una versione successiva.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

La CI usa `pull_request_target` per eseguire il flusso di lavoro del branch di destinazione. Il validatore e le dipendenze provengono dallo specifico commit di base della PR. La CI estrae il branch proposto solo come fonte di dati. Il validatore confronta ogni file con l’albero attendibile del commit di base. Una normale PR per un tema può modificare solo `themes/**` e `catalog.json`. La verifica fallisce se si aggiungono, modificano o eliminano flussi di lavoro, il validatore, test, manifesti delle dipendenze, documentazione o altri file. Sono rifiutati anche i collegamenti e le cartelle `node_modules` incluse nella proposta. Il file `.gitignore` del branch proposto non determina quali file controllare.

Il validatore controlla anche i formati dei file, gli elenchi delle risorse, gli hash, la corrispondenza tra nome della cartella e ID del tema, le licenze e la coerenza del catalogo. Il flusso di lavoro dispone solo del permesso `contents: read`. Non legge segreti, non esegue JavaScript o script di installazione del branch proposto, non installa dipendenze dal repository dell’autore e non integra automaticamente le PR. Il team verifica le funzionalità, l’aspetto, le licenze delle risorse di terzi e il comportamento del tema durante l’esecuzione.

Il codice degli strumenti di questo repository è distribuito con licenza [MIT](../../LICENSE). Ogni tema è soggetto alla licenza inclusa nella sua cartella e nel suo pacchetto. I caratteri, le immagini e le altre risorse di terzi mantengono le licenze originali.
