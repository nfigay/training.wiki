# Introduction UML - Session 4

## 1. Introduction : Contexte et Objectifs du Cours

### 1.1 Problématique initiale

Le cours aborde la modélisation des systèmes d'information en se focalisant sur :

- La capture des besoins métiers à travers un vocabulaire spécialisé
- L'extraction d'un modèle conceptuel des données et des comportements
- L'utilisation d'outils modernes (LLM comme ChatGPT) pour faciliter cette formalisation

### 1.2 Démarche pédagogique

L'approche retenue est **actionnelle et contextualisée** :

- Chaque étudiant travaille sur **son propre domaine métier** (hydrographie, automatisme, etc.)
- Utilisation de **PlantUML** comme outil d'introduction (syntaxe textuelle → diagramme automatique)
- Progression vers des outils de modélisation professionnels (MagicDraw, Enterprise Architect, Papyrus)

## 2. Fondamentaux : Les Niveaux de Modélisation

### 2.1 Le Modèle Indépendant de la Technologie (CIM - Computation Independent Model)

**Définition** : Modéliser l'environnement métier dans lequel une application sera déployée, **sans se soucier de l'informatique**.

**Objectifs** :

- Décrire le **domaine d'usage** et les **acteurs**
- Identifier les **activités** et les **informations** manipulées (consommées, produites)
- Extraire le **vocabulaire métier** (objets statiques, dynamiques, comportements)

**Propriétés clés** :

- **Séparation des préoccupations** (Separation of Concern)
- Focus exclusif sur le **métier**, pas sur la solution technique
- Création d'un **dictionnaire métier** ou **ontologie** du domaine

**Exemple concret** :

Demander à un LLM : *"Décris-moi le domaine de l'ingénierie par les modèles en tant que modèle CIM"*

Résultat : concepts (acteurs, artefacts, activités), relations, graphe de concepts typés

