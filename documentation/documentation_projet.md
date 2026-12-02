# Documentation du Projet – Module 183

## Implémenter la sécurité d'une application

La documentation du projet doit respecter la structure ci-dessous.  
Chaque section doit être remplie et mise à jour au fur et à mesure de l'avancement du projet.

---

## 1. Introduction

- Présentation générale du module. Vous présentez le sujet global du module en quelques phrases.
- Présentation des objectifs opérationnels du module.

---

## 2. Architecture générale

### 2.1 Vue d’ensemble

- **Présentation de la thématique choisie**.
*Présentez la thématique choisie en quelques phrases et pourquoi vous l'avez choisie.*

- **Schéma global de l’application (client – serveur – base de données)**.
*Vous proposez un schéma global de l'application et expliquez le rôle de chacune des parties.*

- **Description du fonctionnement général**.
*Vous expliquer comment fonctionnera votre application, qu'est-ce qu'il sera possible de faire dans la partie publique, qu'est-ce qu'il sera possible de faire lorsque l'on sera connecté en tant qu'utilisateur standard ou en tant qu'administrateur. Dites-en un maximum sur les possibilités offertes par votre application.*

### 2.2 Architecture côté client

- **Organisation MVC / SPA**
*Expliquez comment votre application sera organisée, comment le code sera structuré. Le plus simple est d'utiliser un schéma pour mettre en relation les différents éléments de votre application.*
- **Description des vues, contrôleurs, modèles**
*Expliquez le rôle de chacune des vues, contrôleurs et modèles.*

### 2.3 Architecture côté serveur

- **Structure du serveur Node.js**
*Expliquez comment est structuré votre serveur, le plus simple est d'utiliser un schéma. Mettez en relation les différents éléments.*
- **Routes principales**
*Décrivez les différentes routes nécessaires dans votre application et leur utilité, et quels utilisateurs vont les utiliser.*
- **Middlewares**
*Expliquez les différents middlewares que vous aller mettre en place et leur utilité dans l'application (authentification, validation des données, etc.)*
- **Contrôleurs**
*Décrivez les différents contrôleurs implémentés et leur utilité.*
- **Modèles avec gestion à la base de données**
*Décrivez les différents fichiers nécessaires à la connexion de la base de données et les différentes fonctions nécessaires pour votre application.*

### 2.4 Architecture de la base de données

- Schéma ER de la base de donnée  
- Tables utilisées et champs nécessaires
- Contraintes et clés étrangères
- `La base de données devra être créé via le fichier init.sql contenu dans le projet`

---

## 3. Gestion des utilisateurs et des rôles

### 3.1 Rôles implémentés

- Utilisateur non authentifié  
- Utilisateur standard  
- Administrateur

*Vous expliquez chacun des rôles très clairement.*

### 3.2 Permissions associées

- Tableau ou liste des actions permises par rôle  
- Justification des restrictions appliquées

*Vous mettez en relation les rôles implémentés et les différentes actions qu'ils peuvent exécuter. Vous expliquez clairement ce qu'ils peuvent faire ou ne pas faire.*

---

## 4. Authentification et autorisation

### 4.1 Processus d'inscription

- Explication du processus d'inscription (actions à faire, champs à remplir, etc.)
- Vérifications effectuées côté client/serveur  
- Validation des données

### 4.2 Processus de connexion

*Vous expliquez de bout en bout comment se déroule le processus de connexion d'un utilisateur.*

- Processus
- Détails de la gestion des sessions
- Pages ou routes impliquées  
- Traitement des erreurs
- Extraits de code

### 4.3 Hashage des mots de passe

*Vous expliquez le processus de hachage et de contrôle des mots de passe.*

- Méthode utilisée (bcrypt/argon2)  
- Paramètres choisis (nombre de rounds, justification)
- Extraits de code

### 4.4 Gestion de l’autorisation

*Vous expliquez comment les routes sont protégées et comment vous vérifiez le rôle et les droits des utilisateurs.*

- Protection des routes  
- Vérification du rôle dans les contrôleurs  
- Justification technique

---

## 5. Sécurisation de l’application

### 5.1 Validation des entrées

*Expliquez comment vous valider les données côté client et côté serveur.*

- Méthode utilisée (sanitization, validation serveur)  
- Exemples concrets
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?
→ Extraits de code

### 5.2 Protection contre les attaques courantes

*Expliquez comment vous vous protégez des principales attaques courantes.*

- Injection SQL  
- XSS  
- Vol de session / fixation de session  
- Autres protections pertinentes
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?
→ Extraits de code

### 5.3 Gestion des erreurs

*Expliquez comment sont gérés les logs dans votre application.*

- Stratégie mise en place  
- Messages affichés côté client  
- Informations masquées côté serveur
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?
→ Extraits de code

### 5.4 Chiffrement des données

- Stratégie mise en place et quelles données sont chiffrées
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ? 
→ Comment est-il implémenté techniquement ?
→ Extraits de code

---

## 6. Logs et audit

### 6.1 Types d'événements enregistrés dans la table d'audit

*Vous expliquez ce qui est audité et pourquoi c'est audité.*

- Connexions / Déconnexions
- Actions pertinentes

### 6.2 Format et emplacement des logs

*Vous expliquez ce qui est loggué et pourquoi c'est audité.*

- Types de messages
- Structure JSON / texte  
- Dossiers utilisés

---

## 7. Tests

### 7.1 Tests fonctionnels

*Vous testez les différentes fonctionnalités de votre application et vous produisez un tableau récapitulatif.*

- Scénarios testés
- Résultat attendu
- Résultats obtenus
- Date et heure du tests.
- Personne ayant fait le test.

### 7.2 Tests de sécurité

*Vous établissez un tableau de tests de sécurité avec les vulnérabilités testées, le scénario utilisée pour tester les vulnérabiltés, les résultats attendus et mettez les résultats obtenus.*

Voici ce que l'on devrait retrouver dans votre tableau:

- Vulnérabilités
- Scénario
- Résultat attendu
- Résultat obtenu  
- Date et heure du tests.
- Personne ayant fait le test.
- Utilisation éventuelle d’outils (Postman, `OWASP ZAP`)

Tous les tests devraient être réussis. Si des vulnérabilités demeuraient, vous donnez une contre-mesure à appliquer pour résoudre le problème.

## 9. Conclusion

### 9.1 Ce que j'ai appris

### 9.2 Ce que j'ai aimé

### 9.3 Ce que je n'ai pas aimé

### 9.4 Conclusion personnelle
