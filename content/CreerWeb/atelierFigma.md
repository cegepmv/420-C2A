+++
date = '2026-10-02T12:41:10-04:00'
draft = false
title = 'Atelier Figma'
+++

## Partie 1 : Création du projet

### Étape 1 : Créer un projet

1. Ouvrez Figma.
2. Créez un nouveau fichier.
3. Renommez le projet : **Clinique Vétérinaire**.

### Étape 2 : Créer les cadres (Frames)

Créez **5 frames de type Desktop (1440 px)** et nommez-les :

- Accueil
- Services
- Équipe
- Rendez-vous
- Contact

![Création des cinq cadres Desktop dans Figma.](/images/atelier-figma/image1.png)

## Partie 2 : Création de la charte graphique

### Étape 3 : Définir les styles

Choisissez les styles suivants.

#### Couleurs

| Couleur | Code hexadécimal |
|---------|-----------------|
| Bleu | `#2A7DE1` |
| Blanc | `#FFFFFF` |
| Gris clair | `#F4F4F4` |

#### Typographie

| Élément | Police |
|---------|--------|
| Titres | Poppins Bold |
| Texte | Roboto Regular |

#### Boutons

- Fond bleu.
- Texte blanc.
- Coins arrondis.

## Partie 3 : Création des composants réutilisables

### Étape 4 : Créer le Header

Créez un rectangle pour le **Header**, de couleur gris clair (`#F4F4F4`).

#### Ajouter le logo

1. Choisissez l'outil **Texte (T)**.
2. Écrivez : **VetCare**.
3. Appliquez les propriétés suivantes :

| Propriété | Valeur |
|-----------|--------|
| Police | Poppins Bold |
| Taille | 36 px |
| Couleur | `#2A7DE1` |
| Position | À gauche du Header |
| Marge | Environ 40 px |

#### Ajouter le menu de navigation

Créez cinq zones de texte : **Accueil**, **Services**, **Équipe**, **Rendez-vous** et **Contact**.

| Propriété | Valeur |
|-----------|--------|
| Police | Roboto Regular |
| Taille | 20 px |
| Couleur | `#475569` |

Placez-les horizontalement à droite du logo.

![Logo VetCare et menu de navigation dans le Header.](/images/atelier-figma/image2.png)

#### Utiliser l'Auto Layout

1. Sélectionnez tous les liens du menu.
2. Appuyez sur **Shift + A** pour créer un **Auto Layout**.
3. Réglez la direction sur **Horizontal** et l'espacement sur **30 px**.

Le menu restera bien aligné.

#### Créer le composant Header

1. Sélectionnez le rectangle du Header, le logo et le menu.
2. Appuyez sur **Ctrl + Alt + K** ou choisissez **Create Component**.
3. Nommez le composant : **Header**.

Le composant apparaît alors dans le panneau **Assets**.

#### Réutiliser le Header

Dans les pages **Services**, **Équipe**, **Rendez-vous** et **Contact**, glissez simplement le composant ou copiez-collez-le sur chaque page.

### Étape 5 : Créer le Footer

Ajoutez les éléments suivants :

- Coordonnées.
- Réseaux sociaux.
- Copyright.

Transformez également le Footer en composant.

## Partie 4 : Réalisation des maquettes

### Page Accueil

Ajoutez :

- Une grande image **Hero** : un rectangle de **1200 × 350 px** avec une image.
- Le titre principal : **Clinique vétérinaire vetCare**.
- Un bouton **Prendre rendez-vous**.

#### Créer le bouton

1. Créez un rectangle avec les propriétés suivantes :

| Propriété | Valeur |
|-----------|--------|
| Dimensions | 200 × 50 px |
| Couleur | `#2A7DE1` |
| Coins arrondis | 8 px |

2. Ajoutez le texte **Prendre rendez-vous**, en blanc, à **16 px**.
3. Regroupez les éléments et centrez le texte dans le bouton.

![Maquette de la page Accueil de la clinique vétérinaire.](/images/atelier-figma/image3.png)

### Page Services

Ajoutez :

- Une liste de **3 services**.
- Des icônes ou des images.

![Maquette de la page Services.](/images/atelier-figma/image4.png)

### Page Équipe

Ajoutez :

- Les photos de **3 vétérinaires**, ou des icônes.
- Leur nom et leur spécialité.

![Maquette de la page Équipe.](/images/atelier-figma/image5.png)

### Page Rendez-vous

Ajoutez :

- Des rectangles avec du texte.
- Un bouton **Réserver maintenant**.

![Maquette de la page Rendez-vous.](/images/atelier-figma/image6.png)

### Page Contact

Ajoutez :

- L'adresse.
- Le téléphone.
- Une carte fictive.
- Un formulaire de contact.

![Maquette de la page Contact.](/images/atelier-figma/image7.png)

## Partie 5 : Création du prototype

### Étape 6 : Passer au mode Prototype

Créez les interactions suivantes :

| Élément | Action |
|---------|--------|
| Accueil | Aller à la page Accueil |
| Services | Aller à la page Services |
| Équipe | Aller à la page Équipe |
| Rendez-vous | Aller à la page Rendez-vous |
| Contact | Aller à la page Contact |

Pour l'animation, choisissez **Instant** ou **Smart Animate**.

### Étape 7 : Tester le prototype

1. Cliquez sur le bouton **Present**.
2. Vérifiez que tous les liens fonctionnent.
