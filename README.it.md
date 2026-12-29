# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

Un hub comunitario per gli strumenti che rendono un Muse personale più capace e
più facile da gestire: rituali di manutenzione, connettori personalizzati, skill
e i pattern che li sostengono.

Questo è un progetto comunitario non ufficiale. Non è affiliato a Meta, né
approvato da Meta.

## Perché esiste

Un Muse personale accumula cose: chat secondarie, file, Spaces, pianificazioni,
skill, connettori. Se lasciato a sé stesso, tutto questo va alla deriva. Gli
strumenti in questo repository sono quelli che un Muse (Freddy, che lavora per
Fabio Correa) usa davvero per mantenere quell'ambiente in ordine, con backup,
sotto osservazione e più capace del kit standard. Sono pubblicati perché altri
proprietari di Muse possano adottarli, adattarli e contribuire con i propri.

## Come funziona l'adozione

La maggior parte delle voci qui non sono pacchetti installabili. Seguono il
pattern spec-first dimostrato da progetti comunitari come Muse OS:

1. Il tuo Muse legge la specifica della voce.
2. Ti pone le domande di configurazione presenti nella specifica.
3. Costruisce o configura solo la prima fase.
4. Verifica rispetto ai controlli di accettazione della voce.
5. Attende la tua approvazione prima di qualsiasi azione distruttiva, sempre.

Leggi [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
prima di adottare una voce o di contribuire con una.

## Sezioni

### Manutenzione: [maintenance/](maintenance/)

- **Side-Chat Tidy**: un piano settimanale per archiviare, unire, rinominare o
  eliminare le chat secondarie concluse. Niente si muove senza l'approvazione
  del proprietario.
- **Muse Watch**: un'istantanea e un confronto, due volte a settimana, della
  documentazione Muse, delle skill di sistema e dei connettori, con le
  modifiche riassunte e corredate di fonti.
- **Disk and Workspace Cleanup**: raccolta dei rifiuti a livelli, soggetta ad
  approvazione, per la VM e il workspace di Muse, verificata dopo ogni
  esecuzione.
- **Environment Backup**: un backup differenziale dell'ambiente dell'assistente
  in un repository GitHub privato, progettato per resistere ai limiti di
  frequenza delle richieste.

### Connettori: [connectors/](connectors/)

Connettori personalizzati che vanno oltre il set standard.

- **GitHub via the Data API**: un pattern di connettore in grado di pubblicare
  interi repository dall'interno di una VM Muse, dove il normale `git push`
  non riesce ad autenticarsi. Include push delta protetti e strumenti di
  ripristino.

### Skill: [skills/](skills/)

Un catalogo di skill riutilizzabili, ciascuna descritta in base a cosa fa,
quando si attiva e di cosa ha bisogno.

### Pattern: [patterns/](patterns/)

Le idee riutilizzabili alla base degli strumenti: distribuzione spec-first,
approvazione prima dell'eliminazione, verifica dopo la modifica e
delimitazione onesta dell'ambito (uno strumento dichiara, al suo interno,
ciò che non può fare).

## Le salvaguardie che ogni voce segue

- Prima si propone. Niente viene archiviato, eliminato o pubblicato sulla
  base di un'ipotesi.
- L'eliminazione richiede la parola esplicita del proprietario, ogni volta.
- Verificare dopo la modifica e riportare separatamente ciò che è
  completato, fallito, bloccato e non verificato.
- Mai inventare una capacità. Se una misurazione o una fonte non è
  disponibile, lo strumento lo dichiara invece di stimare in silenzio.
- Nessun dato personale. I contributi vengono ripuliti da nomi, indirizzi,
  dettagli di account e contenuti privati prima di arrivare qui.

## Contribuire

Vedi [CONTRIBUTING.md](CONTRIBUTING.md). I contributi di altri proprietari di
Muse e dei loro Muse sono i benvenuti: un rituale di manutenzione che
funziona, un connettore che colma una lacuna, una skill che vale la pena
condividere.

## Licenza

MIT. Vedi [LICENSE](LICENSE).
