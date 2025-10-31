# 📚 Introduction à UML pour Ingénieurs Non-Informaticiens

## Support de cours complet

**Auteur :** Dr. Nicolas FIGAY  
**Public :** Ingénieurs multidisciplinaires (géothermie, eau, pharmaceutique, automatique, etc.)  
**Durée :** 10 séances $\times$ 3h = 30h  
**Prérequis :** Aucun (pas de programmation requise)

---

## Table des matières

**PARTIE 1 : FONDATIONS ET CONTEXTE**
* Séance 1 : UML pour votre métier d'ingénieur
* Séance 2 : Systémique, paradigmes et premiers modèles

**PARTIE 2 : DIAGRAMMES STRUCTURELS**
* Séance 3 : Diagrammes de classes - Modéliser les données métier
* Séance 4 : Diagrammes de composants - Architecture logicielle
* Séance 5 : Déploiement et organisation modulaire

**PARTIE 3 : DIAGRAMMES COMPORTEMENTAUX**
* Séance 6 : Diagrammes d'activités - Modéliser les processus
* Séance 7 : Diagrammes de séquence - Les interactions
* Séance 8 : Diagrammes d'états - Cycles de vie

**PARTIE 4 : STANDARDS ET INTEROPÉRABILITÉ**
* Séance 9 : Standards métier et ontologies
* Séance 10 : Projet intégré et synthèse

**ANNEXES**
* Glossaire UML
* Syntaxe PlantUML
* Comparaison des outils
* Ressources et références

---

# PARTIE 1 : FONDATIONS ET CONTEXTE

## Séance 1 : UML pour votre métier d'ingénieur

**Durée :** 3h  
**Objectifs :**
* Comprendre pourquoi UML est pertinent pour des ingénieurs non-informaticiens
* Découvrir les systèmes d'information dans vos domaines techniques
* Premiers pas avec la modélisation UML

### 1. Introduction : Qui êtes-vous et pourquoi UML ? (45 min)

#### 1.1 Votre profil d'ingénieur

Vous êtes ingénieurs dans des domaines variés :
* **Géothermie :** Exploitation de centrales, géologie, thermodynamique
* **Gestion de l'eau :** Réseaux, qualité, traçabilité, conformité réglementaire
* **Pharmaceutique :** Process de fabrication, contrôle qualité, traçabilité
* **Automatique :** Systèmes de contrôle, SCADA, supervision industrielle
* **Autres domaines techniques :** Énergie, environnement, bâtiment, etc.

**Question essentielle :** Pourquoi un cours sur UML (**Unified Modeling Language**) ?

#### 1.2 La révolution numérique dans l'industrie

| Époque | Hier (années 1980-2000) | Aujourd'hui (années 2020+) | Demain (années 2030+) |
|:---|:---|:---|:---|
| **Outils** | Plans papier, calculs manuels ou sur tableur | **Jumeaux numériques** (Digital Twins), IoT, Cloud | Systèmes autonomes, Cyber-systèmes (ville intelligente) |
| **Données** | Fichiers isolés | Données temps réel, **Interopérabilité** | Collaboration homme-machine avancée |
| **Expertise** | Dans la tête des personnes | Optimisation par IA/ML, maintenance prédictive | - |

#### 1.3 Les systèmes d'information dans VOS domaines

##### Exemple 1 : Station géothermique

PlantUML:

```
@startuml Station_Geothermique_Architecture_Final
skinparam monochrome true
skinparam shadowing false
skinparam titleFontSize 20

title STATION GÉOTHERMIQUE

' 1. Regroupement Physique / Numérique et déclaration des composants
package "Monde Physique" {
    component "Pompes et Échangeurs" as PE
    component "Capteurs" as CPT
    component "Automates PLC" as PLC
    component "Opérateurs" as OP
    component "Maintenance Terrain" as MAINT
    component "Direction" as DIR
}

package "Monde Numérique" {
    component "Modèles Thermodynamiques" as MT
    component "Base de Données Temps Réel" as BDD
    component "Système SCADA" as SCADA
    component "Interface Supervision" as IS
    component "GMAO (Gestion Maintenance)" as GMAO
    component "Tableaux de bord" as TDB
}

' 2. Lignes de corrélation bidirectionnelles
PE <--> MT : Échange / Simulation
CPT <--> BDD : Acquisition / Stockage
PLC <--> SCADA : Contrôle / Supervision
OP <--> IS : Interaction / Commande
MAINT <--> GMAO : Ordres / Rapports
DIR <--> TDB : Pilotage / Décision
@enduml

```
<img width="1465" height="299" alt="Station geothermique" src="https://github.com/user-attachments/assets/11b72112-245c-44c9-b222-4c0cb482083c" />

