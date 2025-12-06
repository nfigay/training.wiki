# 1.Diagramme des objets métier

<img width="453" height="382" alt="image" src="https://github.com/user-attachments/assets/caa8a185-e58b-4d05-8d01-7d78a6b14c1f" />

* But : modéliser les entités métier du domaine procédé et leurs relations. * Éléments principaux et signification :
* Site : représente un site industriel (usine, plateforme). Attributs : siteCode, name.
* ProcessUnit : unité de traitement (ex : unité de distillation). Liée à un Site.
* Equipment : équipement individuel (colonne, pompe, échangeur). Attributs : equipmentId, type, status. Lié à une ProcessUnit.
* Stream : courant/fluides entre équipements (débit, composition). Connecte ProcessUnit ou Equipment.
* Sensor : capteur mesurant une grandeur (ex : pression). Associé à un/e Equipment.
* Actuator : élément pilotable (vanne, variateur). Associé à Equipment.
* ControlLoop : boucle de commande (liaison Sensor ↔ Actuator, contient setPoint, mode).
* Alarm : alarme générée par équipement/boucle, contient gravité et message.
* WorkOrder : ordre de maintenance / intervention sur un équipement.

# 2.Diagramme des processus dans le domaine

<img width="432" height="370" alt="image" src="https://github.com/user-attachments/assets/beab1cd5-4f1b-4ac9-a838-eff356b50b16" />

* But : décrire un processus opérationnel typique — par ex. détecter une anomalie et gérer l’intervention.
* Étapes (expliquées) :
* Opérateur consulte le tableau de bord (Dashboard).
* Si une anomalie (alarme) est détectée :
* l’opérateur acquitte l’alarme (acknowledge),
* analyse les données historiques (Historian) pour comprendre la cause,
* décide si une action correctrice automatique est possible ou si on crée un ordre de travail pour maintenance.
* si action corrective immédiate : ajuste setpoint / passe en pilotage manuel.
* Sinon : surveillance normale continue.

# 3.Diagramme fonctionnel de l'application supportant l'activité

<img width="453" height="382" alt="image" src="https://github.com/user-attachments/assets/a03b2939-d0e6-4323-8bf3-4e29aac775ff" />

# 4.Architecture de l'application

<img width="258" height="478" alt="image" src="https://github.com/user-attachments/assets/c559c784-1e1f-4a55-a0fa-f0c5824ee966" />


