# Philosophie et Architecture du Projet

**Comprendre cette page est essentiel avant d'écrire la moindre ligne de code.** Elle explique le "pourquoi" derrière nos choix techniques et la structure globale d'Atomic-Hydra.

---

### Les Concepts Fondateurs

#### ⚛️ Le Principe Atomique : Modularité et Stabilité

Le design "atomique" signifie que chaque fonctionnalité majeure (la bibliothèque de jeux, le portail musical, etc.) est un **module complètement indépendant**, appelé "Atome".

Chaque atome :
-   Gère son propre état interne.
-   Possède sa propre interface utilisateur.
-   Communique avec le noyau via une API stricte et ne peut pas interagir directement avec les autres atomes.

**Avantage :** Si le module musical plante, il n'entraînera jamais le crash du reste de l'application. Cette isolation garantit une robustesse exceptionnelle.

#### 🐍 Le Noyau Hydra : Orchestration et Services

Le noyau, ou "Hydra", n'est pas une fonctionnalité en soi. Son rôle est celui d'un **orchestrateur**.

Il est responsable de :
1.  **Charger et décharger les atomes.**
2.  Fournir une **interface utilisateur globale** (la fenêtre principale, la barre latérale, les onglets).
3.  Exposer des **APIs de services communs** ([[Guide des APIs Internes]]) que les atomes peuvent consommer (ex: notifications, gestion des fichiers, authentification).
4.  Gérer la communication inter-modules via un **bus d'événements**.

### Schéma de l'Architecture

Voici une vue simplifiée de l'interaction entre le noyau et les modules.

```mermaid
graph TD
    subgraph Noyau Hydra
        direction LR
        CoreAPI[API des Services]
        EventBus[Bus d'Événements]
    end

    subgraph "Atomes (Modules)"
        direction TB
        ModuleJeux[🎮 Bibliothèque de Jeux]
        ModuleMusique[🎵 Portail Musical]
        ModuleLauncher[🚀 Lanceur]
    end

    ModuleJeux -- utilise --> CoreAPI
    ModuleMusique -- utilise --> CoreAPI
    ModuleLauncher -- utilise --> CoreAPI

    ModuleJeux -- émet/écoute --> EventBus
    ModuleMusique -- émet/écoute --> EventBus
    ModuleLauncher -- émet/écoute --> EventBus