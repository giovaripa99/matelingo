# Matelingo

**Matelingo** è un'applicazione web interattiva in stile Duolingo progettata per gli studenti che preparano l'esame di **Matematica per la Formazione di Base (I)** (*Scienze della Formazione Primaria*).

Applicazione live: <https://giovaripa99.github.io/matelingo/>

## Funzionalità

* **Percorso di apprendimento strutturato (Ordine d'esame 1 -> 6)**
  Ogni unità segue esattamente la sequenza degli esercizi della prova scritta ufficiale:

  1. **Relazioni** (Proprietà delle relazioni e parità su $\mathbb{N}$ e $\mathbb{Z}$)

  2. **Logica Proposizionale** (Connettivi, implicazioni e valori di verità)

  3. **Funzioni in $\mathbb{N}$ e $\mathbb{Z}$** (Iniettività, suriettività, calcolo di immagini e somme)

  4. **Divisione Euclidea, MCD e Primi** (Quoziente, resto, MCD/mcm e numeri primi)

  5. **Geometria Piana** (Convessità, poligoni, aree e punti notevoli del triangolo)

  6. **Geometria Solida e Teoria** (Poliedri, formula di Eulero, rette e piani nello spazio)

* **Flusso "Impara -> Pratica"**
  Ogni nodo inizia con brevi schede di teoria (concetti chiave, esempi svolti e trappole tipiche d'esame) prima di avviare il quiz interattivo, con un pulsante rapido **Teoria** sempre accessibile durante la pratica.

* **Simulazione completa dell'esame scritto (/30)**

  * Genera una prova simulata da 6 esercizi (1 per unità, con 5 affermazioni `a–e` ciascuno).

  * Timer opzionale di 45 minuti.

  * Correzione dettagliata passo passo e storico locale delle simulazioni svolte.

* **Gamification e salvataggio locale**
  Tiene traccia di XP, serie giornaliera (streak), cuori (con modalità di recupero rapido), badge, statistiche di precisione e raccolta degli errori da ripassare. Tutti i dati sono salvati localmente tramite `localStorage`, senza necessità di registrazione.

* **Responsive e file unico**
  Realizzata in un unico file `index.html` autosufficiente con Tailwind CSS e meta tag `no-cache` per ridurre il rischio di versioni obsolete sui browser mobile.

## Formula di valutazione dell'esame

Ogni esercizio della simulazione vale fino a **5 punti** (minimo **0**) e presenta **5 affermazioni (`a–e`)**:

* Sia $V$ il numero totale di affermazioni **vere** e $F = 5 - V$ il numero totale di affermazioni **false**.

* Sia $v$ il numero di affermazioni vere **selezionate** e $f$ il numero di affermazioni false **selezionate**.

* Le affermazioni **non selezionate** valgono **0 punti** (non aggiungono né tolgono punteggio).

$$
\text{Punteggio} = \max\left(0,\; v \cdot \frac{5}{V} - f \cdot \frac{5}{F}\right)
$$

Selezionare tutte e 5 le opzioni comporta **0 punti**. Il voto finale (`/30`) è la somma dei 6 esercizi (superato con **$\ge 18/30$**).

## Pubblicazione (GitHub Pages)

1. Carica il file `index.html` nella directory principale del branch `main`.

2. Nelle impostazioni del repository, apri **Pages** e imposta la pubblicazione dal branch `main`.

3. GitHub Actions compilerà e pubblicherà automaticamente il sito (di norma in 1–2 minuti).

## Sviluppi futuri

* Generatore procedurale/dinamico di esercizi per offrire varianti sempre nuove basate sugli schemi delle prove reali.

* Ampliamento delle schede teoriche e della sezione **Consigli Utili** con suggerimenti inviati dagli studenti.