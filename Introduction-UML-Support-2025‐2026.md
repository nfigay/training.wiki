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
