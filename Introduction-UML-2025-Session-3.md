# Retranscription de l'enregistrement de la session 3 du cours "Introduction UML" en style écrit

## Introduction et présentation de l'outil Reveal.js

Pour cette synthèse, un outil appelé Reveal.js a été utilisé. Cet outil permet de créer des présentations HTML dynamiques facilement partageables sur Internet. La navigation dans la présentation peut s'effectuer de manière verticale ou horizontale. En appuyant sur la touche "Escape", il est possible de visualiser la structure complète du cours avec l'ensemble des transparents. La navigation vers la gauche permet d'accéder aux différents transparents, tandis que la navigation verticale permet de se déplacer entre les sections. Cet outil permet de produire et de partager du contenu rapidement, sans nécessiter PowerPoint, uniquement avec un navigateur Web.

## Objectifs du cours

Le contenu préparé la semaine précédente constitue un résumé de la pensée systémique et du modèle objet par composants. L'objectif est d'expliquer comment aborder ces concepts d'un point de vue épistémologique et de présenter les liens et l'évolution dans l'ingénierie logicielle et l'ingénierie système.

### Objectifs de la première partie

1. Reclarifier la systémique et renforcer la compréhension de ce sujet
2. Reclarifier le paradigme objet et les composants
3. Expliquer le passage de l'objet au composant
4. Clarifier la terminologie associée

### Objectifs de la seconde partie

1. Comprendre UML comme langage de concepts
2. Distinguer les modèles abstraits et les diagrammes
3. Découvrir l'évolution Objets → Composants → Containers dans UML
4. Pratiquer la modélisation systémique avec différents diagrammes

## Introduction à PlantUML

L'outil PlantUML sera introduit durant cette séance. Il s'agit d'une approche de modélisation où l'on écrit du texte qui génère automatiquement les diagrammes souhaités. Son usage sera illustré durant la séance, avec une attention particulière portée à ses avantages et ses limitations. Des exemples de création de diagrammes avec ChatGPT seront également présentés, ainsi que les difficultés rencontrées et les limites de l'outil.

## L'importance de la modélisation

### Vérification et validation

Lors de la conception, il est nécessaire de produire des modèles qui seront ensuite vérifiés et validés. La vérification consiste à s'assurer que l'on répond bien aux exigences édictées au début concernant le système à concevoir, et que le modèle ou la solution proposée est consistant(e).

Pour tester qu'une solution fonctionne, plusieurs approches sont possibles :
- **Par conception** : la conception confère certaines qualités au système et vérifie les exigences
- **Par tests logiciels** : avec des cadres de test système comparant les résultats attendus et obtenus
- **Par maquettes physiques** : pour les systèmes physiques, avec des tests sur des prototypes réalisés

### Réduction des coûts et des délais

L'objectif est de réduire les coûts en effectuant les vérifications le plus tôt possible, en utilisant l'ordinateur pour simuler et effectuer des tests sur des éléments déjà éprouvés, avant même de réaliser le premier prototype physique.

Dans l'aéronautique, cette approche a permis de réduire par deux le temps de développement d'un avion au cours des vingt dernières années. Cela permet d'être les premiers sur le marché lorsqu'un nouveau besoin émerge, conférant ainsi un avantage compétitif significatif. La modélisation est donc cruciale car elle permet de réduire le temps de mise à disposition sur le marché, un élément extrêmement important dans le contexte concurrentiel actuel.

## La pensée systémique

### Définitions fondamentales

**La systémique** est une épistémologie, une manière de concevoir et d'analyser le monde réel, centrée sur les relations. Sa définition générale stipule qu'un système est un ensemble d'éléments en interaction dynamique, organisé en fonction d'un but ou d'une finalité.

On ne produit pas les objets pour le simple fait de les produire, mais en fonction d'un objectif et d'une finalité qui guident la conception. Modéliser pour modéliser ne sert à rien ; la modélisation est toujours au service d'un objectif, d'un but, d'un service que l'on veut rendre. C'est ce qui guide l'utilité d'un modèle et définit sa contribution.

### Comparaison avec la pensée analytique

**La pensée analytique** (ou réductionnisme) consiste à décomposer pour étudier les parties séparément, à chercher les causes et les liens linéaires, et vise la prédiction. On décompose un problème en problèmes plus petits, sachant que grâce aux relations de causalité, résoudre les problèmes de bas niveau permettra de résoudre le problème de plus haut niveau.

Cette approche est fréquemment utilisée en mathématiques pour les démonstrations. Elle est fortement ancrée dans la pensée française, en partie grâce à Descartes, figure majeure du réductionnisme.

