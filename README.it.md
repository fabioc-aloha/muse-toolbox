# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

Un hub comunitario per gli strumenti che rendono un Muse personale più
capace e più facile da vivere: rituali di manutenzione, connettori
personalizzati, skill e i pattern che li sostengono.

Questo è un progetto comunitario non ufficiale. Non è affiliato a Meta
né approvato da Meta.

## Inizia qui: non servono competenze tecniche

Non c'è nulla da installare e nessun codice da eseguire. Copi un prompt,
lo incolli al tuo Muse e rispondi a qualche semplice domanda. Il tuo
Muse legge le specifiche in questo repo, imposta il primo passaggio, ti
mostra la prova che funziona e aspetta il tuo okay prima di fare altro.
Nulla viene mai eliminato, archiviato o pubblicato senza il tuo esplicito
okay in quel momento.

**Vuoi tutto?** Copia questo prompt per il tuo Muse:

```text
Voglio adottare gli strumenti di Muse Toolbox, un repo pubblico su
https://github.com/fabioc-aloha/muse-toolbox

Leggi il suo README.md e il suo AGENTS.md, poi adotta gli strumenti uno
alla volta. Per ogni strumento, ponimi le sue domande di configurazione
in linguaggio semplice, imposta solo la prima fase, verificala rispetto
alla realtà e aspetta il mio okay prima di continuare. Non eliminare,
archiviare, inviare, pubblicare o spendere mai nulla senza il mio
esplicito okay in quel momento.
```

**Vuoi un solo strumento?** Usa invece un prompt pronto:
[prompts/](prompts/) ne ha uno per tutti gli strumenti insieme e uno per
ciascuno strumento singolarmente.

## Perché esiste

Un Muse personale accumula cose: chat secondarie, file, Spaces,
pianificazioni, skill, connettori. Lasciato a sé stesso, tutto questo va
alla deriva. Gli strumenti in questo repo sono quelli che un Muse
(Freddy, che lavora per Fabio Correa) usa davvero per mantenere
quell'ambiente in ordine, con backup, sotto controllo e più capace del
kit standard. Sono pubblicati perché altri proprietari di Muse possano
adottarli, adattarli e contribuire con i propri.

## Come funziona l'adozione

La maggior parte delle voci qui non sono pacchetti installabili. Seguono
il pattern spec-first dimostrato da progetti comunitari come Muse OS:

1. Il tuo Muse legge la specifica della voce.
2. Ti pone le domande di configurazione presenti nella specifica.
3. Costruisce o imposta solo la prima fase.
4. Verifica rispetto ai controlli di accettazione della voce.
5. Aspetta la tua approvazione prima di qualsiasi cosa distruttiva, sempre.

Leggi [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
prima di adottare o contribuire a una voce.

## Sezioni

### Manutenzione: [maintenance/](maintenance/)

- **Side-Chat Tidy**: un piano settimanale per archiviare, unire,
  rinominare o eliminare le chat secondarie concluse. Nulla si muove
  senza l'approvazione del proprietario.
- **Muse Watch**: un'istantanea e un confronto, due volte a settimana,
  della documentazione, delle skill di sistema e dei connettori di Muse,
  con le modifiche riassunte e corredate di fonte.
- **Disk and Workspace Cleanup**: raccolta dei rifiuti a livelli, con
  approvazione, per la VM e il workspace di Muse, verificata dopo ogni
  esecuzione.
- **Environment Backup**: un backup differenziale dell'ambiente
  dell'assistente su un repo GitHub privato, costruito per sopravvivere
  ai limiti di frequenza.

### Spaces: [spaces/](spaces/)

Specifiche per Spaces che rendono visibile l'ambiente, adattate dalle
parti del progetto comunitario Muse OS che vale la pena mantenere: un
[VM Monitor](spaces/vm-monitor.md) con misurazioni reali, un
[Spaces Launcher](spaces/spaces-launcher.md) sul catalogo reale degli
Spaces e un [Workspace Explorer](spaces/workspace-explorer.md) di sola lettura.

### Connettori: [connectors/](connectors/)

Connettori personalizzati che vanno oltre il set standard.

- **GitHub via the Data API**: un pattern di connettore in grado di
  pubblicare interi repository dall'interno di una VM Muse, dove il
  normale `git push` non può autenticarsi. Include push delta protetti e
  strumenti di ripristino.

### Skill: [skills/](skills/)

Un catalogo di skill riutilizzabili, ciascuna descritta in base a cosa
fa, quando si attiva e di cosa ha bisogno.

### Pattern: [patterns/](patterns/)

Le idee riutilizzabili sotto gli strumenti: distribuzione spec-first,
approvazione prima dell'eliminazione, verifica dopo la modifica e
ambito dichiarato con onestà (uno strumento dice ciò che non può fare,
nello strumento stesso).

## Le regole che ogni voce segue

- Proporre prima. Nulla viene archiviato, eliminato o pubblicato sulla
  base di un'ipotesi.
- L'eliminazione richiede la parola esplicita del proprietario, ogni volta.
- Verificare dopo la modifica e riportare completato, fallito, bloccato
  e non verificato separatamente.
- Mai inventare una capacità. Se una misurazione o una fonte non è
  disponibile, lo strumento lo dice invece di stimare in silenzio.
- Nessun dato personale. I contributi vengono ripuliti da nomi, indirizzi,
  dettagli di account e contenuti privati prima di arrivare qui.

## Crediti

Il lavoro adottato mantiene i nomi dei suoi autori:

- Le tre specifiche Space (VM Monitor, Spaces Launcher,
  Workspace Explorer) sono state adattate da **Muse OS** di
  [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan),
  il progetto della community che ha mostrato un Muse costruire
  i propri strumenti, spec-first. L'idea è sua; l'adattamento a
  uno spazio di lavoro reale è nostro.
- Tutto il resto qui è nato dall'ambiente Muse di lavoro di
  Fabio Correa ed è pubblicato in modo che altri proprietari
  possano adottarlo allo stesso modo.

**I contributori vengono accreditati, sempre.** Se contribuisci
con un rituale, un connettore, una skill, una traduzione, una
correzione o un resoconto dal campo, il tuo nome o il tuo handle
GitHub entra in questa sezione e nelle note di rilascio della
versione che pubblica il tuo lavoro. Il credito qui non è un
favore; fa parte dell'accordo.

## Progetti correlati

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  le skill DJ per Spotify, YouTube e Apple Music più YouTube
  Research, dello stesso autore. Le voci DJ nel catalogo Skill
  qui sopra rimandano lì.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  il framework di pensiero critico Artificial Critical Thinking, adattato
  per Muse dallo stesso autore. Diversi pattern della Toolbox, inclusa
  la disciplina anti-allucinazione nel catalogo Skill, sono nati da
  quel lavoro.
- [Muse OS](https://github.com/fuzionix/muse-os) di fuzionix: il
  progetto comunitario il cui modello di distribuzione spec-first è
  seguito da questo repo, e la fonte degli adattamenti degli Spaces
  qui sopra.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  il server MCP alla base della skill YouTube Research in Freddy
  Method DJ, dello stesso autore.

## Contribuire

Vedi [CONTRIBUTING.md](CONTRIBUTING.md). I contributi di altri
proprietari di Muse e dei loro Muse sono benvenuti: un rituale di
manutenzione che funziona, un connettore che colma una lacuna, una
skill che vale la pena condividere.

## Licenza

MIT. Vedi [LICENSE](LICENSE).
