# Points clés

* UML est un langage de modélisation standardisé, pas une simple méthode de dessin, permettant de formaliser des systèmes complexes
La distinction entre dessiner et modéliser est fondamentale : le dessin est statique, le modèle est manipulable par des outils informatiques
UML version 2.5 intègre le paradigme objet et le paradigme composant pour mieux gérer la complexité

* Trois niveaux de modèles : CIM (Computer Independent Model), PIM (Platform Independent Model), PSM (Platform Specific Model)

* L'outil Papyrus implémente précisément UML 2.5 mais présente des défis d'interface et de stabilité
Les diagrammes de séquence, d'activité et composites sont particulièrement expressifs pour la conception de systèmes

## Sujets discutés

### Récapitulatif des sessions précédentes et objectifs de la session

Le cours a commencé par un rappel du contenu des sessions antérieures avant d'introduire les travaux pratiques du jour.
Détails

*  Un document récapitulatif est disponible avec les vidéos des cours précédents sur YouTube
*  La session se concentrera sur les diagrammes de séquence, d'activité et composites
*  L'exercice consiste à produire avec Papyrus le modèle développé précédemment


#### Conclusion

*  La session sera axée sur la pratique avec Papyrus
*  Les étudiants doivent continuer l'exercice commencé lors de la session précédente

### Philosophie et contexte d'utilisation d'UML

Il a été expliqué que le positionnement d'UML dans le contexte industriel et son utilité pour les ingénieurs.

#### Détails
* Les étudiants sont des ingénieurs de divers domaines qui peuvent ne jamais utiliser UML directement mais doivent comprendre son utilité
* UML n'est pas un simple outil de dessin comme Visio ou PowerPoint, mais un langage pour gérer la complexité de systèmes avec 200 diagrammes
* La modélisation permet une production collective sur des systèmes complexes impliquant de nombreuses personnes
* Dans l'industrie aéronautique (A380, A320), de nombreux acteurs travaillent ensemble et ont besoin d'un langage commun
* UML est utilisé dans le développement de systèmes d'information et de systèmes mécatroniques (via SysML)

#### Conclusion
* UML est essentiel pour la collaboration sur des systèmes complexes multi-acteurs
* La standardisation permet la communication entre différentes disciplines et entreprises
* Les étudiants doivent comprendre la valeur ajoutée de la modélisation même s'ils ne sont pas développeurs

### Paradigmes objet et composant

Il a été détaillé l'évolution des paradigmes de modélisation et leur importance dans UML.

#### Détails

* Le paradigme objet consolide les données et les traitements pour maîtriser la complexité
* L'héritage dans UML version 1 créait des arbres complexes mélangeant aspects techniques et métier
* Exemple d'un projet de six mois où des étudiants n'ont pas pu écrire une ligne de code à cause de la complexité des spécifications
* Le paradigme composant sépare les aspects métier des aspects techniques via des conteneurs
* UML 2.5 enrichit la formalisation avec le concept de structure interne des composants

#### Conclusion

* La séparation des préoccupations (Separation of Concern) est essentielle
* Le paradigme composant résout les problèmes d'héritage complexe
* UML 2 offre une meilleure gestion des niveaux de complexité

### Différence entre dessin et modélisation

Il y a une distinction fondamentale entre dessiner et modéliser.

#### Détails

* Dessiner avec Visio ou PowerPoint ne permet pas d'automatisation ni de manipulation par des outils
* Un dessin est statique et mort, seul l'humain peut l'interpréter
* Un modèle doit être manipulable par des outils pour générer de la documentation, faire des simulations, générer du code
* Le modèle est destiné aux humains mais aussi aux outils d'automatisation
* PlantUML génère des dessins à partir de texte mais ne permet pas d'interaction visuelle pour la conception

#### Conclusion

* La modélisation crée de la valeur industrielle via l'automatisation
* Les outils de modélisation doivent maintenir la cohérence entre représentation visuelle et modèle conceptuel
* Le dessin seul ne suffit pas pour les systèmes complexes

### Structure des outils de modélisation et Papyrus

Il a été  expliqué l'architecture des outils de modélisation et les spécificités de Papyrus.

#### Détails

* Les outils de modélisation ont généralement un explorateur de modèle en structure hiérarchique
* L'explorateur ne montre pas les relations entre éléments, d'où la nécessité des diagrammes visuels
* Papyrus implémente précisément UML 2.5 mais présente des problèmes de stabilité (erreurs, plantages)
* L'interface de Papyrus est très riche mais peu guidante, ce qui peut intimider les utilisateurs
* Les outils devraient être configurés et simplifiés selon la méthode utilisée