### La pensée systémique (ou holistique)

Cependant, cette approche ne fonctionne pas dans tous les cas. Il est parfois nécessaire d'appliquer une **pensée systémique ou holistique** (du grec "holos" signifiant "tout"). Cette approche permet de :
- Relier et étudier les interactions entre systèmes
- Observer la dynamique et les liens circulaires
- Comprendre les liens de rétroaction
- Analyser l'évolution du système
- Viser l'adaptation (comme dans l'homéostasie des systèmes vivants)

### Les six principes clés de la systémique

#### 1. La totalité
Le système est un ensemble indivisible qui doit être considéré comme un tout. Si l'on enlève une partie, ce n'est plus le même système. **Le tout est plus que la somme des parties.**

**Exemple du corps humain** : Bien que constitué d'organes, eux-mêmes constitués de cellules, elles-mêmes constituées d'atomes, on ne peut pas prévoir le comportement d'une personne ou sa santé simplement en connaissant le fonctionnement des atomes. Il existe des niveaux d'organisation supérieurs qu'on ne sait pas relier aux niveaux inférieurs. Les parties et leur fonctionnement ne peuvent pas expliquer le comportement global.

Ce principe s'applique également aux organisations. Les critères de décision varient selon le niveau hiérarchique et l'échelle temporelle (court terme, moyen terme, long terme). Les décisions sont influencées par le contexte et le niveau de granularité, ce qui peut créer des incompréhensions entre les différents niveaux.

**Exemples de conséquences** :
- Dans les produits complexes (avions, voitures autonomes, lanceurs), une simple erreur d'arrondi dans les calculs peut entraîner la perte d'un lanceur spatial
- Une petite erreur à un endroit peut avoir des impacts énormes sur l'ensemble du système

#### 2. L'interaction
Les liens entre les parties du système et entre le système et son environnement externe sont essentiels. Dans un système d'information, ces interactions se traduisent par des flux de données et d'informations. Dans un système physique, il peut s'agir de flux de matière ou d'énergie.

UML est davantage orienté vers la partie informationnelle gérée par le logiciel, mais son extension SysML permet de traiter également l'ingénierie système au-delà de la pure ingénierie logicielle.

#### 3. La rétroaction (feedback)
Ce sont les boucles d'influence, le principe "action-réaction". Un système agit sur un autre système qui va réagir, créant ainsi des cycles pouvant aboutir à des situations d'équilibre stable ou instable, voire chaotiques où l'évolution n'est pas prévisible.

On peut formaliser les éléments d'action-réaction et, selon les circonstances, avoir des phénomènes complètement prévisibles ou imprévisibles. Il est possible de mettre le système dans une situation où il évolue dans une direction souhaitée en introduisant des corrections pour maintenir sa stabilité.

**Exemple de l'effet papillon** : Dans des films comme Jurassic Park, on illustre comment d'infimes modifications peuvent faire basculer un système. Le bruissement des ailes d'un papillon d'un côté de la planète peut théoriquement provoquer un ouragan de l'autre côté.

**Application en aéronautique** : Les accidents sont souvent le résultat de plusieurs petites défaillances simultanées. L'industrie aéronautique investit massivement dans la fiabilité, mais il arrive que plusieurs circonstances se conjuguent pour créer une situation imprévue. Après analyse, des corrections sont apportées dans une logique d'amélioration continue.

#### 4. L'organisation
La structure des relations définit le comportement. On assemble les éléments pour maîtriser et créer les interactions nécessaires : flux de communication, flux de matières, flux d'énergie. L'architecture est créée pour être cohérente avec le comportement attendu du système.

La conception prend en compte :
- Les situations opérationnelles
- La fabrication et la construction
- La réparation et la maintenance
- La logistique et l'approvisionnement en pièces de rechange
- Le recyclage et les impacts écologiques
- Le décommissionnement et la migration des données

L'objectif est de concevoir un système facile à produire, utiliser, maintenir, faire évoluer, recycler et décommissionner.

#### 5. La finalité (téléologie)
Un système doit être orienté vers un but. On ne produit pas un système gratuitement ; il y a toujours un objectif. Cet objectif n'est pas nécessairement financier. Le retour sur investissement (ROI) n'est pas le seul critère de viabilité d'un système.

Si on poussait le principe financier au maximum, il suffirait d'arrêter de produire pour ne rien dépenser, mais cela n'atteindrait aucune finalité fonctionnelle. Les finalités peuvent être :
- Fonctionnelles
- La réduction d'un risque
- La création d'une situation économiquement favorable

