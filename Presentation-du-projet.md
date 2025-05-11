# Présentation du Projet : Vérificateur de Disponibilité de Médicaments

## Introduction

Le Vérificateur de Disponibilité de Médicaments est une application mobile qui permet aux utilisateurs de vérifier la disponibilité des médicaments dans les pharmacies à proximité. Ce projet répond à un besoin crucial dans le secteur de la santé, où les patients perdent souvent beaucoup de temps à chercher des médicaments spécifiques dans différentes pharmacies.

## Problématique

Dans de nombreuses régions, les patients font face à plusieurs défis lors de la recherche de médicaments :

- Manque d'information sur la disponibilité des médicaments
- Temps perdu à visiter plusieurs pharmacies
- Difficulté à trouver des alternatives en cas de rupture de stock
- Absence de système centralisé pour suivre les stocks de médicaments

Notre application vise à résoudre ces problèmes en offrant une plateforme collaborative où les utilisateurs peuvent partager et consulter des informations sur la disponibilité des médicaments.

## Solution proposée

Notre solution comprend :

1. **Une application mobile intuitive** permettant aux utilisateurs de rechercher des médicaments et de consulter leur disponibilité
2. **Un système collaboratif** où les administrateurs peuvent signaler la disponibilité des médicaments
3. **Une base de données** contenant des informations sur les médicaments et les pharmacies
4. **Une interface multilingue** (français et anglais) pour une accessibilité maximale

## Architecture technique

Le projet est divisé en deux parties principales :

### Backend (API REST)

- **Technologie** : Node.js avec Express
- **Base de données** : SQLite avec Sequelize ORM
- **Authentification** : JWT (JSON Web Tokens)
- **Tests** : Jest pour les tests unitaires et d'intégration

### Frontend (Application mobile)

- **Technologie** : React Native avec Expo
- **Navigation** : Expo Router
- **Gestion d'état** : Context API
- **Internationalisation** : i18n pour la prise en charge multilingue
- **Géolocalisation** : Expo Location pour trouver les pharmacies à proximité

## Fonctionnalités principales

### Pour tous les utilisateurs

- **Recherche de médicaments** par nom
- **Consultation des détails d'un médicament** (nom, description, forme, dosage)
- **Visualisation des rapports de disponibilité** pour chaque médicament
- **Recherche de pharmacies** par nom ou localisation
- **Affichage des pharmacies à proximité** sur une carte
- **Changement de langue** (français/anglais)

### Pour les utilisateurs authentifiés (rôle "user")

- **Confirmation ou contestation** des rapports existants
- **Consultation de leurs propres rapports**
- **Gestion de leur profil utilisateur**

### Pour les administrateurs (rôle "admin")

- **Création de rapports de disponibilité** pour les médicaments
- **Gestion des médicaments** (ajout, modification, suppression)
- **Gestion des pharmacies** (ajout, modification, suppression)
- **Vérification des rapports** soumis par les utilisateurs

## Démonstration

### Parcours utilisateur non authentifié

1. **Écran d'accueil** : Présentation des fonctionnalités principales
2. **Recherche de médicaments** : Saisie du nom d'un médicament
3. **Détails du médicament** : Affichage des informations et de la disponibilité
4. **Recherche de pharmacies** : Par nom ou à proximité
5. **Détails d'une pharmacie** : Informations, horaires et médicaments disponibles

### Parcours administrateur

1. **Connexion** : Avec les identifiants administrateur
2. **Tableau de bord** : Vue d'ensemble des rapports récents
3. **Création d'un rapport** : Sélection d'un médicament, d'une pharmacie et indication de la disponibilité
4. **Gestion des médicaments** : Ajout d'un nouveau médicament
5. **Gestion des pharmacies** : Modification des informations d'une pharmacie

## Aspects techniques notables

### Sécurité

- **Authentification JWT** pour sécuriser les routes protégées
- **Validation des données** côté serveur et client
- **Hachage des mots de passe** avec bcrypt
- **Protection contre les injections SQL** grâce à Sequelize

### Performance

- **Mise en cache** des résultats de recherche fréquents
- **Pagination** pour les listes de résultats
- **Chargement à la demande** des données
- **Optimisation des requêtes** à la base de données

### Expérience utilisateur

- **Interface intuitive** et adaptée aux mobiles
- **Thème sombre/clair** pour le confort visuel
- **Feedback immédiat** lors des actions utilisateur
- **Messages d'erreur clairs** en cas de problème

## Défis rencontrés et solutions

### Défi 1 : Gestion des données en temps réel

**Solution** : Mise en place d'un système de rapports avec horodatage et mécanisme de confirmation/contestation pour assurer la fiabilité des informations.

### Défi 2 : Précision de la géolocalisation

**Solution** : Utilisation de l'API Expo Location avec des options de précision ajustables et calcul de distance optimisé.

### Défi 3 : Multilinguisme

**Solution** : Implémentation d'un système de traduction complet avec détection automatique de la langue du système.

### Défi 4 : Expérience hors ligne

**Solution** : Stockage local des données récemment consultées pour permettre une utilisation limitée sans connexion internet.

### Défi 5 : Compatibilité multi-plateformes (Android et iOS)

**Solution** :
- Utilisation de composants adaptatifs qui s'ajustent automatiquement selon la plateforme
- Configuration spécifique pour iOS dans le fichier app.json pour gérer correctement la barre d'état
- Tests approfondis sur les deux plateformes pour identifier et résoudre les problèmes spécifiques

## Perspectives d'évolution

- **Notifications push** pour alerter les utilisateurs lorsqu'un médicament recherché devient disponible
- **Système de réservation** de médicaments directement via l'application
- **Intégration avec les systèmes d'inventaire des pharmacies** pour des données en temps réel
- **Version web** de l'application pour une utilisation sur ordinateur
- **Élargissement de la base de données** de médicaments et pharmacies

## Conclusion

Le Vérificateur de Disponibilité de Médicaments est une solution innovante qui répond à un besoin réel dans le domaine de la santé. En facilitant l'accès à l'information sur la disponibilité des médicaments, notre application contribue à améliorer l'expérience des patients et à optimiser leur parcours de soins.

Grâce à son architecture moderne, son interface intuitive et son approche collaborative, cette application a le potentiel de devenir un outil essentiel pour les patients, les professionnels de santé et les pharmacies.