**Systèmes informatiques impliqués :**
* SCADA (Supervisory Control And Data Acquisition)
* Historian (base de données temps réel)
* GMAO (Gestion Maintenance Assistée par Ordinateur)
* ERP (Enterprise Resource Planning)
* Système de reporting

**Question :** Comment tous ces systèmes communiquent-ils ?

##### Exemple 2 : Réseau d'eau potable

PlantUML:
```
@startuml Reseau_Distribution_Eau
skinparam monochrome true
skinparam shadowing false
skinparam titleFontSize 20
title RÉSEAU DE DISTRIBUTION D'EAU

' Orientation du diagramme
left to right direction

' On force un ordre vertical entre les packages
rectangle " " as spacer1 #white
package "Infrastructure Physique" {
    ' Alignement horizontal des composants
    [Captage] as CAP
    [Traitement] as TRT
    [Stockage] as STO
    [Distribution] as DIST
    [Abonnés] as ABO
}

' Espacement visuel
rectangle " " as spacer2 #white

package "Systèmes Informatiques" {
    [SIG (Cartographie Réseau)] as SIG
    [Télégestion\n(Vannes, Débits, Pressions)] as TEL
    [Laboratoire\n(Analyses Qualité)] as LAB
    [Facturation Clients] as FACT
    [Gestion Interventions] as GEST
    [Reporting Réglementaire\n(ARS)] as REP
}

' Relations principales du flux physique (horizontales)
CAP --> TRT : Eau brute
TRT --> STO : Eau traitée
STO --> DIST : Alimentation réseau
DIST --> ABO : Distribution finale

' Liaisons avec les systèmes informatiques
SIG <--> DIST : Modélisation / Surveillance
TEL <--> DIST : Commande / Mesures
LAB <--> TRT : Analyses / Contrôle qualité
FACT <--> ABO : Consommation / Facturation
GEST <--> DIST : Ordres / Interventions
REP <--> TRT : Données / Rapports ARS

@enduml
```
<img width="1646" height="738" alt="Réseau de distribution eau" src="https://github.com/user-attachments/assets/528980d3-3055-49f2-907d-ea309380dcac" />


**Défi d'interopérabilité :**
* Fournisseurs différents (Schneider, Siemens, etc.)
* Standards différents (Modbus, OPC-UA, etc.)
* Données géographiques (GML, Shapefile)
* Réglementation (format imposé pour autorités)

##### Exemple 3 : Ligne de production pharmaceutique

PlantUML

```
@startuml Ligne_Production_Medicaments
skinparam monochrome true
skinparam shadowing false
skinparam titleFontSize 20
title LIGNE DE PRODUCTION MÉDICAMENTS

' Orientation générale
left to right direction

' =====================================================
' 1. Processus Physique
' =====================================================
package "Processus Physique" {
    component "Formulation" as FOR
    component "Mélange" as MEL
    component "Conditionnement" as COND
    component "Contrôle Qualité" as CQ

    ' Flux du processus
    FOR --> MEL : Formulation
    MEL --> COND : Mélange
    COND --> CQ : Conditionnement
}

' =====================================================
' 2. Exigences
' =====================================================
package "Exigences" {
    note as NOTE1
    • BPF (Bonnes Pratiques de Fabrication)
    • Traçabilité complète (lot → ingrédients → équipements)
    • Validation process
    • Gestion déviations
    end note
}

' =====================================================
' 3. Systèmes Informatiques
' =====================================================
package "Systèmes Informatiques" {
    component "MES\n(Manufacturing Execution System)" as MES
    component "LIMS\n(Laboratory Information Management System)" as LIMS
    component "ERP\n(Gestion stocks, achats)" as ERP
    component "Système Qualité\n(Non-conformités)" as QUAL
    component "Archivage électronique\n(21 CFR Part 11)" as ARCH
}

' =====================================================
' 4. Relations entre systèmes et processus
' =====================================================
MES <--> FOR : Pilotage / Suivi production
LIMS <--> CQ : Analyses / Résultats
ERP <--> COND : Ordres / Stocks
QUAL <--> CQ : Déviations / Validation
ARCH <--> QUAL : Traçabilité réglementaire

@enduml
```