L'aspect financier est davantage une contrainte qu'une finalité en soi.

#### 6. L'émergence
Il s'agit d'une propriété nouvelle impossible à déduire des composants. Par exemple, on ne peut pas prédire comment les atomes s'associent pour créer des matériaux, qui forment des cellules, qui constituent finalement des êtres humains. Les propriétés d'un niveau d'organisation supérieur ne découlent pas directement des principes des éléments de niveau inférieur.

## Origine historique de la systémique

Plusieurs courants ont contribué au développement de la systémique :

1. **La théorie générale des systèmes** (1950) - Principe universel
2. **La cybernétique** - Centrée sur la régulation et le contrôle par rétroaction (Norbert Wiener)
3. **La systémique complexe** (années 1970) - Domaines sociaux, cognitifs, écologiques (Bateson, Von Foerster)

La systémique n'est pas née d'un point central unique. De nombreux domaines ont travaillé sur des sujets différents et ont convergé vers des problématiques communes, faisant émerger de manière plus formelle la notion de systémique et de systèmes de systèmes. Cette approche a également influencé l'ingénierie logicielle et l'ingénierie système, menant au développement de langages comme UML et SysML.

## Types d'approches systémiques

### 1. L'approche systémique "dure"
Modélisation mathématique en ingénierie et systèmes techniques. Utilisation de modèles de simulation et de production basés sur des équations mathématiques (outils comme Simulink).

UML et SysML ne relèvent pas directement de cette catégorie, mais peuvent s'y connecter via les **diagrammes paramétriques**. Ces diagrammes permettent d'intégrer des variables liées par des lois mathématiques dans le modèle. Avec des outils appropriés, il est possible de coupler les modèles UML/SysML avec des outils de simulation mathématique et des représentations géométriques 3D dynamiques.

Ces approches sont fortement utilisées dans la défense, les postes de contrôle, l'automobile et l'aéronautique pour simuler et analyser le comportement des systèmes.

### 2. L'approche systémique "molle"
Approches socio-techniques centrées sur la perception humaine, le management et l'accompagnement du changement. On trouve cette approche dans l'architecture d'entreprise et l'ingénierie logicielle, avec l'utilisation d'outils informatiques pour produire des modèles (et non de simples dessins).

### 3. L'approche systémique complexe
Systèmes adaptatifs et théorie du chaos. Application dans les écosystèmes économiques et la cognition. Utilisation parfois de l'intelligence artificielle pour traiter des phénomènes non formalisables mathématiquement.

**Exemple** : La reconnaissance visuelle pour les machines utilise des réseaux de neurones basés sur l'apprentissage statistique plutôt que sur des équations formelles. Cette approche est utilisée dans les véhicules autonomes, bien qu'elle ne soit pas prédictible à 100%.

## Le paradigme objet

### Origine et motivation

Le paradigme objet est une transposition des concepts systémiques au domaine du logiciel. Il a répondu aux problèmes majeurs rencontrés avec le paradigme Data-Process (comme Merise), où les données et les traitements étaient traités séparément.

**Problème principal** : Avec les données d'un côté et les traitements de l'autre, il était difficile de savoir quel processus modifiait l'état d'un objet, entraînant des systèmes instables ou dysfonctionnels. Ce problème était particulièrement critique pour les interfaces visuelles complexes avec de nombreux composants interdépendants.

### Solution apportée

L'idée du paradigme objet consiste à regrouper les données et les traitements au sein d'un même objet. Ces objets interagissent les uns avec les autres. Cette approche a commencé historiquement dans les années 1960 avec des langages comme Simula, et s'est progressivement développée.

### De la méthodologie au langage

Le besoin de concevoir ces systèmes a fait émerger plusieurs méthodologies hétérogènes. Le besoin d'unification a conduit au lancement du projet UML par Grady Booch, James Rumbaugh et Ivar Jacobson, qui visait initialement à produire une méthodologie unifiée. Ils ont réalisé qu'il fallait d'abord créer un langage.

**UML** (Unified Modeling Language) est ainsi né, s'inspirant du paradigme objet qui applique les concepts de la systémique, avec l'idée d'objets regroupant données et traitements.

### Concepts clés du paradigme objet

#### Classes et objets
On ne définit pas 10 000 objets un par un. On les regroupe en **classes d'objets** qui servent de canevas partagé. Les classes définissent :
- Les structures de données
- Les traitements (méthodes)

Lorsqu'on crée un objet (instance d'une classe), il encapsule les structures de données définies par la classe et peut appeler les fonctions définies pour cette classe, sans avoir besoin de les redéfinir pour chaque objet.