#### Conclusion

* Papyrus est puissant mais complexe à utiliser
* L'interface visuelle est nécessaire pour comprendre les relations entre éléments
* Une configuration adaptée à la méthode améliorerait l'utilisabilité

### Niveaux d'utilisation d'UML

L'apprentissage d'UML a été comparé à l'apprentissage d'une langue.

#### Détails

* UML est comme une langue : on n'a pas besoin de connaître tout le vocabulaire pour un usage quotidien
* Exemple de l'imparfait du subjonctif en français : fait partie de la langue mais rarement utilisé
* On utilise généralement 20 pour cent des constructions 80 pour cent du temps
* Connaître tout UML n'est pas nécessaire, il faut l'adapter au contexte et aux besoins
* UML doit être utilisé dans un cadre méthodologique et collectif en entreprise

#### Conclusion

* L'utilisation d'UML doit être pragmatique et adaptée aux besoins
* La valeur est créée par un usage collectif et méthodique
* Il faut identifier où la modélisation crée de la valeur dans les processus

### Relations et associations dans les diagrammes de classes

La modélisation des relations entre entités avec une démonstration pratique a été détaillée.

#### Détails

* Exemple de la relation employeur-employé entre Entreprise et Personne
* Différence entre data property (attributs simples) et object property (liens vers d'autres objets)
* Une association capture plus d'informations qu'une simple propriété objet
* Les associations ont un nom, deux extrémités nommées, une visibilité, une navigabilité
* La multiplicité permet de contraindre le nombre d'instances dans la relation
* La navigabilité détermine si on peut naviguer d'un objet à l'autre dans le modèle

#### Conclusion

* Les associations UML sont plus riches que de simples pointeurs
* La formalisation précise des relations est essentielle pour capturer la sémantique métier
* Les contraintes de multiplicité peuvent être descriptives (réalité) ou prescriptives (règles)

### Association Class (Classe d'association)

Le concept d'Association Class pour enrichir les relations a été présenté.

#### Détails

Une association simple ne permet pas d'ajouter des attributs à la relation elle-même
L'Association Class combine les notions de classe et de relation
Permet d'ajouter des informations temporelles (date de début, date de fin) à une relation
L'Association Class intègre les attributs d'une entité et les extrémités de relation
C'est un objet composite qui représente une relation enrichie

#### Conclusion

* L'Association Class résout le problème d'attribution de données aux relations
* C'est une construction UML qui combine classe et association
* Permet de modéliser des relations complexes avec leurs propres propriétés

### Modèles CIM, PIM et PSM

Il a été expliqué les trois niveaux de modélisation dans l'approche MDA (Model Driven Architecture).

#### Détails

* CIM (Computer Independent Model) : modèle conceptuel du domaine métier, indépendant de l'informatique
* PIM (Platform Independent Model) : modèle de spécification de l'application, indépendant de la plateforme technique
* PSM (Platform Specific Model) : modèle d'implémentation adapté à la plateforme technique cible
* Exemple avec SQL : les associations doivent être transformées en tables de jointure
* La navigabilité et l'appartenance au classifier sont des préoccupations d'implémentation, pas de conceptualisation
* On dérive des modèles spécifiques sans polluer le modèle métier avec des détails techniques

#### Conclusion

* La séparation des niveaux de modélisation applique le principe de Separation of Concern
* Chaque niveau a son public : utilisateurs (CIM), concepteurs (PIM), développeurs (PSM)
* Cette approche permet de changer de technologie sans refaire toute la spécification

### Analogie avec l'automobile et séparation des préoccupations

I a été utilisé l'analogie de l'automobile pour illustrer la séparation des préoccupations.

#### Détails

* Celui qui construit une voiture n'a pas besoin de connaître le code de la route
* Celui qui conduit n'a pas besoin de savoir comment fonctionne le moteur
* Le conducteur doit juste savoir faire la vidange et mettre de l'essence
* Les systèmes empêchent de mettre le mauvais carburant (heureusement selon NICOLAS)
* Une application est comme une voiture : il faut considérer la perspective utilisateur et la perspective fabricant

#### Conclusion

* La séparation des préoccupations s'applique à tous les systèmes d'ingénierie
* Chaque acteur a besoin d'informations différentes selon son rôle
* Les modèles doivent être adaptés à leur public cible

### Abstraction et modélisation organisationnelle

Il a été abordé la question de l'abstraction et de la modélisation de concepts non physiques.

#### Détails

* La modélisation 3D CAO est utile pour la physique et la géométrie
* Pour modéliser des fonctions, processus, organisations, il faut travailler sur l'abstraction
* Les systèmes logiciels ne sont pas concrets, c'est de la logique
* UML et SysML permettent de modéliser des abstractions : fonctions, services, processus, organisations
* Exemple de cours sur la modélisation d'entreprise où les étudiants étaient perplexes
* Référence à la Révolution industrielle et la rationalisation du travail à la chaîne

#### Conclusion

* L'abstraction est nécessaire pour modéliser des concepts non physiques
* UML est conçu pour formaliser des abstractions
* La capacité de conceptualisation est une compétence importante en ingénierie

### Limites et critiques d'UML

Il a  été évoqué les limites d'UML et les directions futures.

#### Détails

* Les diagrammes statiques imprimés ne permettent pas l'interaction
* L'intervenant développe un outil de carte sémantique permettant d'interagir avec le modèle comme un GPS
* L'avenir est d'avoir des modèles interrogeables et explorables automatiquement
* Aujourd'hui, les outils sont perçus comme générateurs de documentation plutôt que d'aide à la créativité
* Cela freine le déploiement des pratiques basées sur les modèles

#### Conclusion

* UML a des défauts liés à l'interaction avec les diagrammes
* Les outils doivent évoluer vers plus d'interactivité et d'exploration
* La visualisation statique limite l'utilité de la modélisation

### Contexte industriel et valeur de la modélisation

Il est important de créer de la valeur avec la modélisation.

#### Détails

La modélisation a un coût, elle doit créer de la valeur

* Il faut identifier où elle rationalise les processus de travail
* On ne fait pas des modèles pour des modèles
* Les modèles doivent être réutilisables, utiles, gérés dans le temps, maîtrisés, disponibles
* Les modèles ont les mêmes contraintes qu'un document mais doivent aussi être interprétables par des machines
* Les modèles permettent la génération de documentation, simulation, génération de code

#### Conclusion
    La modélisation doit s'inscrire dans une démarche industrielle créatrice de valeur
    Les modèles servent à la fois aux humains et aux automates
    La qualité des modèles est essentielle pour l'automatisation

### Rôles et métiers dans l'ingénierie logicielle

L'intervenant a décrit les différents métiers impliqués dans le développement de systèmes.

#### Détails

* Analyse des besoins métier : un métier en soi
* Développement : un métier différent avec des technologies variées
* Architecte technique : choisit les bonnes technologies selon les besoins
* Support client : aide les utilisateurs, gère les bugs et problèmes
* Tous ces métiers doivent être cohérents et le modèle est le fil conducteur

#### Conclusion

* Différents métiers interviennent dans le cycle de développement
* Le modèle assure la cohérence entre tous les points de vue
* Chaque métier a ses propres préoccupations et besoins

### Problèmes techniques avec Papyrus

L'intervenant a mentionné les difficultés rencontrées avec l'outil Papyrus.

#### Détails

* Papyrus génère beaucoup d'erreurs et plante fréquemment, notamment la dernière version (7.1)
* L'interface n'est pas très conviviale comparée à d'autres outils du marché
* La palette d'objets est riche mais peu guidante
* Les étudiants ont probablement eu des difficultés en manipulant l'outil
* Une version plus récente a été testé durant la session(6.7) et semble plus robuste

#### Conclusion

* Papyrus est puissant mais instable et difficile à utiliser
* Les problèmes techniques peuvent décourager les utilisateurs
* Une meilleure configuration et interface seraient nécessaires
* Recommandation: en cas d'impossibilité de travailler avec la version 7.1, installer la 6.7
* Leçon: il est fondamentale quand on a besoin de modéliser de tester la robustesse de l'application de modélisation, pour usage personnel mais encore plus pour une équipe, un projet, un programme ou une entreprise. La modélisation en tant qu'approche d'industrialisation avec la création d'une "usine logicielle" requiert une chaîne de production robuste.


### Actions à suivre

#### Étudiants

* Continuer l'exercice de production du modèle avec Papyrus
* Intégrer les diagrammes créés avec ChatGPT et PlantUML dans Papyrus
* Explorer les diagrammes de séquence, d'activité et composites
* Consulter le document récapitulatif et les vidéos des sessions précédentes si nécessaire

#### Intervenant

* Fournir le support avec les diagrammes préparés à la fin de la journée
* Intégrer les transparents au fur et à mesure
* Résoudre les problèmes d'installation de la dernière version de Papyrus