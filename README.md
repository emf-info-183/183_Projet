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

## Introduction au projet

Vous devez concevoir et implémenter une **application Web client/serveur** similaire à ce que vous avez réalisé dans les modules **294 / 295**, mais cette fois-ci en mettant l’accent sur **la sécurité**.

L’application est composée des éléments suivants :

- Un **client** en HTML / CSS / JavaScript, organisé en MVC avec approche SPA.
- Un **serveur** en **Node.js** avec découpe ROUTES / (MIDDLEWARE) / CONTROLEURS / MODELES
- Une **base de données MySQL**.

Vous implémentez des classes dans le code Javascript côté client.

**L'application devra être dockerisée dans des containers et pouvoir être exécutée dans Docker avec des données persistantes commitées dans GitHub.**

Chaque partie devra respecter les bonnes pratiques de sécurité vues durant le module et naturellement ce que vous avez vu durant les précédents modules de développements (293, 294, 295, etc.).

---

## Thématique / Sujet

Vous allez concevoir et développer une petite application client–serveur, dans la continuité des modules 294 et 295. L’objectif est simple : créer une solution fonctionnelle qui manipule une entité unique (par exemple : gestion de produits, gestion de personnes, gestion de rendez-vous, gestion d’articles, etc.). Le thème est totalement libre, mais doit rester volontairement minimaliste pour concentrer l’effort sur les mécanismes de sécurité vus durant le cours.

Votre application devra intégrer une gestion des utilisateurs et des rôles (ex. invité, utilisateu standard, administrateur). Vous devrez donc implémenter une authentification, une autorisation, ainsi que les contrôles d’accès nécessaires. D’un point de vue structure, le projet doit rester léger : deux tables suffisent généralement (entité + utilisateurs, éventuellement rôles). Vous pouvez ajouter une ou deux tables de référence si vous en avez besoin, mais évitez de complexifier inutilement.

L’objectif premier n’est pas de produire une interface graphique avancée, mais de mettre en œuvre des fonctionnalités robustes, correctement structurées et sécurisées : gestion des sessions, validation des entrées, protections contre les attaques classiques (XSS, injections, IDOR, mauvaise gestion des permissions…), et respect des bonnes pratiques présentées dans le module.

Le but final : démontrer que vous êtes capables de développer une application simple, mais sécurisée, en appliquant concrètement les concepts étudiés dans le cours.

---

## Fonctionnalités attendues

### Gestion des rôles

Votre application doit implémenter trois rôles :

#### Utilisateur non authentifié

- Peut consulter les ressources publiques présentes dans la base de données.
- Peut s'inscrire sur le site.

#### Utilisateur authentifié – rôle _standard_

- Peut effectuer un **CRUD complet** sur ses ressources.
- Peut modifier ses propres informations personnelles (mot de passe, nom, prénom).

#### Administrateur – rôle _admin_

- Dispose de toutes les permissions. 
- Peut effectuer un **CRUD sur les utilisateurs**.

---

## Fonctionnalités en lien avec la sécurité

Votre projet devra inclure et **justifier** les mécanismes suivants :

- **Login / Logout** sécurisés
- Utilisation de **sessions** côté serveur
- **Hashage des mots de passe** (bcrypt recommandé)
- **Chiffrement** des données sensibles (données personnelles des utilisateurs → nom, prénom)
- **Validation stricte** des entrées utilisateurs (côté client et serveur)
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

## Base de données

Votre base de données doit contenir :

### 1. Une table principale (vos ressources)

Vous choisissez une thématique (exemple : Livres, Cartes Pokémon, Produits, Personnes, ...)

Cette table contient au minimum :

- un identifiant
- un nom
- une description

Vous pouvez ajouter une **table de référence** liée par clé étrangère selon vos besoins.

### 2. Une table `t_user`

Avec les champs suivants :

- id
- nom
- prénom
- email
- mot de passe (hashé)
- rôle

Toutes les contraintes de sécurité doivent être mises en place (unique, not null, etc.)

### 3. Une table `t_audit`

Avec les champs suivants :

- id
- date et heure
- utilisateur
- message

---

## Travail à réaliser : Structure des activités

Votre projet sera alimenté au fur et à mesure en fonctions des activités effecturées durant le module.

À la fin du module, vous devrez fournir :

- Le code source complet dans GitHub.
- Une documentation structurée (voir table des matières), avec notamment Un argumentaire sur les choix de sécurité.
- Une démonstration fonctionnelle.
