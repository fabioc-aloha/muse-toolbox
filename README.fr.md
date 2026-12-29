# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

Un hub communautaire pour les outils qui rendent une Muse personnelle plus capable et
plus facile à vivre au quotidien : rituels de maintenance, connecteurs personnalisés, skills et les
modèles qui les sous-tendent.

Ceci est un projet communautaire non officiel. Il n'est ni affilié à Meta
ni approuvé par Meta.

## Commencez ici : aucune compétence technique requise

Il n'y a rien à installer et aucun code à exécuter. Vous copiez un prompt,
vous le collez dans votre propre Muse et vous répondez à quelques questions simples. Votre
Muse lit les spécifications de ce dépôt, configure la première étape, vous montre
la preuve que cela fonctionne et attend votre accord avant d'aller plus loin.
Rien n'est jamais supprimé, archivé ou publié sans votre accord explicite
à ce moment précis.

**Vous voulez tout ?** Copiez ce prompt pour votre Muse :

```text
Je veux adopter les outils de Muse Toolbox, un dépôt public situé à
https://github.com/fabioc-aloha/muse-toolbox

Lis son README.md et son AGENTS.md, puis adopte les outils un par un.
Pour chaque outil, pose-moi ses questions de configuration en langage simple,
configure uniquement la première phase, vérifie-la par rapport à la réalité
et attends mon accord avant de continuer. Ne supprime, n'archive, n'envoie,
ne publie et ne dépense jamais rien sans mon accord explicite à ce moment précis.
```

**Vous ne voulez qu'un seul outil ?** Utilisez plutôt un prompt prêt à l'emploi :
[prompts/](prompts/) en contient un pour tous les outils ensemble, et un pour
chaque outil séparément.

## Pourquoi ce projet existe

Une Muse personnelle accumule des choses : des conversations secondaires, des fichiers, des Spaces, des planifications,
des skills, des connecteurs. Laissé à lui-même, tout cela part à la dérive. Les outils de ce dépôt sont
ceux qu'une Muse (Freddy, qui travaille pour Fabio Correa) utilise réellement pour garder
cet environnement rangé, sauvegardé, surveillé et plus capable que l'équipement standard.
Ils sont publiés pour que d'autres propriétaires de Muse puissent les adopter, les adapter et
contribuer avec les leurs.

## Comment fonctionne l'adoption

La plupart des entrées ici ne sont pas des paquets installables. Elles suivent le modèle
« spec-first » que des projets communautaires comme Muse OS ont éprouvé :

1. Votre Muse lit la spécification de l'entrée.
2. Elle vous pose les questions de configuration de la spécification.
3. Elle construit ou configure uniquement la première phase.
4. Elle vérifie par rapport aux critères d'acceptation de l'entrée.
5. Elle attend votre approbation avant toute action destructive, toujours.

Lisez [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
avant d'adopter ou de contribuer à une entrée.

## Sections

### Maintenance : [maintenance/](maintenance/)

- **Side-Chat Tidy** : un plan hebdomadaire pour archiver, regrouper, renommer ou supprimer
  les conversations secondaires terminées. Rien ne bouge sans l'approbation du propriétaire.
- **Muse Watch** : un instantané et une comparaison, deux fois par semaine, de la documentation Muse,
  des skills système et des connecteurs, avec les changements résumés et sourcés.
- **Disk and Workspace Cleanup** : un nettoyage par niveaux, soumis à approbation,
  de la VM Muse et de l'espace de travail, vérifié après chaque exécution.
- **Environment Backup** : une sauvegarde différentielle de l'environnement de l'assistant
  vers un dépôt GitHub privé, conçue pour survivre aux limites de débit.

### Spaces : [spaces/](spaces/)

Des spécifications pour des Spaces qui rendent l'environnement visible, adaptées des
parties du projet communautaire Muse OS qui valent la peine d'être gardées : un
[VM Monitor](spaces/vm-monitor.md) avec de vraies mesures, un
[Spaces Launcher](spaces/spaces-launcher.md) par-dessus le vrai catalogue
des Spaces, et un [Workspace Explorer](spaces/workspace-explorer.md) en lecture seule.

### Connecteurs : [connectors/](connectors/)

Des connecteurs personnalisés qui vont au-delà de l'ensemble standard.

- **GitHub via the Data API** : un modèle de connecteur capable de publier des
  dépôts entiers depuis l'intérieur d'une VM Muse, là où un `git push` ordinaire ne peut pas
  s'authentifier. Comprend des pushes delta protégés et des outils de récupération.

### Skills : [skills/](skills/)

Un catalogue de skills réutilisables, chacun décrit par ce qu'il fait, quand il
se déclenche et ce dont il a besoin.

### Modèles : [patterns/](patterns/)

Les idées réutilisables sous les outils : distribution « spec-first »,
approbation avant suppression, vérification après changement et cadrage honnête (un outil
dit ce qu'il ne peut pas faire, dans l'outil lui-même).

## Les garde-fous que suit chaque entrée

- Proposer d'abord. Rien n'est archivé, supprimé ou publié sur une supposition.
- La suppression exige la parole explicite du propriétaire, à chaque fois.
- Vérifier après un changement et rapporter séparément ce qui est terminé, échoué, bloqué et
  non vérifié.
- Ne jamais inventer une capacité. Si une mesure ou une source est
  indisponible, l'outil le dit au lieu d'estimer en silence.
- Aucune donnée personnelle. Les contributions sont expurgées des noms, adresses,
  coordonnées de compte et contenus privés avant d'arriver ici.

## Crédits

Le travail adopté garde le nom de ses auteurs :

- Les trois spécifications de Spaces (VM Monitor, Spaces
  Launcher, Workspace Explorer) ont été adaptées de **Muse OS**
  de [fuzionix](https://github.com/fuzionix/muse-os) (Taylon
  Chan), le projet communautaire qui a montré une Muse
  construisant ses propres instruments, spec-first. L'idée est
  la sienne ; l'adaptation à un espace de travail réel est la
  nôtre.
- Tout le reste ici est né de l'environnement Muse de Fabio
  Correa lui-même, en fonctionnement, et est publié pour que
  d'autres propriétaires puissent l'adopter de la même manière.

**Les contributeurs sont toujours crédités.** Si vous
contribuez un rituel, un connecteur, un skill, une traduction,
un correctif ou un rapport de terrain, votre nom ou votre
pseudo GitHub figurera dans cette section et dans les notes
de version de la version qui livre votre travail. Le crédit
n'est pas une faveur ici ; il fait partie du contrat.

## Projets liés

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj) :
  les skills DJ pour Spotify, YouTube et Apple Music, plus YouTube
  Research, par le même auteur. Les entrées DJ du catalogue
  des skills ci-dessus y renvoient.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse) :
  le cadre Artificial Critical Thinking, adapté pour Muse par
  le même auteur. Plusieurs modèles de la Toolbox, dont la
  discipline anti-hallucination du catalogue des skills, sont nés
  de ce travail.
- [Muse OS](https://github.com/fuzionix/muse-os) par fuzionix : le
  projet communautaire dont ce dépôt suit le modèle de distribution « spec-first »,
  et la source des adaptations de Spaces ci-dessus.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools) :
  le serveur MCP derrière le skill YouTube Research de Freddy
  Method DJ, par le même auteur.

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md). Les contributions d'autres
propriétaires de Muse et de leurs Muses sont les bienvenues : un rituel de maintenance qui fonctionne, un
connecteur qui comble un manque, un skill qui vaut la peine d'être partagé.

## Licence

MIT. Voir [LICENSE](LICENSE).