#### Structure et comportement
- **Attributs** : Définissent les états internes
- **Méthodes** : Définissent les comportements et actions
- **Séquences** : Peuvent être prédéfinies (diagrammes d'activité) ou dynamiques (diagrammes d'interaction basés sur action-réaction)

#### Encapsulation et interfaces
L'encapsulation est un principe fondamental. Comme dans les systèmes complexes où les éléments de bas niveau n'impactent pas forcément l'extérieur, on restreint ce qui est exposé à l'extérieur d'un objet en rendant accessible uniquement les éléments publics.

Une partie reste privée (le fonctionnement interne du composant), car le système est autonome et n'a pas besoin d'exposer ces détails. Ce principe implémente un aspect important des systèmes complexes : **le tout est plus que la somme des parties**, et chaque élément peut être autonome.

#### Interactions
Dans un système d'information, les interactions sont principalement formalisées sous forme d'**échange de messages**. Ces messages sont généralement des appels à des méthodes. Un composant appelle une méthode publique d'un autre objet en lui envoyant des messages. Lorsque l'objet réalise l'opération, il renvoie des messages de retour.

L'interaction se traduit donc par l'échange de messages via l'appel de méthodes exposées publiquement entre composants logiciels.

#### Composition et agrégation
La composition et l'agrégation d'objets permettent de créer des sous-systèmes. C'est une manière de traduire le concept du "tout et des parties". Cette formalisation doit représenter la complexité réelle du système à modéliser, en s'adaptant au domaine traité.

Le découpage du système en éléments permet de :
- Rendre les éléments plus maîtrisables
- Séparer les logiques de composants indépendants
- Favoriser la réutilisation

### Synthèse du paradigme objet

L'objet est une unité autonome dotée d'un état interne et d'un comportement, tout comme un système. C'est pourquoi les concepts d'objet et de système sont fortement liés et interreliés.

## Limites du paradigme objet

### Problèmes à grande échelle

Pour la conception interne d'une application, le paradigme objet fonctionne. Cependant, lorsqu'on souhaite intégrer et faire évoluer des systèmes à grande échelle, des limitations apparaissent :

1. **Granularité trop fine** : Les objets sont des microsystèmes difficiles à réutiliser hors contexte
2. **Couplage trop fort** : Dépendance au code, au langage et au runtime
3. **Contrats implicites** : Interactions non standardisées, absence de description des assemblages

### Le problème de l'héritage

L'héritage, mécanisme central du paradigme objet, pose des problèmes majeurs :

#### Cas d'étude : PDM Enablers

Les **PDM Enablers** sont une spécification de l'OMG (Object Management Group) pour les systèmes de gestion de données techniques (Product Data Management) dans l'ingénierie automobile, aéronautique et du bâtiment.

**Contexte** : Les intégrateurs aéronautiques travaillent avec de nombreuses entreprises et doivent partager des maquettes numériques distribuées dans des systèmes hétérogènes. L'objectif était de permettre l'interopérabilité entre plusieurs systèmes PDM distribués, implémentés par différents éditeurs avec des technologies hétérogènes.

**Méthodologie** : La spécification a été formalisée en UML, en utilisant CORBA (Common Object Request Broker Architecture) comme middleware. Le paradigme utilisé était le paradigme objet, avec une utilisation extensive de l'héritage.

**Problème rencontré** : Dans le framework PDM Enablers, tous les objets métier héritaient de multiples spécifications de bas niveau (lockable, documentable, versionnable, etc.). Ces éléments renvoyaient à d'autres spécifications de l'OMG créées indépendamment.

**Résultat de l'expérimentation** : Quatre étudiants ont tenté de créer un serveur PDM à partir de ces spécifications en six mois. En suivant la chaîne d'héritage, ils ont été obligés d'ouvrir et d'étudier l'ensemble des spécifications de l'OMG de bas niveau. Au bout de six mois, ils n'avaient produit aucune ligne de code et n'avaient pas réussi à spécifier complètement le système.

**Conséquences pour l'industrie** :
- Impossibilité de réaliser un démonstrateur complet
- Incompatibilité au niveau des implémentations de bas niveau entre produits concurrents
- Échec de l'interopérabilité recherchée

#### Analyse du problème

L'héritage crée une **rigidité structurelle** et un **couplage fort**. Un objet métier de haut niveau agrège de nombreuses fonctionnalités qui contraignent l'utilisation de spécifications de bas niveau. Ces spécifications peuvent être implémentées différemment par les éditeurs, rendant impossible la compatibilité.

