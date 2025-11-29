# Documentation du Projet – Module 183

## Implémenter la sécurité d'une application

La documentation du projet doit respecter la structure ci-dessous.  
Chaque section doit être remplie et mise à jour au fur et à mesure de l'avancement du projet.

---

## 1. Introduction

- Présentation générale du module  

---

## 2. Architecture générale

### 2.1 Vue d’ensemble

- Présentation de la thématique choisie
- Schéma global de l’application (client – serveur – base de données)
- Description du fonctionnement général

### 2.2 Architecture côté client

- Organisation MVC / SPA  
- Description des vues, contrôleurs, modèles

### 2.3 Architecture côté serveur

- Structure du serveur Node.js  
- Routes principales
- Eventuels middlewares
- Contrôleurs
- Modèles avec gestion à la base de données

### 2.4 Architecture de la base de données

- Schéma ER de la base de donnée  
- Tables utilisées  
- Contraintes et clés étrangères
- `La base de données devra être créé via le fichier init.sql contenu dans le projet`

---

## 3. Gestion des utilisateurs et des rôles

### 3.1 Rôles implémentés

- Utilisateur non authentifié  
- Utilisateur standard  
- Administrateur

### 3.2 Permissions associées

- Tableau ou liste des actions permises par rôle  
- Justification des restrictions appliquées

---

## 4. Authentification et autorisation

### 4.1 Processus d'inscription

- Vérifications effectuées côté serveur  
- Validation des données

### 4.2 Processus de connexion

- Détails de la gestion des sessions  
- Pages ou routes impliquées  
- Traitement des erreurs

### 4.3 Hashage des mots de passe

- Méthode utilisée (bcrypt/argon2)  
- Paramètres choisis (nombre de rounds, justification)

### 4.4 Gestion de l’autorisation

- Protection des routes  
- Vérification du rôle dans les contrôleurs  
- Justification technique

---

## 5. Sécurisation de l’application

### 5.1 Validation des entrées

- Méthode utilisée (sanitization, validation serveur)  
- Exemples concrets
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?

### 5.2 Protection contre les attaques courantes

- Injection SQL  
- XSS  
- Vol de session / fixation de session  
- Autres protections pertinentes
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?

### 5.3 Gestion des erreurs

- Stratégie mise en place  
- Messages affichés côté client  
- Informations masquées côté serveur
- **Argumentation des mécanimes utilisées** :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?

---

## 6. Logs et audit

### 6.1 Types d'événements enregistrés

- Connexions  
- Actions sensibles  
- Erreurs serveur

### 6.2 Format et emplacement des logs

- Structure JSON / texte  
- Dossiers utilisés

### 6.3 Relecture et exploitation des logs

- Exemple d'analyse  
- Utilité en cas d’incident

---

## 7. Tests

### 7.1 Tests fonctionnels

- Scénarios testés  
- Résultats obtenus

### 7.2 Tests de sécurité

- Tests manuels  
- Utilisation éventuelle d’outils (Postman, `OWASP ZAP`)

---

## 8. Déploiement

### 8.1 Préparation du serveur

- Variables d’environnement  
- Configuration de production

### 8.2 Procédure de déploiement

- Étapes à suivre  
- Commandes nécessaires

### 8.3 Checklist de sécurité avant mise en production

- Points vérifiés  
- Erreurs critiques à éviter

---

## 9. Conclusion

### 9.1 Ce que j'ai appris

### 9.2 Ce que j'ai aimé

### 9.3 Ce que je n'ai pas aimé

### 9.4 Conclusion personnelle
