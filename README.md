# Projet Fil Rouge – Module 183  
## Implémenter la sécurité d'une application  
**Durée :** Sur toute la durée du module  
**Modalités :** Travail individuel  
**Sujet :** Développement d’une application client/serveur sécurisée  
**Ressources :** Cours, exemples vus en classe, documentation officielle

---

## Objectifs du projet

À la fin du module, vous serez en mesure de :

- Concevoir et développer une application client/serveur sécurisée.  
- Intégrer des mécanismes d’authentification et d’autorisation.  
- Protéger votre site des vulnérabilités de sécurité.  
- Documenter et argumenter les choix techniques et sécuritaires.  
- Implémenter une base de données sécurisée et correctement structurée.

Ce projet servira de **fil rouge** : vous l’enrichirez à chaque chapitre théorique du module 183.

---

# Introduction au projet

Vous devez concevoir et implémenter une **application Web client/serveur** similaire à ce que vous avez réalisé dans les modules **294 / 295**, mais cette fois-ci en mettant l’accent sur **la sécurité**.

L’application est composée des éléments suivants :

- Un **client** en HTML / CSS / JavaScript, organisé en MVC avec approche SPA.  
- Un **serveur** en **Node.js**.  
- Une **base de données MySQL**.

Chaque partie devra respecter les bonnes pratiques de sécurité vues durant le module.

---

# Fonctionnalités attendues

## Gestion des rôles

Votre application doit implémenter trois rôles :

### Utilisateur non authentifié
- Peut consulter les ressources publiques présentes dans la base de données.
- Peut s'inscrire sur le site.

### Utilisateur authentifié – rôle *standard*
- Peut effectuer un **CRUD complet** sur les ressources principales.
- Peut modifier ses propres informations personnelles.

### Administrateur – rôle *admin*
- Dispose de toutes les permissions.
- Peut effectuer un **CRUD sur les utilisateurs**.

---

# Fonctionnalités en lien avec la sécurité

Votre projet devra inclure et **justifier** les mécanismes suivants :

- **Login / Logout** sécurisés  
- Utilisation de **sessions**  
- **Hashage des mots de passe** (bcrypt recommandé)  
- **Validation stricte** des entrées utilisateurs  
- Protection contre :
  - Injection SQL
  - XSS
  - Vol de session  
- Gestion d’erreurs sans divulgation d’informations sensibles  
- Gestion de logs et audit minimal

Chaque mécanisme devra être **argumenté** dans la documentation :  
→ Pourquoi l’utiliser ?  
→ Quelle menace est contrée ?  
→ Comment est-il implémenté techniquement ?

---

# Base de données

Votre base de données doit contenir :

### 1. Une table principale (vos ressources)
Vous choisissez une thématique (exemple : Livres, Cartes Pokémon, Produits, Personnes, ...)

Cette table contient au minimum :  
- un identifiant  
- un nom  
- une description  

Vous pouvez ajouter une **table de référence** liée par clé étrangère selon vos besoins.

### 2. Une table `users`
Avec les champs suivants :  
- id  
- nom  
- prénom  
- email  
- mot de passe (hashé)  
- rôle  

Toutes les contraintes de sécurité doivent être mises en place (unique, not null, etc.)

---

# Travail à réaliser : Structure des activités

Votre projet sera alimenté au fur et à mesure selon le modèle suivant, utilisé dans chaque activité du module :

## Étape 1 :  
Description théorique fournie en cours.

## Étape 2 :  
Mise en pratique dans un exercice spécifique.

## Étape 3:
Mise en pratique dans votre projet fil rouge.

## Étape 4 :  
Argumentation :  
- Pourquoi ce mécanisme ?  
- Quel problème résout-il ?  
- Comment l’avez-vous intégré au projet ?

## Étape 5 :  
Mise à jour de votre documentation et commit/push Git.

## Finalement :

À la fin du module, vous devrez fournir :

- Le code source complet dans GitHub.  
- Une documentation structurée (voir table des matières).  
- Un argumentaire sur les choix de sécurité.  
- Une démonstration fonctionnelle.

