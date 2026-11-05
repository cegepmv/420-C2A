+++
title = 'Organiser le travail avec GitHub Projects'
weight = 1
+++

Un **Project** GitHub est un espace qui permet de planifier et de suivre les activités d'une équipe. Il permet notamment de :

- créer des tâches (*Issues*);
- attribuer les tâches à des membres;
- définir des dates et des échéances;
- organiser les tâches dans un tableau Kanban;
- suivre la progression du projet.

## Les tâches (Issues)

Une *Issue* représente une tâche à réaliser dans le projet. Chaque tâche peut contenir :

- un titre;
- une description du travail attendu;
- un responsable (*Assignee*);
- des étiquettes (*Labels*);
- une échéance;
- des commentaires pour échanger avec l'équipe.

### Qu'est-ce qu'une bonne tâche ?

Une bonne tâche respecte cinq critères :

1. **Une seule responsabilité** : une tâche, un objectif.
2. **Réalisable en 2 à 4 heures** de travail.
3. **Formulée à l'infinitif** : « Créer… », « Valider… ».
4. **Testable** : on sait comment vérifier qu'elle est terminée.
5. **Assignée à une seule personne** responsable.

| Trop vague | Bonne tâche |
|---|---|
| Faire la base de données | Créer la page HTML d'accueil |
| Gérer les étudiants | Définir la charte graphique |
| Régler les bogues | Corriger l'interface de la page À propos |

## Les étiquettes (Labels)

Les *Labels* sont des étiquettes que l'on associe aux tâches pour les classer selon leur nature, leur priorité ou leur objectif. Ils permettent de :

- identifier rapidement le type de travail;
- organiser les tâches par catégorie;
- repérer les tâches prioritaires;
- filtrer les tâches dans GitHub Projects.

![Liste des étiquettes offertes par défaut dans un dépôt GitHub.](/images/projet-web/labels.png)

GitHub propose des étiquettes par défaut, mais l'équipe peut créer les siennes :

| Label | Quand l'utiliser |
|---|---|
| `feature` | Nouvelle fonctionnalité |
| `bugfix` | Correction d'une anomalie |
| `bd` | Base de données |
| `infra` | Podman, Nginx, configuration |
| `doc` | Documentation, README |

Ces étiquettes peuvent aussi servir de convention de nommage, sous la forme `label/numéro-issue-description-courte`, par exemple `feature/12-page-accueil`.

## Les jalons (Milestones)

Un *Milestone* représente une étape importante du projet. Il permet de :

- regrouper plusieurs tâches;
- définir une date cible;
- suivre le nombre de tâches terminées;
- visualiser la progression vers un objectif.

| Milestone | Date cible |
|---|---|
| M1 – Planification | 10 nov. |
| M2 – Création du contenu | 17 nov. |
| M3 – Conception du site | 24 nov. |
| M4 – Validation finale | 1er déc. |

Un jalon est atteint lorsque toutes les tâches qui lui sont associées sont terminées.

![Exemple de jalons dans GitHub avec leur échéance et leur pourcentage de progression.](/images/projet-web/milestones-exemple.png)

## Le tableau Kanban

GitHub Projects offre plusieurs vues. La vue **Board** présente les tâches sous forme de tableau Kanban, où chaque carte correspond à une *Issue*.

![Un GitHub Project affiché en vue Board, avec plusieurs colonnes d'avancement.](/images/projet-web/github-project-board.png)

Le tableau Kanban classe les tâches selon leur état d'avancement :

| À faire | En cours | Terminé |
|---|---|---|
| Rédiger la page À propos | Créer la page d'accueil | Définir le public cible |
| Créer les images | | |

Lorsqu'une tâche progresse, on la déplace dans la colonne correspondante. Le tableau permet ainsi de répondre rapidement à trois questions :

- Qu'est-ce qui reste à faire ?
- Qu'est-ce qui est en cours ?
- Qu'est-ce qui est terminé ?

Il indique aussi la personne responsable de chaque tâche.

![Tableau Kanban avec les colonnes Todo, In Progress et Done.](/images/projet-web/kanban.jpeg)

## Mise en pratique

Dans le GitHub Project de votre équipe :

1. Définissez 3 ou 4 jalons.
2. Créez au moins 8 tâches.
3. Attribuez chaque tâche à un membre de l'équipe.
4. Organisez les tâches dans un tableau Kanban.
5. Faites progresser les tâches au fil du travail.
