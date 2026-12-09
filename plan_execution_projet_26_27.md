***< Remplissez ou supprimer les parties encadrées par *< ... >* >***


# Plan d’exécution du Projet

*< Version 1.0 >*

*< 01/12/2026 >*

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

## 2. Projet

### 2.1. Description du produit

Actuellement, la maquette sur laquelle nous allons travailler n'est pas utilisée car les moyens de programation de cette dernière sont dépassés et inadaptés à une formation de systèmes embarqués.
Le projet consiste donc à rendre possible le pilotage et la lecture d'informations depuis une interface basse tension 3,3V afin de pouvoir y connecter un microcontrôleur ou  un FPGA.
*< Décrivez le produit fini attendu. Montrer clairement quels sont les besoins et comment le produit fini va répondre à ces besoins. >
### 2.2. Fonctionnalités

Pilotage 3,3V : Rendre possible le pilotage des différents actuateurs de la maquette via un connecteur. Une adaptation de tension sera nécessaire car le système industriel utilise une tension de 24V.

Acquisition 3,3V : Rendre accessible les entrées du systèmes (capteurs inductif) via un connecteur 3,3V. (pareil adaptation de tension nécessaire)

Acquisition RFID : Rendre accessible via un protocole "classique" (i2c, uart, spi) les différents lecteurs RFID. (actuellement protocole propriétaire pas/peu documenté)

Pilotage pupitre : Rendre accessible via un protocole "classique" la console du pupitre (protocole inconnu à ce stade)

### 2.3. Exigences opérationnelles

*< Définissez les exigences opérationnelles de votre produit en quantifiant les objectifs à atteindre. Les clients utiliseront ces objectifs pour valider la conformité de votre produit (et votre projet). Organiser cette partie en identifiant de manière unique chaque exigence unitaire. >*

### 2.4. Plan de validation

*< Définissez votre plan de validation du produit pour démontrer que le produit répond bien aux attentes du client. Vous devez définir les procédures de test et les démonstrations d’usage prévus pour valider les exigences définies avant. >*

## 3. Planning du projet

### 3.1. Jalons et délivrables

*< Rappelez les dates importantes du projet (périodes, revues, etc.) et les délivrables attendus : ce document, la documentation finale, code, etc. >*

### 3.2. Planning de la première période

*< Pour chaque sous-projet, donnez les objectifs de réalisation sur la première période. Lister les fonctionnalités qui seront opérationnelles à la fin de la période (nom, description) ainsi que leurs tests d’acceptation (autrement dit qu’est-ce qui permettra de dire que la fonctionnalité est réalisée). Attention prenez bien en compte le temps que vous pourrez y consacrer. >*

*< Pour chaque fonctionnalité, évaluez leur difficulté/durée et décomposer les en tâches à mener pour les réaliser. >*

### 3.3. Backlog

*< Backlog: donner la liste des fonctionnalités (nom, description) qui sont planifiées sur les périodes suivantes (pas besoin de préciser sur quelle période). Donner une priorité à ces fonctionnalités (au cas où il faudrait faire un choix). >*

## 4. Management du risque

*< Lister les risques (retard, échec, organisation, manque de connaissance, etc.) possible pour les différents sous-projets. Pour chacun proposer les actions à entreprendre pour prévenir le risque et y répondre s'il survient. >*
