# Architecture du Prototype — Liferay ↔ JBoss EAP (EJB)

Ce wiki documente le prototype d'interopérabilité opérationnelle continue basé sur :
- Liferay comme socle de publication et de collaboration
- JBoss EAP comme socle applicatif métier (EJB, REST, JMS)
- Une séparation nette des préoccupations entre UI/Publication ↔ Métier/Transactions

## Vue d'ensemble (C4 — Niveau Contexte)

```mermaid
C4Context
title Système global — Prototype interopérabilité Liferay ↔ EJB

Person(user, "Utilisateur métier", "Accède via le portail d'entreprise")
System(liferay, "Liferay Portal", "Publication, UI, workflows et collaboration")
System(eap, "JBoss EAP / Applications métier", "Services métier transactionnels via EJB")
System_Ext(db, "Base de données", "Stockage persistant")
System_Ext(esb, "Systèmes tiers", "ERP / PLM / Legacy / Services Cloud")

Rel(user, liferay, "Navigation, consultation, actions métier")
Rel(liferay, eap, "Appels REST / JMS → services métier")
Rel(eap, db, "Lecture / écriture")
Rel(eap, esb, "Interop via API ou messages")

### 📄 2 — `Contexte-C1.md`
```md
# C1 — Diagramme de Contexte

Le prototype vise à étudier l'interopérabilité continue dans un SI d'entreprise moderne.
On sépare :
- **les fonctions métier / transactions** → EJB sur JBoss EAP
- **la publication / interaction utilisateur** → Liferay via modules OSGi

```mermaid
C4Context
title Système global — Prototype interopérabilité Liferay ↔ EJB

Person(user, "Utilisateur métier")
System(liferay, "Liferay Portal", "UI, publication, portail")
System(eap, "JBoss EAP", "Logique métier transactionnelle (EJB)")
System_Ext(db, "Base de données", "")
System_Ext(esb, "Systèmes tiers externes", "")

Rel(user, liferay, "Accès UI")
Rel(liferay, eap, "REST / JMS")
Rel(eap, db, "SQL via JPA")
Rel(eap, esb, "Interop via API ou messages")