# Cahier des charges – Application Web de Gestion d’Événements et d’Inscriptions

## 1. Présentation générale

L’objectif est de développer une **application web de gestion d’événements** permettant à un organisateur de :

- Créer plusieurs événements
- Générer un **lien d’inscription unique par événement**
- Collecter et gérer les données des inscrits
- Réutiliser les données d’un participant sur plusieurs événements
- Suivre l’historique des participations au fil du temps

## 2. Fonctionnalités attendues

### 2.1. Gestion des événements

- Création d’événement
- Modification d’événement
- Suppression d’événement
- Génération automatique d’un lien unique par événement

### 2.2. Inscription des participants

- Formulaire personnalisé selon l’événement
- Lien dédié pour accéder au formulaire
- Collecte structurée des données
- Système de confirmation
- Association d’un participant existant à plusieurs événements (évite les doublons)

### 2.3. Base de données participants

- Un participant peut appartenir à plusieurs événements
- Stockage unique par participant
- Association n-n Participant ↔ Événement

### 2.4. Administration

- Gestion des utilisateurs :
  - Super administrateur
  - Organisateur
  - Autres rôles éventuels
- Différents niveaux d’accès selon les rôles

## 3. Architecture fonctionnelle

### 3.1. Gestion des événements

#### 3.1.1. Création d’un événement

Champs nécessaires :

1. Titre
2. Description
3. Image (affiche de l’événement)
4. Date de début
5. Date de fin
6. Heure
7. Lieu
8. Type : présentiel / en ligne
9. Capacité maximale
10. Organisateur
11. Catégorie
12. Statut : brouillon / publié / terminé
13. Lien d’inscription généré automatiquement

#### 3.1.2. Vue publique de l’événement (via le lien)

L’utilisateur voit :

- Image
- Titre
- Description
- Date
- Lieu
- Bouton "S’inscrire"

## 3.2. Formulaire d'inscription

### Champs généraux

1. Nom
2. Post-nom
3. Prénom
4. Email
5. Téléphone
6. Sexe
7. Pays
8. Ville
9. Famille (Oui / Non)
10. Nombre d’enfants < 12 ans
11. Santé :

- Allergies
- Maladies chroniques
- Médicaments en possession

## 3.3. Gestion des participants

- Consultation des participants inscrits par événement
- Association des participants à un événement
- Moyen de confirmation (email / téléphone / autre)
- Suivi de présence (fonctionnalité future)

## 3.4. Statistiques

### Statistiques globales

- Nombre total d’événements
- Nombre total de participants
- Répartition par ville
- Filtres divers

### Statistiques par événement

- Nombre de participants
- Nombre de familles
- Filtres avancés

## 3.5. Export & communication

- Export des données et rapports en PDF
- Export filtré (participants, statistiques, etc.)
- Possibilité de contacter les inscrits pour information ou rappel

## 3.6. Administration

- Gestion des utilisateurs
- Gestion des rôles
- Permissions selon rôle

## 4. Résultats attendus

L’application doit permettre :

1. Création d’événements illimités
2. Génération de liens uniques par événement
3. Collecte et stockage des données des participants
4. Recherche globale de participants
5. Consultation de l’historique des inscriptions
6. Export de données
7. Analyse statistique

## 5. Cas d’utilisation (séquence)

### 1. Création d’événement

- Organisateur → crée → publie → reçoit le lien d’inscription

### 2. Inscription participant

- Participant → ouvre lien → remplit le formulaire → inscription enregistrée

### 3. Gestion admin

- Admin → consulte les participants → filtre → exporte les données

## 6. Choix technologiques (proposés)

- **Frontend :** Next.js
- **Backend & BDD :** Firebase (Auth, Firestore, Storage)
- Autres technologies possibles selon besoins (à préciser)