<img width="1832" height="841" alt="Ligne de production médicaments" src="https://github.com/user-attachments/assets/9d2d2bc8-a4e7-41af-ae7d-88fcc05e24c5" />

### 1.4 Pourquoi VOUS avez besoin d'UML

#### Vous serez amenés à :
1.  **Spécifier des besoins** pour des systèmes informatiques
    * "Je veux un système qui fait X"
    * Comment le décrire précisément aux développeurs ?
2.  **Collaborer avec des équipes IT**
    * Architectes logiciels, Développeurs, Intégrateurs
    * **UML = langue commune**
3.  **Concevoir des systèmes complexes**
    * Valider la cohérence avant de construire physiquement
    * Identifier les problèmes tôt
4.  **Documenter des systèmes existants**
    * Pour maintenance, formation, évolution
5.  **Gérer l'interopérabilité**
    * Entre systèmes hétérogènes
    * Standards (STEP, IEC 61850, HL7...)
    * **UML peut modéliser ces standards**

#### Cas réel : Erreur de spécification coûteuse
**Projet :** Nouveau système de supervision pour station géothermique  
**Spécification textuelle** (2 pages Word) :
> "Le système doit permettre de visualiser les températures en temps réel et de déclencher des alarmes si dépassement de seuils."

**Résultat après 6 mois de développement :**
* Développeur A : Interface web avec graphiques
* Développeur B : Logs dans fichiers texte
* Intégrateur : "Où sont les données ? Quel format ?"
* Exploitant : "Je ne peux pas configurer les seuils !"

**Coût :** 100k€ + 4 mois de refonte

**Avec UML :**
* Diagramme de cas d'usage : **QUI** fait **QUOI**
* Diagramme de séquence : **COMMENT** ça interagit
* Diagramme de classes : **QUELLES** données
* Diagramme de composants : **QUELLE** architecture

$\rightarrow$ Validation **AVANT** développement $\rightarrow$ Économie de 80k€

---

### 2. Histoire et contexte d'UML (30 min)

#### 2.1 Les origines : La guerre des méthodes (années 1990)

**Le problème :** Dans les années 1990, chaque expert avait SA méthode de modélisation :
* **Grady Booch** : Méthode Booch (conception orientée objet)
* **James Rumbaugh** : OMT (Object Modeling Technique)
* **Ivar Jacobson** : OOSE (Object-Oriented Software Engineering) avec use cases

**Résultat :** Équipes ne se comprenaient pas, outils incompatibles, pas de standard.

**La solution : Unification (1997)**
* Les trois experts se réunissent chez Rational Software.
* **1997 :** UML 1.0 publié par l'OMG (Object Management Group)
* **2005 :** UML 2.0 (ajout des composants, importante révision)
* **2017 :** UML 2.5.1 (version actuelle)

**UML = Unified Modeling Language**
* **Unified :** fusion des méthodes
* **Modeling :** pour concevoir, pas juste coder
* **Language :** notation standardisée, pas une méthodologie

#### 2.2 UML aujourd'hui

##### Adoption massive
* **Standard OMG :** reconnu internationalement
* **Enseigné :** dans toutes les écoles d'ingénieurs
* **Utilisé :** par toutes les grandes entreprises (Airbus, Thalès, Siemens, etc.)
* **Outils :** des dizaines (gratuits et payants)

##### Au-delà du logiciel : SysML
* **UML :** principalement pour logiciel
* **SysML (2007) :** extension d'UML pour ingénierie système
    * Diagrammes d'exigences
    * Diagrammes paramétriques (équations)
    * Blocs (équivalent classes mais pour systèmes physiques)
