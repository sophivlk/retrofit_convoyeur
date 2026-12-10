***< Remplissez ou supprimer les parties encadrées par *< ... >* >***


# Plan d’exécution du Projet

Version 1.0

10/12/2026

### Auteurs

*< R.E.T.R.O.T.A.P.I.S. : Réanimation Électronique d'un Truc Roulant Obsolète Transformé en Appareil Presque Intelligent et Saucisse>*

Laurène Bernier 
Sophia Loukili
Yanis Cousseau

## 1. Équipe

*< Listez les membres de votre équipe. Lister les compétences de chaque des membres de l’équipe et mettre en avant les points différenciant de chacun. >*

Laurène : Regard neuf sur le monde des automates industriel, CAO

Sophia : Connaissance des bus de terrain utilisés (modbus), électronique (design de PCB) et commandes

Yanis : Familiarité avec les automates industriels, électronique, câblage

*< Identifiez un membre pour chaque période qui aura la charge de s’assurer de la bonne avancée du projet (ce n’est pas le chef de projet, mais plus un « coach » qui s’assurera que l’équipe fonctionne bien). Ce coach doit être différent à chaque période. >*

| Période | Coach |
| :--- | :---: |
| 1 (du 11 janvier au 5 février) | Yanis |
| 2 (du 8 mars au 2 avril) | Sophia |
| 3 (du 3 mai au 28 mai) | Laurène |

## 2. Projet

### 2.1. Description du produit

Actuellement, la maquette sur laquelle nous allons travailler n'est pas utilisée car les moyens de programation de cette dernière sont dépassés et inadaptés à une formation de systèmes embarqués.
Le projet consiste donc à rendre possible le pilotage et la lecture d'informations depuis une interface basse tension 3,3V afin de pouvoir y connecter un microcontrôleur ou  un FPGA.
*< Décrivez le produit fini attendu. Montrer clairement quels sont les besoins et comment le produit fini va répondre à ces besoins. >

### 2.2. Fonctionnalités

Rendre pilotable la maquette et pouvoir utiliser les tags RFID.

### 2.3. Exigences opérationnelles

Pilotage 3,3V : Rendre possible le pilotage des différents actuateurs de la maquette via un connecteur. Une adaptation de tension sera nécessaire car le système industriel utilise une tension de 24V.

Acquisition 3,3V : Rendre accessible les entrées du systèmes (capteurs inductif) via un connecteur 3,3V. (pareil adaptation de tension nécessaire)

Acquisition RFID : Rendre accessible via un protocole "classique" (i2c, uart, spi) les différents lecteurs RFID. (actuellement protocole propriétaire pas/peu documenté)

Pilotage pupitre : Rendre accessible via un protocole "classique" la console du pupitre (protocole inconnu à ce stade)

*< Définissez les exigences opérationnelles de votre produit en quantifiant les objectifs à atteindre. Les clients utiliseront ces objectifs pour valider la conformité de votre produit (et votre projet). Organiser cette partie en identifiant de manière unique chaque exigence unitaire. >*

### 2.4. Plan de validation

Pour valider les exigences, nous développerons un programme sur microcontrôleur ou FPGA qui permettra de contrôler les actionneurs et les composants RFID.

*< Définissez votre plan de validation du produit pour démontrer que le produit répond bien aux attentes du client. Vous devez définir les procédures de test et les démonstrations d’usage prévus pour valider les exigences définies avant. >*

## 3. Planning du projet
### 3.1. Jalons et délivrables

Refaire fonctionner la maquette de la ligne flexible (actionneur, automate, RFID, pupitre) et diagnostique des avaries.

Du 11 janvier au 5 février :
Développement de la carte d'adaptation de tension 24-3.3V pour les entrées et pour les sorties c'est 3.3-24V. En parallèle, comprendre et faire fonctionner RFID et l'écran du pupitre.
Commencer à investiguer le protocole de ces deux derniers. 

Du 8 mars au 2 avril :
Interfaçage/Adaptateur FIPIO/UART/I2C

Du 3 mai au 28 mai :
Développement des outils de validations.

*< Rappelez les dates importantes du projet (périodes, revues, etc.) et les délivrables attendus : ce document, la documentation finale, code, etc. >*

### 3.2. Planning de la première période

**Objectif de la période (11 janvier – 5 février)** : développer la carte d'adaptation de tension (24V → 3,3V pour les entrées, 3,3V → 24V pour les sorties) et, en parallèle, comprendre et faire fonctionner le RFID et l'écran du pupitre, en commençant à investiguer leurs protocoles.

#### Fonctionnalités opérationnelles à la fin de la période