Lorsqu'un système est suffisamment complexe et qu'on travaille sur des systèmes de systèmes, l'héritage devient trop contraignant. Il rigidifie les systèmes, va à l'encontre de la réutilisabilité et crée des interdépendances problématiques entre différents niveaux de granularité.

### Conséquences technologiques

Cette limitation de l'objet a eu des conséquences importantes. De nouvelles technologies comme les **Web Services** sont devenues populaires, et beaucoup ont abandonné les spécifications de qualité précédentes uniquement à cause du changement de technologie.

Bien que CORBA 3 ait intégré la notion de composants et de containers (implémentée dans les Enterprise Java Beans), la spécification PDM Enablers n'a jamais été corrigée pour adopter une approche composant qui aurait éliminé les héritages problématiques. Cette évolution n'a jamais vu le jour.

Aujourd'hui, les difficultés de collaboration entre programmes et membres de programmes persistent dans les projets industriels. L'intégration de produits logiciels reste coûteuse et complexe, même pour les grandes suites logicielles.

## Le paradigme composant

### Motivation

Le paradigme composant vise à corriger les limitations du paradigme objet en déplaçant le centre de gravité vers une **interopérabilité basée sur des contrats** entre systèmes et éléments de différents niveaux d'agrégation.

### Comparaison objet vs composant