* **Utilisé dans :** aéronautique, automobile, défense, spatial

#### 2.3 Les 14 diagrammes d'UML 2.5

```
@startuml UML_25_Arborescence_Compact
skinparam monochrome true
skinparam shadowing false
skinparam titleFontSize 20
title UML 2.5 - Diagrammes (Compact)

' Orientation horizontale pour compacité
left to right direction

' Racine
[UML 2.5 DIAGRAMMES]

' Structure
[UML 2.5 DIAGRAMMES] --> [STRUCTURE]

[STRUCTURE] --> [Classes\nModélise les entités et leurs relations]
[STRUCTURE] --> [Objets\nInstances concrètes de classes]
[STRUCTURE] --> [Composants\nOrganise logiciels et modules]
[STRUCTURE] --> [Packages\nRegroupement modulaire]
[STRUCTURE] --> [Déploiement\nConfiguration matérielle/logicielle]
[STRUCTURE] --> [Composite\nStructures hiérarchiques]
[STRUCTURE] --> [Profil\nExtension UML avec stéréotypes]

' Comportement
[UML 2.5 DIAGRAMMES] --> [COMPORTEMENT]

[COMPORTEMENT] --> [Activités\nModélise workflows]
[COMPORTEMENT] --> [États\nTransitions entre états]
[COMPORTEMENT] --> [Interaction\nCommunication objets]
[COMPORTEMENT] --> [Use cases\nBesoins utilisateurs]
[COMPORTEMENT] --> [Séquence\nOrdre interactions]
[COMPORTEMENT] --> [Communication\nÉchanges de messages]
[COMPORTEMENT] --> [Timing\nSynchronisation temporelle]
[COMPORTEMENT] --> [Vue d'ensemble\nRésumé graphique du système]

@enduml
```
<img width="790" height="1490" alt="Diagrammes UML" src="https://github.com/user-attachments/assets/31e49e65-7f26-4153-bee7-38cddf5d2dcc" />

##### Diagrammes de STRUCTURE (statiques)
1.  **Classes :** Modéliser les entités métier et leurs relations
2.  **Objets :** Instances concrètes (snapshot à un instant t)
3.  **Paquetages :** Organisation modulaire
4.  **Composants :** Architecture logicielle (briques réutilisables)
5.  **Déploiement :** Infrastructure (serveurs, réseau)
6.  **Structure composite :** Parties internes d'un élément
7.  **Profil :** Extension d'UML (créer son propre langage)

##### Diagrammes de COMPORTEMENT (dynamiques)
8.  **Cas d'utilisation :** QUI fait QUOI avec le système
9.  **Activités :** Workflows, algorithmes, processus
10. **États :** Cycles de vie (états + transitions)
11. **Séquence :** Interactions ordonnées dans le temps
12. **Communication :** Interactions focalisées sur les liens
13. **Vue d'ensemble interaction :** Combinaison activités + interactions
14. **Timing :** Contraintes temporelles précises

