# Officina dei Nomi

![Versione](https://img.shields.io/badge/versione-1.9.1-4f7cff?style=flat-square)
![Licenza](https://img.shields.io/badge/licenza-GPL--3.0-blue?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dipendenze](https://img.shields.io/badge/dipendenze-nessuna-3ba578?style=flat-square)

**Officina dei Nomi** è un'applicazione web autonoma, contenuta in un singolo file HTML, per generare nomi propri, cognomi, nomi di personaggi e toponimi. Include quattro motori: repertori di nomi reali, generazione statistica tramite catene di Markov, generazione fonotattica high fantasy e generazione fantascientifica.

È pensata per scrittori, game designer, game master e worldbuilder. L'applicazione funziona interamente nel browser: non richiede un backend, un server applicativo, pacchetti da installare o connessioni a servizi esterni.

## Indice

- [Caratteristiche principali](#caratteristiche-principali)
- [Motori di generazione](#motori-di-generazione)
- [Lingue e repertori](#lingue-e-repertori)
- [Razze e archetipi](#razze-e-archetipi)
- [Toponimi](#toponimi)
- [Controlli e opzioni](#controlli-e-opzioni)
- [Risultati e preferiti](#risultati-e-preferiti)
- [Impostazioni e dati locali](#impostazioni-e-dati-locali)
- [Utilizzo](#utilizzo)
- [Dettagli tecnici](#dettagli-tecnici)
- [Compatibilità e limiti](#compatibilità-e-limiti)
- [Licenza](#licenza)

## Caratteristiche principali

- **Quattro macro-categorie:** Nomi Reali, Verosimili, High Fantasy e Fantascienza.
- **Tre tipologie:** nomi maschili, nomi femminili e località.
- **21 repertori linguistici** per le categorie Nomi Reali e Verosimili.
- **Otto profili fantasy** e sette profili fantascientifici, compreso quello degli umani futuristici/coloniali.
- **Toponimi configurabili**, con sottotipi geografici terrestri e spaziali.
- **Quantità selezionabile:** 5, 10, 20 o 50 risultati per generazione.
- **Controllo della lunghezza** in tre livelli: breve, media e lunga.
- **Cognomi, identificativi ed epiteti** attivabili in base al motore e alla tipologia selezionati.
- **Identità fonetica personalizzata** per i profili High Fantasy.
- **Prevenzione dei duplicati** all'interno dello stesso gruppo di risultati.
- **Rigenerazione individuale** di un singolo risultato senza sostituire gli altri.
- **Copia negli appunti** di un singolo nome o dell'intero gruppo.
- **Preferiti persistenti**, modificabili ed esportabili in TXT e CSV.
- **Tema chiaro e scuro**, con memorizzazione della scelta.
- **Impostazioni persistenti** per riprendere la configurazione utilizzata in precedenza.
- **Interfaccia adattiva** per desktop, tablet e smartphone.
- **Navigazione da tastiera** e controlli con etichette accessibili.

## Motori di generazione

### 1. Nomi Reali

Estrae casualmente i risultati dai repertori inclusi nell'applicazione.

Per i nomi maschili e femminili è possibile aggiungere un cognome. Per le località si può selezionare un sottotipo geografico oppure lasciare attiva l'opzione che comprende tutti i sottotipi disponibili.

I repertori contengono indicativamente un centinaio di nomi maschili e femminili per lingua: il numero effettivo varia da 98 a 106 voci. I repertori dei cognomi contengono da 30 a 44 voci, a seconda della lingua.

### 2. Verosimili

Genera nomi nuovi a partire dalle caratteristiche statistiche dei repertori linguistici inclusi nell'applicazione. Il motore utilizza catene di Markov a livello di carattere e non si limita a estrarre nomi già presenti nel corpus.

Sono disponibili due ordini:

- **Ordine 2 – Creativo:** utilizza una memoria contestuale più breve. Tende a produrre combinazioni più libere e meno vincolate alla struttura dei nomi di partenza.
- **Ordine 3 – Fedele:** utilizza una memoria contestuale più ampia. Tende a conservare maggiormente le sequenze caratteristiche del repertorio selezionato.

Il motore può generare nomi maschili, femminili, cognomi e toponimi. Quando è attiva l'opzione cognome, il nome e il cognome vengono generati separatamente.

L'interfaccia mostra informazioni sul modello attivo:

- profilo linguistico;
- dimensione del corpus utilizzato;
- ordine della catena;
- intervallo sillabico previsto;
- numero di transizioni disponibili.

Il motore applica controlli sulla lunghezza e sulla struttura fonetica. I controlli dipendono dal profilo linguistico selezionato e possono scartare sequenze considerate incompatibili con le regole definite per quel repertorio.

### 3. High Fantasy

Genera nomi attraverso profili fonotattici dedicati. Ogni razza dispone di repertori di attacchi, nuclei vocalici, code consonantiche e terminazioni specifiche. Il motore utilizza questi elementi per costruire nomi, cognomi e toponimi coerenti con il profilo selezionato.

È possibile aggiungere un cognome e, separatamente, un epiteto o un'appartenenza. La lunghezza può essere impostata su breve, media o lunga.

#### Identità fonetica personalizzata

Il campo **Identità fonetica personalizzata** permette di modificare gli elementi fonetici del profilo fantasy selezionato.

I campi disponibili sono:

- **Attacchi:** sequenze iniziali;
- **Vocali:** nuclei vocalici;
- **Code:** sequenze finali.

I tre gruppi si separano con un punto e virgola; gli elementi di ciascun gruppo si separano con una virgola.

Esempio:

```text
Attacchi: kr, gr, th; Vocali: a, o, u; Code: rk, gh, z
```

Sono riconosciuti anche gli identificatori inglesi `onset`, `nuclei`, `nucleus` e `coda`. Il campo è facoltativo: se viene lasciato vuoto, viene utilizzato il profilo fonetico predefinito della razza.

### 4. Fantascienza

Comprende motori distinti per umani futuristici e archetipi alieni. Le strutture fonetiche e le terminazioni dipendono dal profilo selezionato.

Per gli umani futuristici/coloniali il generatore rielabora repertori di nomi e cognomi contemporanei con combinazioni adatte a un'ambientazione fantascientifica.

Gli archetipi alieni utilizzano repertori fonetici artificiali. Il profilo sintetico/IA adotta invece una nomenclatura specifica per identificativi e designazioni.

È possibile aggiungere un cognome o identificativo secondario e un epiteto, un'appartenenza o un ruolo funzionale, secondo il motore selezionato. La lunghezza può essere impostata su breve, media o lunga.

## Lingue e repertori

Le categorie Nomi Reali e Verosimili condividono 21 repertori linguistici:

| Lingua o repertorio | Lingua o repertorio |
|---|---|
| Italiano | Francese |
| Inglese | Tedesco |
| Spagnolo | Portoghese |
| Cinese (pinyin) | Giapponese (romaji) |
| Arabo (traslitterazione) | Turco |
| Swahili | Ebraico |
| Coreano | Russo / Slavo |
| Polacco | Scandinavo / Norreno |
| Celtico / Gaelico | Greco Moderno |
| Greco Antico | Hindi / Sanscrito |
| Latino | |

I repertori sono insiemi di dati interni all'applicazione. Le grafie cinese e giapponese sono rappresentate rispettivamente in pinyin e romaji; l'arabo è rappresentato mediante traslitterazione.

Le quantità e la composizione dei repertori variano da una lingua all'altra. Non tutte le voci sono necessariamente nomi contemporanei o forme statisticamente rappresentative dell'intera popolazione linguistica.

## Razze e archetipi

### High Fantasy

- Orchi
- Elfi
- Umani
- Elementali
- Nani
- Draghi / Dragonidi
- Fate / Fey
- Tiefling / Demoni

### Fantascienza

- Umani futuristici / coloniali
- Alieni insettiformi
- Alieni rettiliani
- Alieni sintetici / IA
- Alieni energetici / eterei
- Alieni acquatici
- Alieni silicei

## Toponimi

La tipologia **Località** rende disponibili sottotipi diversi in base alla macro-categoria.

### Reali, Verosimili e High Fantasy

- Città
- Cittadine
- Villaggi
- Fiumi
- Laghi
- Montagne
- Foreste
- Regioni / Valli
- Isole / Baie

### Fantascienza

- Pianeti
- Sistemi stellari
- Stazioni orbitali
- Colonie
- Nebulose
- Settori spaziali

La voce **Tutte le località** consente di generare risultati attingendo a tutti i sottotipi disponibili per la categoria attiva.

## Controlli e opzioni

| Controllo | Funzione |
|---|---|
| Macro-categoria | Seleziona uno dei quattro motori. |
| Lingua di riferimento | Seleziona uno dei 21 repertori per Nomi Reali e Verosimili. |
| Razza / Archetipo | Seleziona il profilo fantasy o fantascientifico. |
| Identità fonetica personalizzata | Modifica attacchi, vocali e code del profilo High Fantasy. |
| Tipologia | Seleziona nome maschile, femminile o località. |
| Sottotipo geografico | Filtra il tipo di località da generare. |
| Includi cognome / identificativo | Aggiunge un secondo elemento nominale quando supportato dal motore. |
| Includi epiteto / appartenenza | Aggiunge un epiteto, un'appartenenza o un ruolo, quando supportato. |
| Lunghezza / Complessità | Imposta la lunghezza breve, media o lunga. |
| Ordine Catena di Markov | Imposta l'ordine 2 o 3 nella categoria Verosimili. |
| Numero di risultati | Imposta il numero di nomi generati: 5, 10, 20 o 50. |

I controlli non pertinenti al motore o alla tipologia selezionati vengono nascosti automaticamente.

## Risultati e preferiti

### Risultati

Ogni generazione produce un gruppo di risultati senza duplicati al suo interno.

Per ogni nome sono disponibili le seguenti operazioni:

- **Copia:** cliccando sul nome lo si copia negli appunti.
- **Rigenera:** sostituisce soltanto quel risultato, lasciando invariati gli altri.
- **Salva:** aggiunge il nome all'elenco dei preferiti.

Il pulsante **Copia tutto** copia l'intero gruppo di risultati.

### Preferiti

I preferiti vengono conservati nel browser e restano disponibili nelle successive aperture dell'applicazione, nello stesso profilo del browser e finché i dati locali non vengono cancellati.

Per ogni elemento salvato è possibile:

- copiare il nome;
- modificare il nome e la relativa categoria;
- rimuoverlo dall'elenco.

Sono disponibili due formati di esportazione:

- **TXT:** un elemento per riga, con nome e categoria;
- **CSV:** colonne `Nome` e `Categoria`, con escaping dei campi e neutralizzazione dei valori che potrebbero essere interpretati come formule dai fogli elettronici.

Il pulsante **Svuota** elimina tutti i preferiti memorizzati.

## Impostazioni e dati locali

L'applicazione salva in `localStorage` le preferenze dell'interfaccia, tra cui:

- macro-categoria;
- lingua;
- razza o archetipo;
- tipologia;
- sottotipo geografico;
- inclusione di cognome e epiteto;
- lunghezza / complessità;
- ordine Markov;
- quantità di risultati;
- identità fonetica personalizzata;
- tema chiaro o scuro.

La scelta del tema viene applicata durante il caricamento della pagina, prima del rendering dell'interfaccia, così da evitare una discrepanza iniziale tra tema visualizzato e testo del pulsante.

I preferiti e le impostazioni sono salvati separatamente. I dati non vengono sincronizzati con un account o trasferiti a un server: appartengono al profilo locale del browser utilizzato.

Se il browser impedisce l'accesso a `localStorage`, la generazione rimane utilizzabile, ma la persistenza delle impostazioni e dei preferiti non è garantita.

## Utilizzo

1. Scarica il file HTML dell'applicazione, ad esempio `officina_dei_nomi_v1.9.1.html`.
2. Aprilo con un browser moderno (Chrome, Edge, Firefox o Safari).
3. Seleziona una macro-categoria.
4. Imposta lingua oppure razza/archetipo, tipologia e opzioni disponibili.
5. Seleziona la quantità di risultati.
6. Premi **Genera**.

Non è necessario eseguire una procedura di build, avviare un server locale o installare pacchetti.

### Scorciatoie da tastiera

- `Spazio`: genera un nuovo gruppo.
- `Invio`: genera un nuovo gruppo.

Le scorciatoie globali sono attive quando il focus non si trova su un controllo interattivo, per evitare di interferire con pulsanti, campi di testo e selettori.

## Dettagli tecnici

### Architettura

L'applicazione è realizzata con:

- **HTML5** per la struttura;
- **CSS3** per layout, temi e adattamento alle dimensioni dello schermo;
- **JavaScript vanilla** per i generatori, i controlli dell'interfaccia e la persistenza.

Tutto il codice e i dati necessari sono contenuti nel singolo file HTML. Non sono richiesti framework, librerie, font esterni, API o servizi remoti.

### Catene di Markov

Il motore Verosimili costruisce catene di Markov a livello di carattere usando il corpus associato alla lingua e alla tipologia selezionate.

I gruppi di dati utilizzabili comprendono:

- nomi maschili;
- nomi femminili;
- cognomi;
- toponimi, suddivisi per sottotipo geografico.

L'ordine della catena determina la quantità di contesto utilizzata per scegliere il carattere successivo. L'ordine 2 considera una sequenza più breve rispetto all'ordine 3.

Durante la generazione vengono applicati controlli per:

- evitare di restituire parole identiche a quelle presenti nel corpus sorgente;
- mantenere la lunghezza entro i limiti derivati dal corpus;
- rispettare i vincoli fonetici definiti per il profilo linguistico attivo.

Il numero di parole nel corpus e quello delle transizioni disponibili sono mostrati nell'interfaccia. La dimensione del corpus può variare in funzione della lingua, della tipologia e del sottotipo geografico selezionati.

### Generazione fantasy

I profili fantasy definiscono insiemi di attacchi, nuclei vocalici, code e terminazioni. Il generatore combina questi elementi secondo la struttura prevista dal profilo.

L'identità fonetica personalizzata consente di sostituire i repertori di attacchi, vocali e code con insiemi definiti dall'utente. I campi non specificati mantengono gli elementi del profilo di base.

### Persistenza

La persistenza utilizza due chiavi `localStorage`:

- `generatore_nomi_preferiti_v1`: elenco dei preferiti;
- `officina_dei_nomi_settings_v1`: impostazioni dell'applicazione.

I dati recuperati vengono controllati prima di essere utilizzati. In caso di JSON non valido o struttura non conforme, l'applicazione ripristina i valori iniziali o scarta gli elementi non validi.

## Compatibilità e limiti

- È necessario un browser moderno con supporto a JavaScript, DOM e `localStorage`.
- La generazione non richiede una connessione Internet.
- La copia negli appunti utilizza la Clipboard API quando disponibile in un contesto sicuro; in caso contrario viene tentato un fallback basato su `document.execCommand("copy")`.
- Se il browser o il contesto di esecuzione impediscono l'accesso agli appunti, la copia può non riuscire.
- Preferiti e impostazioni non vengono condivisi tra browser o dispositivi.
- La qualità linguistica dei nomi generati è legata ai dati e alle regole fonetiche inclusi nell'applicazione. I risultati sono strumenti di ispirazione e non costituiscono attestazioni onomastiche o linguistiche.
- I nomi reali e i toponimi sono estratti dai repertori incorporati: la loro presenza non implica una verifica storico-linguistica individuale.

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**.

Per maggiori dettagli consulta il testo completo della licenza su [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html).

---

**Officina degli Enigmi – Copyright © 2026 by Alessandro Valli**
