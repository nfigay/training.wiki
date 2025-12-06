# Vocabulaire métier

## Acteurs & rôles

* Ingénieur·e Mesures Physiques : conçoit protocoles, chaînes de mesure, valide résultats.
* Technicien·ne Labo : prépare bancs, réalise acquisitions, assure maintenance 1er niveau.
* Responsable Qualité / Métrologie : gère étalonnages, audits, conformité documentaire.
* Chercheur·se / Analyste : interprète données, rédige articles/rapports.
* Admin IT : identités, sauvegardes, intégrations (LIMS/ELN, stockage).

## Objets du domaine (noyau)

* Projet : objectif, périmètre, livrables, budget, jalons.
* Campagne / Série d’essais : lot d’expériences homogènes.
* Expérience : instance d’un protocole appliqué à un échantillon donné.
* Run : exécution d’acquisition (timestamp, opérateur, statut).
* Banc de mesure : assemblage instrumenté (config, localisation).
* Instrument : spectromètre, microscope, pompe à vide, générateur, etc.
* Capteur : type (température, pression, optique…), plage, résolution, incertitude.
* Étalon / Référence : certificat, traçabilité, validité.
* Chaîne de mesure : succession capteurs→conditionnement→DAQ→logiciel.
* Protocole expérimental : paramètres, séquences, critères d’acceptation.
* Échantillon / Wafer / Composant : matériau, préparation, historique.
* Signal : temporel, spectral, image, courant/tension, XPS/SIMS, Raman, etc.
* Données : brutes (RAW), intermédiaires, traitées (features, courbes).
* Métadonnées : conditions ambiantes, versions, opérateurs, numéros de série.
* Calibration / Vérification : date, méthode, gamme, courbe, incertitude.
* Maintenance : préventive/corrective, tickets, MTBF/MTTR.
* Rapport : PDF/HTML, versionné, signé, annexes (scripts, courbes).
* Traçabilité / Audit : qui/quand/quoi, versions de protocole/logiciel.

![Diagramme fonctionnel (cas d’usage de l’application)](https://github.com/user-attachments/assets/5bd85b3d-1981-4965-b5cb-a7ca33842ece)

![Diagramme des objets métier (classes)](https://github.com/user-attachments/assets/aed5130c-e1ba-4965-ad9a-2ad3094505ba)

<img width="455" height="739" alt="Diagramme des processus du domaine" src="https://github.com/user-attachments/assets/2ed050f1-6e6b-4dbc-b87d-66712640e0a5" />

![Architecture logique de l’application](https://github.com/user-attachments/assets/a80189ed-a4f9-4213-8055-8d43f32bdff4)