| Aspect | Paradigme Objet | Paradigme Composant |
|--------|----------------|---------------------|
| **Unité de base** | Objet (instance d'une classe) | Ensemble d'objets |
| **Vision** | Système clos avec interactions internes | Système ouvert avec inter-applications |
| **Définition** | Conception intégrée a priori | Définition indépendante, intégration a posteriori |
| **Couplage** | Fort, références directes | Faible, interfaces standard |
| **Interopérabilité** | Locale | Hétérogénéité, multi-langage, multi-plateforme |

### Le système ouvert

Dans le paradigme composant, les composants sont définis indépendamment et intégrés a posteriori. On ne connaît pas nécessairement à l'avance dans quels systèmes un composant sera utilisé. Le composant doit donc être défini indépendamment, éventuellement fabriqué, puis d'autres systèmes pourront l'utiliser s'il possède les caractéristiques nécessaires :
- Besoins fonctionnels
- Interopérabilité
- Compatibilité d'interface

**Analogie avec le bâtiment** : Les portes sont produites selon des dimensions standard sans connaître les bâtiments où elles seront installées. Lors de la construction d'un immeuble, on choisit des tailles standard pour faciliter l'intégration et réduire les coûts. Toute porte conforme à la spécification standard peut être intégrée dans n'importe quel bâtiment respectant cette norme.

### Le contrat d'interface

Le **contrat d'interface** est fondamental. C'est la spécification ou la norme qui guide l'approche orientée composant. Parce qu'elle existe :
- Les composants peuvent être produits en avance
- Les concepteurs peuvent les intégrer facilement et à moindre coût

La notion importante est la **conformité à la norme**. Si les éléments de bas et de haut niveau sont conformes à la norme, ils peuvent être intégrés et fonctionner correctement ensemble sans coût excessif.

**En logiciel** : Un objet "interface" en UML est une spécification du lien entre deux éléments à intégrer. Il s'agit d'un contrat qui assure que, si les deux systèmes sont conformes, ils pourront communiquer de manière appropriée, tant au niveau structurel que sémantique.

### Couplage fort vs couplage faible

**Couplage fort (objet)** :
- Système intégré où toutes les pièces sont connues à l'avance
- Imbrication sans nécessité d'hétérogénéité
- Optimisation de la performance
- Références directes
- Plus simple en développement

**Couplage faible (composant)** :
- Interfaces standard
- Mises en correspondance
- Composants interchangeables
- Plus de code nécessaire
- Parfois moins performant
- Composition dynamique possible

**Analogie aéronautique : les nacelles** : Une nacelle sert d'interface entre un moteur et la structure d'un avion. Elle permet d'adapter des moteurs de formes différentes à un même avion. Ainsi :
- Le même moteur peut être monté sur plusieurs avions différents
- Un même avion peut recevoir différents moteurs de différents constructeurs
- Les compagnies aériennes peuvent choisir selon leurs contraintes (politiques, contrats de maintenance)

**En logiciel** : On peut choisir de ne travailler qu'avec Oracle (couplage fort, accès direct, plus performant) ou utiliser une spécification générique (JDBC en Java) permettant de changer facilement de fournisseur de base de données, au prix d'une performance légèrement réduite.

### Complémentarité des paradigmes

Dans UML 2, tout est prévu pour les composants, mais la notion d'héritage n'a pas été supprimée. L'héritage, utilisé à bon escient avec une architecture appropriée, permet une réutilisabilité puissante. Les deux paradigmes ensemble rendent UML 2 extrêmement puissant, à condition d'être utilisés correctement selon les besoins.

## Le problème de l'héritage

### Violation de l'autonomie

L'héritage viole l'autonomie des sous-systèmes :
- Le couplage vertical est figé
- Modifier le parent casse l'enfant
- Confusion entre taxonomie ("est un") et composition ("fait partie de")

**Exemple PDM Enablers** : Une entité "manageable" hérite de "lockable", ce qui signifie que l'entité elle-même gère son propre verrouillage. En réalité, dans une approche composant, le service de verrouillage est externe aux entités gérées. On n'est pas obligé d'être compatible sur la manière de verrouiller ; c'est quelque chose qui se fait à l'extérieur.

### Correction : du type à l'interaction

**Approche objet (héritage)** :
- Relation d'essence statique
- Réutilisation de code
- Rigide, couplage fort
- "Souple comme un verre de montre"

**Approche composant (contrat)** :
- Relation fonctionnelle et dynamique
- Réutilisation de service ou module
- Flexible, adaptable
- Assemblage, reconfiguration possible

**Exemple du verrouillage** : Au lieu d'hériter d'une fonctionnalité de verrouillage, on définit un module de verrouillage indépendamment et on utilise le service qu'il fournit. Le module de verrouillage s'applique au code de la logique métier, sans être intégré dans sa définition.

### Nature de la relation

- **Héritage** : Définit ce qu'est un objet (essence)
- **Contrat** : Définit ce que fait un objet (fonction)

Le verrouillage ne fait pas partie de l'essence d'un objet métier. C'est un contrat appliqué au runtime par le système de verrouillage.

### Conséquences

**Héritage** : Rigidité structurelle, difficile à reconfigurer
**Composant** : Flexibilité, assemblage, désassemblage, restructuration

Dans le paradigme objet, la confusion avec les taxonomies (nature des choses) empêche la construction par blocs modulaires. Le paradigme composant permet de construire, déconstruire et reconfigurer facilement.

## Synthèse : de la taxonomie à l'écosystème

### Changement de paradigme

Le composant libère la notion systémique de la logique d'héritage hiérarchique (liée aux ontologies, au générique-spécifique). Ce mélange entre sens et structure empêche de travailler efficacement sur les systèmes de systèmes.

### Nouvelle logique

Le paradigme composant transpose tout dans une **logique de coopération contractuelle et dynamique**, fondement réellement utile pour l'industrie. UML 2 complète l'approche objet pour répondre aux nouveaux besoins industriels de conception de systèmes d'information.

### Systèmes d'information et écosystèmes

Les systèmes d'information dépassent le cadre d'une seule entreprise :
- Collaboration entre plusieurs entreprises via Internet
- Institutions gouvernementales et européennes
- Réglementation à respecter
- Multiples systèmes d'information interconnectés via le Web

Le niveau de complexité est bien supérieur à celui d'une entreprise isolée. Une entreprise collabore avec :
- Ses clients
- Ses fournisseurs
- Les autorités réglementaires
- Son environnement économique

Penser "système d'information" ou "application" isolément n'est pas le bon niveau de granularité. Il faut travailler au niveau :
- Des applications
- Des systèmes d'information
- Des écosystèmes numériques
- Des organisations travaillant ensemble dans un environnement contraint

Sans la notion de composition et de composants, cette complexité ne peut être maîtrisée.

### Le langage comme outil de maîtrise

Le langage n'est pas complexe en soi ; il permet de maîtriser la complexité qui nous entoure. Sans outils dotés de l'expressivité appropriée, il est impossible de maîtriser cette complexité intrinsèque à notre environnement et à nos objectifs.

La complexité n'est pas liée au langage, mais toujours au système considéré et aux objectifs visés. Sans langage approprié, on perd toute maîtrise. Les principes et concepts présentés constituent une étape de compréhension importante pour appréhender les besoins auxquels répondent UML et SysML. Ces langages sont des facilitateurs, non des contraintes.

Un tableau Excel ou un simple dessin ne suffisent pas pour concevoir des systèmes d'information, des systèmes applicatifs ou pour collaborer numériquement. La valeur de langages comme UML ne peut se comprendre qu'en ayant bien assimilé les concepts de systémique, de paradigme objet et de paradigme composant.

## Glossaire des termes clés

### Systémique
Approche scientifique et épistémologique qui étudie les systèmes comme des ensembles d'éléments en interaction avec leur contexte.

### Système
Ensemble d'éléments en interaction dynamique, organisé en fonction d'un but ou d'une finalité.

### Paradigme
Cadre conceptuel qui structure la manière de penser et d'aborder les problèmes dans un domaine donné.

### Paradigme objet
Transposition des concepts systémiques au domaine du logiciel, avec regroupement des données et traitements au sein d'objets autonomes.

### Paradigme composant
Extension du paradigme objet privilégiant l'interopérabilité par contrats, la composition dynamique et le couplage faible.

### Héritage
Mécanisme de programmation orientée objet permettant à une classe de dériver d'une autre, héritant de ses propriétés et méthodes. Peut créer un couplage fort problématique à grande échelle.

### Encapsulation
Principe de dissimulation des détails d'implémentation internes d'un objet, en n'exposant qu'une interface publique.

### Couplage
Degré d'interdépendance entre composants logiciels. Le couplage fort crée des dépendances rigides ; le couplage faible favorise la flexibilité.

### Cohésion
Degré auquel les éléments d'un module ou composant sont liés fonctionnellement. Une forte cohésion est souhaitable.

### Abstraction
Processus de simplification consistant à extraire les caractéristiques essentielles d'un concept en omettant les détails non pertinents.

### Réutilisabilité
Capacité d'un composant logiciel à être utilisé dans différents contextes ou systèmes. Le paradigme composant favorise la réutilisabilité par assemblage.

### Interopérabilité
Capacité de systèmes hétérogènes à fonctionner ensemble, communiquer et échanger des informations de manière efficace.

### Composant logiciel
Unité modulaire et autonome de logiciel, définie par des interfaces contractuelles, pouvant être déployée et composée indépendamment.

### Hiérarchie (en programmation)
Organisation structurée en niveaux, où les éléments de niveaux supérieurs dépendent ou héritent des éléments de niveaux inférieurs.

### Polymorphisme
Capacité d'une interface à représenter différents types d'objets, permettant un traitement uniforme d'objets de classes différentes.

### Composition
Mécanisme d'assemblage d'objets ou composants pour créer des structures plus complexes, où le tout contient ses parties.

### Ségrégation des responsabilités
Principe de conception visant à séparer les différentes préoccupations et responsabilités en modules distincts, facilitant la maintenance et l'évolution.

### Sémantique
Signification des concepts et des relations dans un modèle, au-delà de leur structure formelle.

### Émergence
Propriété ou comportement d'un système qui apparaît au niveau global sans être directement déductible des propriétés de ses composants individuels.

### Contrat
Spécification formelle définissant les interfaces, les obligations et les garanties entre composants ou systèmes, permettant leur intégration indépendante.

## Recommandations pédagogiques

### Niveau de connaissance requis

Il n'est pas nécessaire de connaître ces définitions par cœur dans les moindres détails. L'objectif est de **comprendre globalement** les concepts et leurs relations. Pour l'évaluation (QCM), il y aura quelques questions simples de type vrai/faux sur la pensée analytique et la pensée systémique, ainsi que sur les paradigmes objet et composant.

### Focus sur la compréhension

L'accent est mis sur la **compréhension de la philosophie** derrière ces langages plutôt que sur la mémorisation exhaustive. Cette compréhension permet de :
- Mieux appréhender la modélisation
- Utiliser correctement ces outils en contexte professionnel
- Savoir quand et pourquoi utiliser tel ou tel diagramme
- Éviter les mauvaises utilisations

### Approche pratique

Les étudiants possèdent les capacités pour rapidement maîtriser les aspects techniques en consultant la documentation (un à deux jours suffisent pour les détails). L'important est d'avoir :
- Une vue panoramique
- Une compréhension globale du fonctionnement
- L'intuition de quel diagramme utiliser pour quelle question

### Nature du cours

Ce cours n'est pas un cours technique traditionnel d'initiation à UML pour techniciens. L'objectif est de :
- Partager le **contexte** et la **motivation** derrière ces langages
- Comprendre **pourquoi** et **quand** les utiliser
- Appréhender leur **valeur ajoutée** en situation réelle
- Rendre les concepts moins abstraits par des exemples concrets

### Utilisation des exemples

Le support de cours contient de nombreux exemples destinés à :
- Rendre les concepts plus concrets
- Illustrer les principes abstraits
- Faciliter la compréhension

Tous les exemples ne sont pas à retenir ; ils servent à clarifier progressivement les principes fondamentaux.

### Évolution progressive

Les concepts théoriques seront illustrés par des cas de plus en plus concrets au fil des sessions. L'objectif est de rendre les principes :
- Compréhensibles
- Pragmatiques
- Applicables en pratique

### Interaction et questions

Les étudiants sont encouragés à :
- Relire le cours
- Poser des questions sur les points non clairs
- Partager leurs interrogations pour permettre des clarifications
- Demander des explications différentes si nécessaire

## Utilisation de ChatGPT comme outil pédagogique

### Cas d'usage approprié

ChatGPT peut être utile pour :
- Trouver des exemples d'illustration dans des domaines inconnus
- Obtenir des analogies pour faciliter la compréhension
- Se mettre rapidement au niveau sur un sujet
- Générer des diagrammes initiaux

### Exemple pratique : l'hydrologie

Suite à une question sur l'application des concepts au domaine de l'hydrologie et de la gestion des ressources en eau, ChatGPT a fourni une analogie structurée avec le corps humain :

**Niveau 1 - Système global** : Bassin versant / cycle hydrologique planétaire
- Comportements émergents : régime hydrologique global, alternance des saisons, résilience face aux sécheresses

**Niveau 2 - Sous-systèmes fonctionnels** : Atmosphère, sol, rivières, nappes, glaciers, zones humides
- Comportements émergents : régulation des débits, stabilisation des niveaux, inertie climatique

**Niveau 3 - Processus locaux** : Filtration, évapotranspiration, écoulement de surface
- Comportements émergents : hydrographes de crue et décrue

**Niveau 4 - Niveau moléculaire** : Mouvement des molécules, réactions chimiques, flux énergétiques
- Propriétés physiques de l'eau conditionnant le reste du système

### Limites et précautions

**Important** :
1. Toujours **vérifier et valider** les informations fournies
2. Ne jamais faire confiance aveuglément
3. Considérer l'outil comme une aide, non un substitut à l'apprentissage
4. L'acquisition de connaissances propres reste indispensable
5. La capacité de validation est une compétence d'ingénierie essentielle

### Valeur ajoutée réelle

Tout le monde peut utiliser ChatGPT, mais la valeur réside dans :
- La capacité de **valider** les informations
- Le **savoir-faire** pour en faire quelque chose d'utile
- La **compréhension** permettant d'adapter et d'appliquer correctement

C'est cela qui est enseigné dans les formations, au-delà du simple usage d'outils.

## Orientation et suite du cours

### Contenu à venir

La suite du cours abordera :
1. Le paradigme composant en détail
2. La modélisation UML et SysML
3. Les différents types de diagrammes et leurs usages
4. Des cas pratiques dans divers domaines
5. L'utilisation de PlantUML pour la génération de diagrammes

### Complexité apparente vs complexité maîtrisée

Les concepts peuvent paraître abstraits initialement, mais ils deviendront progressivement :
- Plus clairs
- Plus concrets
- Plus pragmatiques
- Directement applicables

### Format des sessions

Les prochaines sessions alterneront :
- Enseignement à distance (Zoom)
- Sessions l'après-midi
- Journées complètes en décembre
- Sessions en présentiel pour finaliser le cours (plus convivial)

## Conclusion

### Récapitulatif des points clés

1. **La systémique** est une approche épistémologique centrée sur les relations et les interactions
2. **Le paradigme objet** a transposé la systémique au logiciel mais présente des limites à grande échelle
3. **Le paradigme composant** corrige ces limites par des contrats, un couplage faible et une composition dynamique
4. **L'héritage** peut être problématique dans les systèmes complexes distribués
5. **UML et SysML** sont des langages permettant de maîtriser la complexité, non de la créer

### Objectif pédagogique global

Comprendre le **contexte**, les **motivations** et la **philosophie** derrière ces langages pour :
- Les utiliser correctement
- Savoir quand et pourquoi les employer
- Éviter les erreurs d'usage
- Appréhender leur réelle valeur ajoutée

### Message final

Ces langages ont été créés pour répondre à des besoins industriels réels et des problématiques concrètes. Comprendre ce contexte est essentiel pour en faire bon usage. Sans cette compréhension, on risque de :
- Les utiliser incorrectement
- Les considérer comme inutilement complexes
- Manquer leur véritable valeur

La complexité est dans le monde réel et dans les systèmes que nous devons concevoir. UML et SysML sont des outils pour la maîtriser, non pour la créer.

---

*Note : Ce document constitue une version rédigée du cours oral sur la pensée systémique et la modélisation UML/SysML. Il a été restructuré et réorganisé pour faciliter la lecture et la compréhension, tout en conservant l'intégralité du contenu pédagogique.*