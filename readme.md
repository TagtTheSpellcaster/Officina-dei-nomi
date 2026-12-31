# Officina dei Nomi

![Versione](https://img.shields.io/badge/versione-3.10.0-4f7cff?style=flat-square)
![Licenza](https://img.shields.io/badge/licenza-GPL--3.0-blue?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dipendenze](https://img.shields.io/badge/dipendenze-nessuna-3ba578?style=flat-square)

Applicazione web single-file per scrittori, game master e worldbuilder. Oltre alla generazione procedurale e da corpus di nomi reali, verosimili (catene di Markov), high fantasy e di fantascienza, include ora un ambiente integrato per la creazione e la gestione di **Personaggi** e **Luoghi gerarchici**, con esportazione verso **Arcana Narrativa**. Funziona interamente nel browser senza dipendenze esterne né necessità di connessione a server.

## Funzionalità principali

L'interfaccia è organizzata in tre schede principali (**Nomi**, **Personaggi**, **Luoghi**) con una barra superiore dedicata all'importazione/esportazione JSON e al cambio tema (persistito in `localStorage`).

### 1. Generatore di Nomi
- **Quattro macro-categorie:**
  - **Nomi reali:** estrazione casuale da un corpus curato di 22 lingue e culture.
  - **Verosimili:** generazione statistica tramite catene di Markov di ordine 2 (più creativo) o 3 (più fedele), addestrate in tempo reale sul corpus della lingua selezionata con validazione fonotattica dedicata.
  - **High Fantasy:** generazione fonotattica dedicata per 8 razze/archetipi, con supporto alla **fonetica personalizzata** (attacchi, vocali e code separati da punto e virgola), cognome coerente ed epiteti/casati opzionali.
  - **Fantascienza:** generazione per umani futuristici/coloniali e 6 archetipi alieni (inclusi sintetici/IA con nomenclatura alfanumerica).
- **Tipologie supportate:** maschile, femminile e località. Per le località sono inclusi i sottotipi geografici tradizionali (città, cittadine, villaggi, fiumi, laghi, montagne, foreste, regioni/valli, isole/baie), i continenti e i paesi, i sottotipi sci-fi (pianeti, sistemi stellari, stazioni orbitali, colonie, nebulose, settori spaziali) e la generazione di **strutture e interni** (vie, piazze, viali, strade, quartieri, edifici, piani, stanze, mobili, contenitori, scomparti e veicoli).
- **Controlli e gestione risultati:** quantità selezionabile (5, 10, 20 o 50 risultati), lunghezza (breve, media, lunga), inclusione opzionale di cognome ed epiteto, anti-duplicato sul batch.
- **Preferiti:** copia rapida al clic su un singolo nome, copia dell'intero blocco, salvataggio persistente in `localStorage` con esportazione in `.txt` e `.csv`.
- **Scorciatoie da tastiera:** `Spazio` o `Invio` per generare un nuovo batch nella scheda Nomi.

### 2. Scheda Personaggi
- **Generazione e modifica:** creazione di personaggi casuali (con scelta del genere e dell'ambientazione: automatica, contemporanea, medievale, fantasy, fantascienza) oppure vuoti, con funzione **Completa i campi vuoti**.
- **Proposta nomi integrata:** suggerimento rapido di nomi direttamente dal motore attivo (rispettando lingua o razza scelta nella scheda Nomi).
- **Campi narrativi:** nome, descrizione, ruolo, desiderio, bisogno, difetto, arco, voce, relazioni, note, più selezione multipla di **Sfere d’azione (Propp)** e **Archetipi**.
- **Gestione:** ricerca rapida, annullamento eliminazione (undo), visualizzazione ID e anteprima JSON, copia o scaricamento del singolo personaggio in formato `.json`.

### 3. Scheda Luoghi
- **Gerarchia annidata:** organizzazione dei luoghi con relazione *"Si trova dentro"* e riepilogo automatico *"Contiene"*, visualizzazione del percorso gerarchico e **segnalazione di collocazioni insolite** (`⚠ collocazione insolita`).
- **Codifica visiva per categoria:** distinzione chiara nella lista tra luoghi geografici, interni/edifici/veicoli e altri tipi (con possibilità di inserire un tipo personalizzato a mano).
- **Integrazione con il generatore:** proposta nomi contestuale direttamente nella scheda e creazione rapida dalla scheda Nomi tramite «Crea luogo».
- **Gestione:** ricerca, undo, anteprima JSON, copia e scaricamento `.json`.

### Importazione ed Esportazione Progetto
- **Importa JSON:** caricamento multiplo di file `.json` (singoli personaggi, luoghi o progetti).
- **Esporta progetto Arcana:** esportazione unificata di tutti i personaggi e luoghi in un file di progetto compatibile con **Arcana Narrativa**.

## Lingue e culture supportate (Reali e Verosimili)

Ogni lingua dispone di corpus dedicati per nomi maschili, nomi femminili, cognomi/patronimici e toponimi per sottotipo geografico (con supporto a forma nativa e traduzione italiana ove applicabile):

- Italiano, Francese, Inglese, Tedesco, Spagnolo, Portoghese
- Cinese (pinyin), Giapponese (romaji), Coreano (romanizzazione), Hindi / Sanscrito
- Arabo (traslitterazione), Turco, Ebraico (traslitterazione), Swahili
- Russo / Slavo, Polacco, Norvegese, Norreno, Irlandese / Gaelico
- Greco Moderno, Greco Antico, Latino

## Razze e archetipi

- **High Fantasy:** Orchi, Elfi, Umani, Elementali, Nani, Draghi / Dragonidi, Fate / Fey, Tiefling / Demoni.
- **Fantascienza:** Umani (Futuristici / Coloniali), Alieni Insettiformi, Alieni Rettiliani, Alieni Sintetici / IA, Alieni Energetici / Eterei, Alieni Acquatici, Alieni Silicei.

## Utilizzo

1. Scarica il file `index.html`.
2. Aprilo con qualsiasi browser moderno.
3. Scegli la scheda (**Nomi**, **Personaggi** o **Luoghi**), imposta i parametri e inizia a generare o organizzare il tuo mondo.

Non è richiesto alcun passaggio di build, server locale o installazione di pacchetti.

## Dettagli tecnici sul motore Markov

In modalità **Verosimili**, la classe `MarkovChain(order, complexity)` costruisce una tabella di transizioni a livello di carattere con backoff multi-ordine sul corpus normalizzato della categoria attiva (`male`, `female`, `surnames` o parole estratte dai toponimi). Durante la generazione:

- vengono applicati filtri sulla lunghezza e sul numero di sillabe stimato in base ai quantili del corpus (`short`, `medium`, `long`);
- viene eseguito un controllo fonotattico specifico per ciascuna delle 22 lingue (`LANGUAGE_PROFILES` e `LANGUAGE_NUCLEI`) su vocali ammesse, nessi consonantici iniziali/finali, terminazioni e pesi sillabici;
- vengono scartate le parole identiche a quelle già presenti nel corpus e i candidati troppo simili alle generazioni recenti (distanza di edit $\le 1$).

Sotto il selettore dell'ordine di Markov l'interfaccia mostra in tempo reale le statistiche del corpus addestrato.

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**.
Per maggiori dettagli consulta il testo completo su [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html).

---

Officina degli Enigmi – Copyright © 2026 by Alessandro Valli