**Note :** On se concentrera sur les 8 essentiels pour votre métier (Classes, Composants, Déploiement, Cas d'utilisation, Activités, États, Séquence, Paquetages).

---

### 3. Modéliser vs Dessiner : Concept fondamental (45 min)

#### 3.1 La différence cruciale

| DESSINER (PowerPoint, Visio) | PRODUCTION Text → Dessin (PlantUML) | MODÉLISER (Atelier UML) | CARTOGRAPHIE SÉMANTIQUE (ArchiCG) |
|:---|:---|:---|:---|
| Fichier contient : rectangle, texte, flèche, position (x, y). | Exemple texte :<br>```\n@startuml\nActor Operateur\nUseCase "Surveiller production"\nOperateur --> "Surveiller production"\n@enduml\n``` | Fichier contient : **Actor** "Opérateur", **UseCase** "Surveiller production", **Association**. | Fichier contient : **Objets métier, Relations sémantiques, Concepts, Attributs, Règles métier**.<br>Représentation sous forme de **graphe composite interactif** (similaire à GPS). |
| **Problèmes :**<br>❌ L'ordinateur ne "comprend" pas la sémantique.<br>❌ Modification manuelle partout.<br>❌ Impossible de vérifier la cohérence. | **Problèmes :**<br>❌ Nécessite de connaître la syntaxe (PlantUML, Mermaid)<br>❌ Peu visuel directement pour présentation<br>❌ Besoin d’outil pour générer l’image | **Problèmes :**<br>❌ Courbe d’apprentissage plus élevée<br>❌ Atelier UML parfois complexe pour débutants<br>❌ Diagrammes graphiques encore nécessaires pour la communication | **Problèmes :**<br>❌ Complexité initiale pour formaliser la sémantique<br>❌ Nécessite un cadre méthodologique<br>❌ Adaptation à chaque domaine métier<br>❌ Limitations visuelles : pas de prise en compte des ports pour représentation graphique |
| **Avantages :**<br>✅ Facile à créer rapidement<br>✅ Visible et intuitif pour présentation | **Avantages :**<br>✅ Diagrammes générés automatiquement à partir du texte<br>✅ Cohérence assurée avec le modèle texte<br>✅ Modification unique sur plusieurs diagrammes<br>✅ Réutilisable dans documentation/code | **Avantages :**<br>✅ L’ordinateur comprend la **SÉMANTIQUE**.<br>✅ Vérification de cohérence automatique.<br>✅ Base pour documentation, code et tests | **Avantages :**<br>✅ Graphe interactif et dynamique, explorations multiples<br>✅ Capture complète des concepts et relations métier<br>✅ Interopérabilité facilitée entre systèmes<br>✅ Support analyses et extraction de connaissances<br>✅ Base unique pour documentation, code, tests et suivi stratégique |
| **Exemples typiques :**<br>- PowerPoint<br>- Visio<br>- Dessins manuels | **Exemples typiques :**<br>- PlantUML<br>- Mermaid<br>- Graphviz DOT | **Exemples typiques :**<br>- Atelier UML<br>- Modèles centralisés<br>- Diagrammes reliés | **Exemples typiques :**<br>- ArchiCG<br>- Graphes interactifs<br>- Ontologies métier |
| **Conséquences :**<br>- Risque d'erreurs humaines<br>- Temps de maintenance élevé | **Conséquences :**<br>- Diagrammes fiables et cohérents<br>- Réduction des erreurs humaines<br>- Génération rapide pour documentation et présentation | **Conséquences :**<br>- Cohérence assurée<br>- Maintenance plus rapide<br>- Base solide pour documentation/code/tests | **Conséquences :**<br>- Vision globale et dynamique du système<br>- Réduction maximale des ambiguïtés<br>- Support d’interopérabilité et de décisions stratégiques<br>- Limitation visuelle : ports non représentés |





#### 3.2 Démonstration : Le même modèle, différentes vues

*Le même élément "Opérateur" et "SCADA" apparaît dans les 3 vues → cohérence garantie par le modèle sous-jacent.*

**Vue 1 : Diagramme de cas d'utilisation (pour le client)**
```plantuml
@startuml
left to right direction
actor Opérateur
actor Superviseur
rectangle "Système SCADA" {
  (Surveiller production)
  (Déclencher alarme)
  (Générer rapport)
}
Opérateur --> (Surveiller production)
Opérateur --> (Déclencher alarme)
Superviseur --> (Générer rapport)
@enduml
```
<img width="345" height="249" alt="image" src="https://github.com/user-attachments/assets/49c900c6-215b-406d-9f59-930a88441020" />

**Vue 2 : Diagramme de séquence (pour les développeurs)

```
@startuml
Opérateur -> SCADA : consulterDonnées()
SCADA -> BDD : SELECT * FROM mesures
BDD --> SCADA : résultats
SCADA --> Opérateur : afficherGraphique()
@enduml
```
<img width="412" height="207" alt="image" src="https://github.com/user-attachments/assets/040d1cd0-52a7-43e9-a823-c2c8d0a357f5" />

**Vue 3 : Diagramme de composants (pour les architectes)

```
@startuml
[Interface Web] --> [SCADA Core]
[SCADA Core] --> [Historian DB]
[SCADA Core] --> [Automate PLC]
@enduml
```
<img width="314" height="270" alt="image" src="https://github.com/user-attachments/assets/2f25e8ed-1c98-4b8f-84b9-9fb2119a03e6" />

Note: introduire une vidéo qui montre dynamiquement le contenu du modèle, et sa représentation dans les 3 diagrammes: on change le nom du composant, cela affecte tous les diagrammes où il apparait.

### 3.3 Analogie : Carte vs GPS

- **Carte papier = Dessin classique (Gutenberg)**  
  Statique, vue unique, pas de calcul d'itinéraire.  
  Exemple : PowerPoint, Visio, draw.io

- **UML = Diagrammes statiques formalisés (Gutenberg)**  
  Formalisation des systèmes, génération de diagrammes, validation de cohérence, préparation de documentation ou de code.  
  Toujours principalement des représentations statiques.  
  Exemple : PlantUML, MagicDraw, Papyrus, Modelio

- **GPS = Cartographie sémantique (progrès)**  
  Données structurées, vues multiples, navigation interactive, calcul d’itinéraire automatique.  
  Permet d’explorer dynamiquement le système et de naviguer selon le contexte.  
  Limitation : certains aspects visuels, comme les ports des composants, ne sont pas toujours représentés.  
  Exemple : ArchiCG

---


## 4. Installation et prise en main des outils (60 min)

### 4.1 Panorama des outils disponibles

| Catégorie | Outils de dessin | Ateliers de modélisation UML | Cartographie sémantique |
|:----------|:----------------|:----------------------------|:-----------------------|
| **Exemples** | PowerPoint, Visio, draw.io | PlantUML, MagicDraw, Sparx EA, Papyrus, Modelio | ArchiCG |
| **Usage** | Croquis rapides, présentation | Diagrammes versionnés, documentation, projets industriels, modélisation sérieuse | Exploration dynamique et contextuelle des systèmes, navigation interactive |
| **Avantages** | Simplicité, rapidité | Formalisation, cohérence, génération, documentation | Navigation interactive, multiples vues, analyse sémantique |
| **Limites** | Pas de modèle, pas de cohérence | Principalement statique, positionnement limité | Ports des composants non toujours visibles, courbe d’apprentissage |

---

### 4.2 Stratégie pour ce cours

- Utilisation de **PlantUML** pour des diagrammes rapides et versionnés.  
- Découverte de **MagicDraw** et **Sparx EA** pour ateliers UML sérieux.  
- Exploration de la **cartographie sémantique avec ArchiCG** pour navigation dynamique et analyse contextuelle.

---

### 4.3 Installation / utilisation des outils PlantUML

- **Option A : PlanText (en ligne, simple)**  
  Accéder à [https://www.planttext.com/](https://www.planttext.com/)  
  Permet de saisir du texte PlantUML et de générer instantanément les diagrammes.

- **Option B : Kroki.io (en ligne / intégrable)**  
  Accéder à [https://kroki.io/](https://kroki.io/)  
  Permet de générer des diagrammes UML (PlantUML, Mermaid, Graphviz, etc.) à partir de texte brut, utilisable dans des pages web ou documents.

- **Option C : VSCode + Extension (recommandé)**  
  Installer VSCode, l’extension PlantUML (jebbs.plantuml) et Java.

- **Option D : IntelliJ IDEA + Plugin**

---

### 4.4 Premier diagramme PlantUML (exercice guidé)

**Exercice :** Station géothermique simple.  

**Consigne :** Créer un diagramme de **cas d'utilisation** avec PlantUML ou PlanText/Kroki.io.  

**Exemple minimal :**
```plantuml
@startuml Station_Geothermie
title Système de supervision - Station géothermique

' Définir les acteurs
actor Exploitant
actor Technicien
actor "Système de \nreporting" as Reporting

' Définir le système
rectangle "SCADA Station" {
  usecase "Surveiller températures" as UC1
  usecase "Démarrer production" as UC2
  usecase "Arrêter production" as UC3
  usecase "Déclencher alarme" as UC4
  usecase "Générer rapport quotidien" as UC5
}

' Définir les associations
Exploitant --> UC1
Exploitant --> UC2
Exploitant --> UC3
Technicien --> UC4
UC5 --> Reporting : <<extend>>

' Notes
note right of UC1
  Température fluide géothermal
  Température échangeur
  Température réseau chauffage
end note
@enduml
```
<img width="1324" height="425" alt="image" src="https://github.com/user-attachments/assets/28aaa5b7-e760-4bc1-804e-2fdc29340a65" />

# À propos de PlantUML

PlantUML est un outil open-source permettant de générer des diagrammes UML à partir de **texte simple**. Il est particulièrement adapté pour l’enseignement et la modélisation rapide, sans nécessiter d’interface graphique complexe.

---

## 1. Version actuelle

- **Dernière version stable :** v1.2025.9
- Site officiel : [https://plantuml.com](https://plantuml.com)
- Compatible avec les principaux types de diagrammes UML :  
  Cas d’utilisation, Classes, Objets, Activités, Composants, Déploiement, États, Séquence, Timing, Vue d’ensemble, etc.

> ⚠️ PlantUML ne garantit pas la conformité complète à UML 2.5 standardisé, mais il couvre tous les diagrammes essentiels pour l’ingénierie et les systèmes industriels.

---

## 2. Support UML et limitations

- PlantUML permet de générer la **plupart des diagrammes UML courants**, utiles dans un contexte pédagogique ou industriel.
- **Ports :** supportés pour les composants et les classes.  
- **Stéréotypes :** peuvent être reproduits **textuellement** via la syntaxe `<<stereotype>>`.
- **Limites à connaître :**  
  - Certaines extensions UML ou stéréotypes très spécifiques peuvent ne pas être rendus graphiquement.  
  - Alignement et mise en forme graphique fine peuvent être limités.  
  - PlantUML produit principalement des diagrammes **statiques**, donc moins adaptés aux représentations interactives et exploratoires.

---

## 3. Syntaxe et génération de diagrammes

- Pour produire un diagramme PlantUML, il faut **connaître la syntaxe correcte** pour chaque type de diagramme.  
- Des outils peuvent **aider à générer le texte** (par exemple des LLM ou assistants en ligne), mais :  
  - Ils produisent souvent des **erreurs de syntaxe** ou des constructions non compilables.  
  - Ils peuvent ignorer **les détails précis du support UML**, par exemple la gestion des ports ou certains stéréotypes.  
  - L’usage reste donc pédagogique : vérifier et corriger manuellement le texte généré.  

> ✅ Pour les étudiants : la pratique directe de la syntaxe renforce la compréhension de la structure UML et la cohérence des diagrammes.

---

## 4. Usage pédagogique et complémentarité

- PlantUML se situe dans le **monde de Gutenberg**, c’est-à-dire la production de documents et diagrammes statiques.  
- Pour des besoins de **visualisation interactive et exploration contextuelle**, il faudra envisager des outils complémentaires comme **ArchicG** (cartographie sémantique dynamique).  
- Pour la génération de diagrammes PlantUML par les étudiants :  
  - **Exercice pédagogique :** produire le texte UML à la main, puis générer le diagramme.  
  - **Outils complémentaires :** LLMs peuvent aider à générer ou corriger le texte PlantUML à partir d’une description métier, mais **la vérification et la correction restent nécessaires**.  

---

### 🔹 Résumé

| Caractéristique | Détails |
|-----------------|---------|
| Version stable | v1.2025.9 |
| Types de diagrammes supportés | Cas d’utilisation, Classes, Objets, Activités, Composants, Déploiement, États, Séquence, Timing |
| Ports | Supportés |
| Stéréotypes | Reproductibles textuellement |
| Limites | Pas de visualisation interactive, alignement fin limité, certaines extensions UML 2.5 manquantes |
| Syntaxe | Connaissance nécessaire pour produire des diagrammes corrects |
| Aide possible | LLMs ou assistants en ligne, mais syntaxe parfois incorrecte ou support partiel |
| Usage pédagogique | Vérification de cohérence, génération de diagrammes statiques à partir de texte, exercices de modélisation guidés |

> 💡 Astuce : utiliser PlantUML conjointement avec des ateliers de modélisation (MagicDraw, Sparx EA) et ArchicG pour couvrir les besoins statiques et dynamiques.