| Réf. | Fonctionnalité | Description | Test d'acceptation | Difficulté |
| :--- | :--- | :--- | :--- | :--- |
| F1 | Adaptation des entrées 24V → 3,3V | Carte qui rend les capteurs inductifs de la maquette lisibles sur un connecteur 3,3V | Quand un capteur inductif change d'état, le niveau 3,3V correspondant change sur le connecteur | Maîtrisée (électronique et design de PCB déjà connus dans l'équipe) |
| F2 | Adaptation des sorties 3,3V → 24V | Carte qui permet de commander les actionneurs de la maquette depuis un connecteur 3,3V | Un signal 3,3V appliqué au connecteur commande l'actionneur correspondant | Maîtrisée (idem F1) |
| F3 | Prise en main du RFID | Comprendre le fonctionnement des lecteurs RFID et les faire fonctionner | Un tag présenté à un lecteur est détecté et son contenu est exploitable | Incertaine (protocole propriétaire, pas ou peu documenté) |
| F4 | Prise en main de l'écran du pupitre | Comprendre et faire fonctionner l'écran de la console du pupitre | Un affichage est obtenu sur l'écran du pupitre | Incertaine (protocole inconnu à ce stade) |
| F5 | Début d'investigation des protocoles | Commencer à investiguer le protocole du RFID et celui du pupitre | Les observations sur les deux protocoles sont consignées par écrit | Incertaine |

*Les durées ne sont pas encore estimées : l'équipe les fixera à la fin de la séance du 14 janvier.* **[à confirmer]**

#### Décomposition en tâches **[proposition à ajuster par l'équipe]**

- **F1 et F2** : relever les signaux d'entrée et de sortie de la maquette → concevoir le schéma de la carte → réaliser la carte → la tester sur la maquette.
- **F3, F4 et F5** : examiner le matériel existant (lecteurs RFID, console du pupitre) → observer ce qui est échangé → consigner les observations → tenter de faire fonctionner chaque élément.
- **Transverse** : remettre la maquette en état et diagnostiquer les avaries (jalon de la section 3.1).

#### Planning par séance **[proposition à ajuster par l'équipe]**

- **Jeudi 14 janvier** : prise en main de la maquette, état des lieux et diagnostic des avaries, liste des signaux d'entrée et de sortie, estimation des durées.
- **Jeudi 21 janvier** : conception de la carte d'adaptation (entrées et sorties) ; premiers essais sur le RFID et l'écran du pupitre.
- **Jeudi 28 janvier** : finalisation de la conception de la carte ; poursuite de l'investigation des protocoles.
- **Mardi 2 février** : réalisation et premiers tests de la carte.
- **Jeudi 4 février (2h)** : bilan de la période, mise à jour du plan d'exécution, préparation de la période 2.

### 3.3. Backlog

Fonctionnalités prévues sur les périodes 2 et 3, classées par priorité (1 = la plus haute). Cet ordre est une **proposition à confirmer** : il s'appuie sur les fonctionnalités annoncées en 2.2 (rendre la maquette pilotable et utiliser les tags RFID).

| Priorité | Fonctionnalité | Description |
| :---: | :--- | :--- |
| 1 | Interfaçage RFID via un protocole « classique » | Interfaçage/adaptateur FIPIO/UART/I2C : rendre les lecteurs RFID accessibles en I2C, UART ou SPI à la place du protocole propriétaire actuel |
| 2 | Outils de validation | Programme sur microcontrôleur ou FPGA qui contrôle les actionneurs et les composants RFID, pour valider les exigences (voir 2.4) |
| 3 | Pilotage du pupitre via un protocole « classique » | Rendre la console du pupitre accessible via un protocole « classique » (protocole inconnu à ce stade) |

## 4. Management du risque

Les risques ci-dessous découlent de ce qui est écrit dans les sections précédentes. Les actions de prévention et de réponse sont des **propositions à confirmer** par l'équipe.

| Réf. | Risque | Sous-projet | Prévention | Réponse si le risque survient |
| :--- | :--- | :--- | :--- | :--- |
| R1 | Le protocole des lecteurs RFID est propriétaire et peu documenté | RFID | Commencer l'investigation dès la période 1 (F3, F5) et consigner les observations | Concentrer le temps sur le RFID (priorité 1 du backlog) et réduire le périmètre des autres fonctionnalités |
| R2 | Le protocole de la console du pupitre est inconnu | Pupitre | Commencer l'investigation dès la période 1 (F4, F5) | Pupitre en priorité 3 du backlog : le sacrifier en dernier recours pour garder le RFID et les outils de validation |
| R3 | La maquette est en avarie ou ne fonctionne pas comme attendu | Maquette | Diagnostiquer les avaries dès la séance du 14 janvier | Replanifier les séances de la période 1 autour de la remise en état |
| R4 | Erreur de conception de la carte d'adaptation (le système industriel est en 24V, le microcontrôleur en 3,3V) | Carte d'adaptation | Faire relire le schéma par un second membre de l'équipe et tester la carte avant de la connecter à la maquette | Corriger la conception et refaire la carte |
| R5 | Délai pour obtenir la carte ou les composants | Carte d'adaptation | Finaliser la conception de la carte le 28 janvier au plus tard | Avancer sur le RFID et le pupitre pendant l'attente |
| R6 | Temps limité (3 périodes, séances hebdomadaires) | Tous | Backlog priorisé, un coach différent à chaque période, bilan à chaque fin de période | Réviser les priorités du backlog avec l'équipe |
| R7 | Connaissances inégales dans l'équipe sur les automates industriels | Tous | Partager les compétences : Yanis (automates, câblage), Sophia (bus de terrain, PCB, commandes), Laurène (CAO) | Faire travailler en binôme sur les sujets nouveaux |
