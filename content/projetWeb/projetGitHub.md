+++
title = "Connecter VS Code à GitHub et publier un site"
weight = 3
+++

## Connecter VS Code à votre dépôt GitHub

### 1. Préparer l'environnement

- **Créer un compte GitHub** : inscrivez-vous gratuitement sur GitHub pour héberger vos dépôts (*repositories*). Consultez le guide « Démarrez votre projet avec GitHub » si vous débutez.
- **Installer Git** : VS Code gère l'interface visuelle, mais a besoin de Git installé sur votre poste.
- **Connecter votre compte** : dans VS Code, ouvrez l'icône **Comptes** (en bas à gauche) et connectez-vous à GitHub.

### 2. Récupérer un projet

- **Cloner un dépôt existant** : ouvrez la vue **Contrôle de code source** (`Ctrl+Shift+G` ou `Cmd+Shift+G`), cliquez sur **Cloner le dépôt** (*Clone Repository*), choisissez **Cloner depuis GitHub**, sélectionnez votre projet et choisissez un dossier local.

### 3. Sauvegarder et synchroniser vos changements

1. Modifiez vos fichiers dans l'éditeur.
2. **Stager** : dans l'onglet **Contrôle de code source**, cliquez sur le **+** à côté des fichiers modifiés pour préparer la sauvegarde.
3. **Commit** : écrivez un court message décrivant vos changements, puis cliquez sur **Valider** (*Commit*).
4. **Push / Pull** : cliquez sur **Synchroniser les modifications** (*Sync Changes*) pour envoyer (*push*) vos commits vers GitHub ou récupérer (*pull*) ceux des autres.

## Publier le site avec GitHub Pages

### 1. Vérifier la structure de vos fichiers

Pour un site HTML simple, assurez-vous que la page d'accueil s'appelle bien `index.html` (en minuscules) et qu'elle se trouve à la racine du dossier que GitHub Pages publiera.

> **Pour un site Hugo** : GitHub Pages doit publier le site généré par Hugo, et non les fichiers sources Markdown. Configurez une action GitHub pour construire le site et publier le dossier généré (généralement `public/`). La configuration « Deploy from a branch » décrite ci-dessous convient plutôt à un site HTML déjà prêt à publier.

### 2. Activer GitHub Pages sur votre dépôt

1. Ouvrez votre dépôt sur GitHub dans votre navigateur.
2. Cliquez sur l'onglet **Settings** (dans le menu du dépôt).
3. Dans le menu latéral, sous **Code and automation**, cliquez sur **Pages**.
4. Sous **Build and deployment**, laissez **Source** sur **Deploy from a branch**.
5. Sous **Branch**, choisissez `main`, laissez le dossier sur `/ (root)`, puis cliquez sur **Save**.

### 3. Récupérer l'adresse de votre site en ligne

- **Patientez 1 à 2 minutes** : GitHub construit votre site en arrière-plan.
- **Actualisez la page** : un encadré apparaît en haut de la section Pages avec le message *« Your site is live at... »*, suivi de votre lien public, au format `https://[nom-compte].github.io/[nom-depot]/`.
- **Mises à jour automatiques** : après chaque `git push` depuis VS Code, GitHub Pages mettra votre site à jour après quelques instants, une fois la publication terminée.
