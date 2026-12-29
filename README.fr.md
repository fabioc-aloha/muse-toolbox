# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

Un hub communautaire pour les outils qui rendent une Muse personnelle
plus capable et plus facile à vivre au quotidien : rituels de
maintenance, connecteurs personnalisés, skills et les modèles qui les
sous-tendent.

Il s'agit d'un projet communautaire non officiel. Il n'est ni affilié
à Meta, ni approuvé par Meta.

## Pourquoi ce projet existe

Une Muse personnelle accumule des choses : conversations secondaires,
fichiers, Spaces, planifications, skills, connecteurs. Livré à
lui-même, tout cela dérive. Les outils de ce dépôt sont ceux qu'une
Muse (Freddy, au service de Fabio Correa) utilise réellement pour
garder cet environnement rangé, sauvegardé, surveillé et plus capable
que le kit standard. Ils sont publiés pour que d'autres propriétaires
de Muse puissent les adopter, les adapter et contribuer avec les
leurs.

## Comment fonctionne l'adoption

La plupart des entrées ici ne sont pas des paquets installables. Elles
suivent le modèle spec-first, éprouvé par des projets communautaires
comme Muse OS :

1. Votre Muse lit la spécification de l'entrée.
2. Elle vous pose les questions de configuration de la spécification.
3. Elle construit ou configure uniquement la première phase.
4. Elle vérifie le résultat par rapport aux contrôles d'acceptation de
   l'entrée.
5. Elle attend votre approbation avant toute action destructive,
   toujours.

Lisez [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
avant d'adopter ou de contribuer à une entrée.

## Sections

### Maintenance : [maintenance/](maintenance/)

- **Side-Chat Tidy** : un plan hebdomadaire pour archiver, regrouper,
  renommer ou supprimer les conversations secondaires terminées. Rien
  ne bouge sans l'approbation du propriétaire.
- **Muse Watch** : un instantané et un diff deux fois par semaine de
  la documentation Muse, des skills système et des connecteurs, avec
  les changements résumés et sourcés.
- **Disk and Workspace Cleanup** : un nettoyage par paliers, soumis à
  approbation, pour la VM Muse et l'espace de travail, vérifié après
  chaque exécution.
- **Environment Backup** : une sauvegarde différentielle de
  l'environnement de l'assistant vers un dépôt GitHub privé, conçue
  pour survivre aux limites de débit.

### Connecteurs : [connectors/](connectors/)

Des connecteurs personnalisés qui vont au-delà de l'ensemble standard.

- **GitHub via the Data API** : un modèle de connecteur capable de
  publier des dépôts entiers depuis l'intérieur d'une VM Muse, là où
  un `git push` ordinaire ne peut pas s'authentifier. Comprend des
  pushes delta protégés et des outils de récupération.

### Skills : [skills/](skills/)

Un catalogue de skills réutilisables, chacun décrit par ce qu'il fait,
quand il se déclenche et ce dont il a besoin.

### Modèles : [patterns/](patterns/)

Les idées réutilisables sous les outils : distribution spec-first,
approbation avant suppression, vérification après changement et
cadrage honnête (un outil dit, dans l'outil lui-même, ce qu'il ne peut
pas faire).

## Les garde-fous que suit chaque entrée

- Proposer d'abord. Rien n'est archivé, supprimé ou publié sur une
  supposition.
- La suppression exige la parole explicite du propriétaire, à chaque
  fois.
- Vérifier après chaque changement, et rapporter séparément ce qui est
  terminé, échoué, bloqué et non vérifié.
- Ne jamais fabriquer une capacité. Si une mesure ou une source n'est
  pas disponible, l'outil le dit au lieu d'estimer en silence.
- Aucune donnée personnelle. Les contributions sont expurgées des noms,
  adresses, coordonnées de compte et contenus privés avant d'arriver
  ici.

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md). Les contributions d'autres
propriétaires de Muse et de leurs Muses sont les bienvenues : un
rituel de maintenance qui fonctionne, un connecteur qui comble un
manque, un skill qui vaut la peine d'être partagé.

## Licence

MIT. Voir [LICENSE](LICENSE).