Représentation : diagramme de classes **conceptuel** (pas de code, pas d'ID technique)

### 2.2 Le Modèle Indépendant de la Plateforme (PIM - Platform Independent Model)

**Définition** : Spécifier la **solution logicielle** (son fonctionnement) sans choisir la technologie d'implémentation.

**Objectifs** :

- Définir **ce que fait** le système, pas **comment** il le fait techniquement
- Décrire la **logique métier** et la **logique de présentation**
- Structurer l'application en **composants logiques**

**Propriétés clés** :

- **Indépendant de la techno** (base SQL/NoSQL, langage de programmation, etc.)
- Orienté **objet** et **composant**
- Prépare la migration vers différentes plateformes

**Exemple concret** :

- Diagramme de composants : UI, moteurs de processing (validation, simulation, transformation), persistance
- Diagramme de classes **logique** : classes avec opérations (execute(), store()) et structure de données
- Apparition d'attributs techniques comme **uuid** (identifiant unique universel) pour gérer les instances

### 2.3 Le Modèle Spécifique à une Plateforme (PSM - Platform Specific Model)

**Définition** : Paramétrer le PIM en fonction d'une **plateforme d'exécution choisie**.

**Objectifs** :

- Faire le lien entre la logique métier et sa **réalisation technique**
- Générer du code ou des configurations
- Permettre la **migration** d'une plateforme à l'autre en conservant le PIM

**Lien avec Merise** :

- CIM → Modèle Conceptuel des Données (MCD)
- PIM → Modèle Logique des Données (MLD) et traitements
- PSM → Modèle Physique (MPD) / Modèle de Réalisation
- **Modèle Physique réel** : Le code exécutable au runtime

## 3. Outils et Technologies

### 3.1 PlantUML : Introduction et Limites

**Principe** :

- Syntaxe **textuelle** → génération automatique de diagrammes
- Formats exportables : PNG (raster), SVG (vectoriel), PDF

**Points positifs** :

- Rapide, léger, intégrable dans les chaînes CI/CD
- Versionnable (fichiers texte)
- Export SVG : format **vectoriel** manipulable (Inkscape), **XML textuel** interprétable

**Limitations majeures** :

- **Dessin, pas modèle** : L'ordinateur ne reconnaît que des primitives (cercle, rectangle, texte), **pas de sémantique UML**
- **Pas de vérification automatique** : Vérification syntaxique uniquement, pas sémantique
- **Mélange fond/forme** : Le code contient à la fois la logique et le style visuel (couleurs, layout)
- **Pas d'identifiants uniques** : Difficile de garantir la cohérence sur 50+ diagrammes
- **Pas de refactorisation** : Modification manuelle sur tous les diagrammes si changement d'un élément

**Illustration technique** :

- **PNG** : Format binaire raster (pixels) → **pas de sémantique**, juste une image
- **SVG** : Format XML vectoriel → primitives visuelles (`<circle>`, `<polygon>`) mais **toujours pas de sémantique UML**

### 3.2 Outils de Modélisation Professionnels (Ateliers UML)

**Objectifs** :

- Manipuler des **modèles sémantiques** (éléments typés : Classe, Attribut, Association)
- **Vérification automatique** : syntaxe, sémantique, cohérence inter-diagrammes
- **Réutilisation** : identifiants uniques, refactorisation automatique
- **Simulation** : modèles exécutables pour valider la logique

**Outils présentés** :

- **MagicDraw**
- **Enterprise Architect**
- **Papyrus** (open-source, basé sur Eclipse)

**Différence fondamentale** :

- **PlantUML** = Outil de **dessin** avec syntaxe textuelle
- **Ateliers UML** = Outils de **modélisation** avec base de données sémantique

## 4. Typologie des Diagrammes UML

### 4.1 Diagrammes Structurels (Statiques)

| **Diagramme** | **Utilisation CIM** | **Utilisation PIM** |
|---------------|---------------------|---------------------|
| **Classes** | Concepts métiers (vocabulaire) | Classes applicatives (objets logiciels) |
| **Composants** | Non utilisé | Architecture logicielle (couches, services) |
| **Packages** | Organisation des concepts | Organisation des modules |

**Différence cruciale Diagramme de Classes** :

- **CIM** : "Modèle conceptuel" → Pas d'ID, pas d'opérations techniques, juste vocabulaire
- **PIM** : "Modèle logique" → Attributs techniques (uuid), opérations (execute()), patterns

### 4.2 Diagrammes Comportementaux (Dynamiques)

#### Diagramme de Séquence

**Principe** : Décrire un **scénario d'interaction** entre acteurs/composants par échange de messages.

**Éléments** :

- **Lignes de vie** (acteurs, objets, composants) → verticales
- **Messages** → flèches horizontales (requête, réponse, erreur)
- **Ordre séquentiel** → lecture de haut en bas
- **Blocs d'activation** : barre sur la ligne de vie → période d'activité
- **Structures de contrôle** : boucles, alternatives (ressemble à un langage procédural)

**Exemple de scénario** :

1. Ingénieur → UI : "Crée modèle"
2. UI → Repository : "Store(model)"
3. Repository → EventBus : "Publish(modelCreated)"
4. EventBus → ValidationEngine : "Validate"
5. ValidationEngine → TraceManager : "Log(result)"
6. ... → Retour à l'utilisateur

**Niveaux d'utilisation** :

- **Conceptuel** : Interactions métiers (rôles humains)
- **Logique** : Interactions applicatives (composants logiciels)
- **Physique** : Interactions techniques (appels API, services)

## 5. Rôles et Processus de Modélisation

### 5.1 Chaîne de Valeur de la Modélisation

| **Rôle** | **Responsabilités** | **Modèles produits** |
|----------|---------------------|----------------------|
| **Expert Métier** (vous) | Décrire le domaine, les activités, les informations | CIM (vocabulaire, concepts) |
| **Analyste Métier** | Capturer les besoins, valider la valeur | CIM → PIM (formalisation) |
| **Architecte Applicatif** | Concevoir la solution logicielle (logique) | PIM (composants, classes logiques) |
| **Architecte Technique / Développeur** | Spécifier la réalisation | PSM → Code |
| **Testeur** | Valider la conformité aux besoins | Tests basés sur les modèles |

### 5.2 Application dans le cadre de votre formation

**Ce que vous devez maîtriser** :

- **Être capable de communiquer votre métier** via un CIM
- **Comprendre les modèles PIM** qui vous sont proposés
- **Identifier les objets métiers** manipulés par une application
- **Co-concevoir** avec les analystes (validation, exigences fonctionnelles/non-fonctionnelles)

**Ce que vous ne serez pas** :

- Analyste métier professionnel
- Développeur expert
- Spécialiste d'une plateforme technique

**Votre valeur ajoutée** :

- **Être le "sachant" métier** qui guide la formalisation
- Savoir **lire et critiquer** les modèles UML pour vérifier leur adéquation
- Comprendre **pourquoi** on modélise et **à quelle phase** du projet

## 6. Prochaines Étapes du Cours

### 6.1 Travail demandé pour la prochaine session

**Exercice à réaliser** :

- **Choisir votre domaine métier** (hydrographie, automatisme, etc.)
- **Utiliser ChatGPT** pour :
  - Extraire le vocabulaire et les concepts clés
  - Générer un diagramme de classes **conceptuel (CIM)** en PlantUML
  - Générer un diagramme de classes **logique (PIM)**
  - Générer un diagramme de séquence d'un scénario typique
- **Envoyer les fichiers PlantUML** avant la prochaine session

**Objectif pédagogique** :

- Vous **approprier** les concepts sur un sujet qui vous **parle**
- Créer une **bibliothèque de cas concrets** pour le groupe
- Être **actif** dans votre apprentissage (bonus +1/+2 points)

### 6.2 Déroulement de la prochaine séance

1. **Analyse collective** de vos modèles (corrections, améliorations)
2. **Approfondissement** des diagrammes (activités, états, déploiement)
3. **Introduction des outils professionnels** :
   - MagicDraw
   - Enterprise Architect
   - Papyrus
4. **Démonstration** des avantages par rapport à PlantUML :
   - Vérification automatique
   - Cohérence inter-diagrammes
   - Réutilisation et refactorisation

### 6.3 Livrables du cours

- **Enregistrement vidéo** : découpé en séquences sur YouTube
- **Support de cours** : ce document complet + modèles étudiants
- **Bibliothèque de cas** : compilation des modèles de chacun (exemples diversifiés)
- **Accès aux outils** : liens, tutoriels d'installation

## 7. Principes Fondamentaux à Retenir

### 7.1 Le langage vs. la méthode

- **UML n'est qu'un langage**, pas une méthode
- **La méthode** (Merise, MDA) définit **quand** et **pourquoi** utiliser chaque diagramme
- **Tout diagramme** peut servir à **toute phase** (CIM, PIM, PSM)

### 7.2 La Séparation des Concerns (SoC)
```
┌─────────────────┐
│ POUR QUI ?      │ → Utilisateurs, rôles, organisation
├─────────────────┤
│ QUOI ?          │ → Concepts, données, traitements (CIM → PIM)
├─────────────────┤
│ COMMENT ?       │ → Technologie, plateforme (PSM → Code)
└─────────────────┘
```

### 7.3 Modéliser ≠ Dessiner

- **Modèle** : éléments **typés, identifiables, vérifiables** automatiquement
- **Dessin** : primitives graphiques (cercle, flèche) sans sémantique pour l'outil
- **Enjeu** : L'automatisation (vérification, simulation, génération de code) nécessite un **modèle**, pas juste un dessin

### 7.4 La Chaîne de Dérivation des Modèles
```
CIM (Concepts Métiers)
    ↓ [Dérivation guidée par les besoins]
PIM (Logique Applicative)
    ↓ [Paramétrage par l'architecte technique]
PSM (Spécifique Plateforme)
    ↓ [Génération]
Code Exécutable (Runtime)
```

## 8. Annexes

### 8.1 Glossaire des Termes Clés

| **Terme** | **Définition** |
|-----------|----------------|
| **CIM** | Computation Independent Model - Modèle du domaine métier |
| **PIM** | Platform Independent Model - Modèle logique de l'application |
| **PSM** | Platform Specific Model - Modèle paramétré pour une techno |
| **MDA** | Model Driven Architecture - Approche OMG basée sur ces niveaux |
| **Ontologie** | Modèle formel de connaissance d'un domaine (concepts + relations) |
| **PlantUML** | Outil texte→diagramme, pour le dessin, pas la modélisation sémantique |
| **XMI** | XML Metadata Interchange - Format d'échange de modèles UML |
| **UUID** | Universally Unique Identifier - ID technique des objets informatiques |
| **Separation of Concern** | Principe de séparation des responsabilités (métier vs. technique) |

---

## Conclusion

Ce cours vous initie à UML non comme un simple langage de dessin, mais comme un **système de communication et de formalisation** au service de l'ingénierie logicielle. La clé est de comprendre **pour qui** vous modélisez, **à quelle phase** vous vous situez, et **quelle valeur** votre modèle doit créer.

**Votre mission** : Devenir un **expert métier capable de dialoguer avec les concepteurs**, pas un dessinateur de diagrammes. Les outils (PlantUML, MagicDraw) sont des moyens, pas des fins.

**Prochaine session** : Apportez **votre domaine**, on le **formalise ensemble**, puis on passe aux **outils pros** pour découvrir la puissance de la **vraie modélisation**.

---

# Cours : Initiation à l'UML et à l'Ingénierie par les Modèles

*Retranscription du cours du 13 novembre 2025 - Nicolas Figay*

## L'exercice qu'on va faire aujourd'hui

Donc, ce que j'ai fait, c'est que je vais vous demander un petit exercice. Comme j'étais en retard la dernière fois, je vous ai demandé de faire ce qu'on avait commencé en présentiel : tirer au hasard un domaine métier, faire un tour d'horizon du vocabulaire, et essayer d'en extraire un modèle.

Cette activité, c'est exactement ce qui correspond en Merise à faire émerger le modèle conceptuel des données. Sauf qu'en fait, on va plus loin : on modélise pas juste des données statiques, mais aussi des objets dynamiques, éventuellement leur comportement.

Dans l'approche basée sur l'ingénierie par les modèles, qu'on appelle **MDA** (Model Driven Architecture), ça correspond au **CIM** : le *Computation Independent Model*. C'est-à-dire qu'on modélise l'environnement dans lequel une application va être déployée, sans se soucier de l'informatique. L'idée, c'est d'extraire les besoins, de comprendre comment soutenir le métier, et de dériver de ça un modèle d'application qui fournira des services aux utilisateurs.

L'enjeu, c'est de savoir quelles informations dont ils ont besoin, quelles informations ils produisent, quelles informations ils consomment, dans le cadre de leurs activités. Et c'est ça qui nous intéresse dans le CIM.

## Pourquoi utiliser un LLM ?

Maintenant, ce qui n'est pas toujours évident, c'est de faire un cas concret, de le documenter... Alors j'ai eu une idée : pourquoi pas utiliser un LLM, comme ChatGPT, pour nous aider ? On peut lui poser des questions pour extraire le vocabulaire de nos domaines respectifs. Moi, ce sera l'ingénierie par les modèles. Pour vous, ce sera l'hydrographie, l'automatisme, etc.

Ensuite, on lui demande : "Est-ce que tu peux me formaliser ça sous forme de PlantUML ?" PlantUML, c'est le texte qui permet de dessiner automatiquement le diagramme. C'est pas une plateforme de modélisation comme MagicDraw, c'est du texte → diagramme automatique.

## Mon exemple avec l'ingénierie par les modèles

Alors, je lui ai demandé : "Décris-moi le domaine de l'ingénierie par les modèles en PlantUML". Et là, ChatGPT, il est tout content, il me dit "Excellente demande !" Il me sort les dimensions principales : les acteurs, les artefacts (un artefact, c'est un produit concret, comme un document), les activités supportées, et les concepts abstraits. Bref, il me fait un petit modèle conceptuel du domaine.

Et puis il me propose le code PlantUML. Je copie, je colle dans l'outil PlantUML, et paf ! Ça me dessine un diagramme de classes. Sauf qu'ici, attention : on est sur un **diagramme de classes conceptuel**. On décrit pas des choses comportementales, on définit juste les classes d'objets qui existent dans le domaine. Une classe, c'est comme un template, un canevas.

Quand on crée une instance de "Transformation", l'application va créer un objet avec un type, des règles typées en String... Ce canevas guide la structure des données dans l'application.

Mais là, on est vraiment sur le CIM, donc c'est plus proche d'un **dictionnaire métier**, d'une **ontologie**. C'est un graphe de concepts avec des relations typées. On a des nœuds de type "Transformation" et des relations typées "opère sur", "conforme à", etc.

Pourquoi c'est important ? Parce que si vous devez utiliser une application qui manipule ces concepts, vous devez savoir quels sont les objets métiers manipulés. C'est ça qui vous permet de faire le lien avec votre activité quotidienne.

## La différence fondamentale : modèle vs. dessin

Maintenant, regardons ce que PlantUML nous a généré. J'enregistre en PNG. Le PNG, c'est un format raster : c'est de l'image bitmap. Si j'ouvre ça avec un éditeur de texte, c'est du binaire. C'est juste des points avec des codes couleurs. **Il n'y a aucune intelligence**, c'est comme une photo. On ne peut pas faire de vérification automatique, de recherche, de traitement. C'est juste un dessin.

Si je prends le format SVG, c'est différent. Là, j'ai du XML textuel avec des balises `<circle>`, `<polygon>`, `<text>`. C'est vectoriel, c'est manipulable. Mais même là, **il n'y a pas de sémantique UML**. Pour l'ordinateur, c'est juste des primitives graphiques. Il ne sait pas que c'est une "classe UML" avec des attributs et des opérations.

**Le message central du cours** : **Modéliser, ce n'est pas dessiner.**

Avec PlantUML, on a du texte avec une syntaxe spécifique, mais ce n'est pas standardisé. C'est une grammaire liée à l'outil. On peut dessiner des diagrammes UML avec n'importe quel outil, même un papier/crayon. Mais pour que l'ordinateur nous aide (vérification, cohérence, mise à jour automatique), il faut un **vrai modèle**, pas juste un dessin.

Un outil de modélisation manipule des éléments typés : "classe UML", "attribut UML", "opération UML". PlantUML ne fait que dessiner. C'est la différence majeure.

## Passage au PIM : la plateforme applicative

Ensuite, j'ai demandé à ChatGPT : "Tu veux pas me donner le PIM correspondant ?" Le PIM, c'est le *Platform Independent Model*. Là, on décrit la solution logicielle, mais sans choisir la technologie.

ChatGPT me propose un diagramme de composants et un diagramme de classes. Le diagramme de composants montre : UI, moteurs de processing (validation, simulation, transformation), persistance... C'est un pattern classique en ingénierie logicielle : présentation, traitement, persistance.

On est vraiment sur la **logique de l'application**. On ne choisit pas encore si on va utiliser SQL, NoSQL, etc. On définit juste ce que ça fait.

Le diagramme de classes logique, lui, contient des opérations comme execute(), store(), et des attributs techniques comme uuid (identifiant unique universel). Ces données-là ne sont pas métier, ce sont des données techniques pour gérer les objets informatiques.

**Pourquoi on a besoin d'un uuid ?** Parce que chaque instance de classe créée doit être identifiée de manière unique dans le système informatique. C'est un attribut technique, pas métier.

## Deux diagrammes de classes, deux natures différentes

Donc, on a deux diagrammes de classes :

- **CIM** : Modèle conceptuel du domaine → pas d'uuid, pas d'opérations techniques
- **PIM** : Modèle logique applicatif → uuid, opérations, pattern objet

Le même type de diagramme sert à deux choses différentes. Ce n'est pas le diagramme qui définit la phase, c'est **ce qu'on représente dedans**.

L'objet métier existe dans les deux, mais dans le PIM, on a une **représentation informatique** de cet objet, avec ses comportements logiciels. Les opérations qu'on définit ne sont pas les comportements réels de l'objet dans le monde, mais les opérations qu'on peut faire sur sa représentation informatique.

## Pour qui on modélise ?

Là, je vois que j'ai des questions. En pratique, dans le cadre de cette UE, quel type de modélisation vous allez devoir maîtriser ?

Alors, l'objectif, c'est pas de vous faire devenir des analystes métiers, des concepteurs, ou des développeurs. C'est de vous rendre **capables de dialoguer** avec ces gens-là.

Vous allez être amenés à :

- **Exprimer vos besoins** (vous, les experts métiers)
- **Comprendre les modèles** que les concepteurs vous proposent
- **Valider** que l'application correspond bien à vos exigences fonctionnelles et non-fonctionnelles

Vous serez le "sachant" qui dit : "Voilà mon métier, voilà mes activités, voilà ce dont j'ai besoin". Et les analystes vont capturer ça pour faire un système qui crée de la valeur.

**L'important**, c'est de savoir **pourquoi** on vous demande de faire un modèle, **dans quel contexte**, et **quelle est votre fonction** dans cette chaîne. Vous pouvez être utilisateur, donneur de contenu, concepteur, ou spécialiste de plateforme.

## Les diagrammes dynamiques : le diagramme de séquence

ChatGPT nous a aussi proposé un diagramme de séquence. Je copie le code, je le colle, et voilà !

Le diagramme de séquence, c'est un **diagramme comportemental**. Il décrit un scénario d'interaction entre des acteurs ou des composants. Il y a un ordre temporel : on lit de haut en bas.

Dans l'exemple qu'il nous a généré :

- Un ingénieur envoie un message "Crée modèle"
- Ça passe par une gateway API
- Le repository stocke le modèle
- Le bus d'événements publie "modèle créé"
- Le moteur de validation s'active
- ... et ainsi de suite.

**C'est comme une recette de cuisine** : d'abord tu fais ça, puis tu fais ça, en parallèle tu fais ça... C'est une séquence d'instructions avec des envois de messages entre composants actifs.

Chaque message correspond à l'invocation d'une opération, avec une entrée et une sortie. Et il y a aussi les messages d'erreur : si l'opération échoue, le composant renvoie une exception.

**Expressivité** : On peut faire des boucles, des blocs conditionnels, des appels réutilisables... C'est très proche d'un langage procédural.

## Les limites de PlantUML

Maintenant, si on regarde la documentation PlantUML pour les séquences, on voit qu'il y a plein de syntaxes à apprendre. On peut changer les couleurs, les styles... mais au bout d'un moment, c'est **une prise de tête**.

**Le problème majeur** : On **mélange le fond et la forme**. Le modèle et sa représentation visuelle sont dans le même texte. Et il n'y a **pas d'identifiants uniques**. Si vous avez 50 diagrammes, comment vous assurez que vous utilisez bien les mêmes noms partout ? Rien ne vous empêche de vous tromper.

Si vous faites une erreur de syntaxe, ChatGPT vous dit "Erreur", mais vous ne savez pas où. Vous lui demandez de corriger, et parfois il fait des trucs un peu rigolos.

**Conclusion sur PlantUML** : C'est un outil de **dessin** très pratique pour commencer, mais ce n'est pas un outil de **modélisation sémantique**. L'ordinateur ne comprend pas ce qu'il dessine.

## Ce qu'on fera la prochaine fois

La semaine prochaine, on va partir de **vos cas**. Vous m'avez envoyé vos diagrammes, j'espère. Si vous n'avez pas terminé, faites-le vite !

Je vais prendre vos exemples, on va les analyser ensemble, les discuter, et puis on passera aux **outils de modélisation professionnels** : MagicDraw, Enterprise Architect, Papyrus.

Je vous montrerai :

- Comment ces outils gèrent les **modèles sémantiques**
- Comment ils permettent la **vérification automatique**
- Comment ils garantissent la **cohérence** entre diagrammes
- Comment on peut **simuler** des comportements

**Objectif** : Vous mettre en situation réelle. Vous travaillez sur **vos** domaines, pas sur des cas fictifs. Vous fabriquez des modèles qui vous parlent, et on les met en commun pour créer une bibliothèque d'exemples.

## Les consignes pour l'exercice

Donc, pour ceux qui n'ont pas encore envoyé :

- Faites l'exercice **avant la semaine prochaine**
- Prenez **votre** domaine (hydrographie, automatisme, etc.)
- Utilisez ChatGPT pour générer :
  - Un **diagramme de classes conceptuel (CIM)**
  - Un **diagramme de classes logique (PIM)**
  - Un **diagramme de séquence** d'un scénario typique
- Envoyez-moi les fichiers PlantUML

C'est **rapide**, vous avez vu que je l'ai fait en direct. Le but, c'est pas d'être scolaire, c'est **vous investir**. Ça vous permettra de suivre mieux la prochaine fois, et ça vous fera gagner **un ou deux points bonus** sur la note finale.

## Conclusion

Pour résumer ce qu'on a vu aujourd'hui :

- **CIM** = modèle du domaine métier, sans informatique
- **PIM** = modèle logique de l'application, sans techno
- **PSM** = modèle paramétré pour une plateforme
- **PlantUML** = outil de dessin, pas de modélisation sémantique
- **Diagramme de séquence** = scénario d'interaction, comme une recette de cuisine
- **Votre rôle** = expert métier capable de dialoguer avec les concepteurs

L'UML, c'est juste un langage. Ce qui compte, c'est **le process**, la **méthode**, et **votre rôle** dans cette chaîne. C'est ça qui vous permettra de créer de la valeur dans vos futurs projets.

Voilà, j'espère que c'est clair. La prochaine fois, on travaille sur **vos** cas concrets. Envoyez-moi vos modèles, et on avance ensemble.

Bonne soirée à tous !