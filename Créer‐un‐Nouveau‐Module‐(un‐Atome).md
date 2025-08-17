# Créer un Nouveau Module (un "Atome")

Ce guide vous montrera comment étendre les fonctionnalités d'Atomic-Hydra en créant votre propre module. C'est la meilleure façon de contribuer au projet !

### Prérequis

Assurez-vous d'avoir un environnement de développement fonctionnel. Si ce n'est pas le cas, suivez d'abord le guide [[Mettre en Place son Environnement de Développement]].

### 1. Structure d'un Module

Chaque module réside dans le dossier `/src/modules/` et doit respecter une structure minimale :

/src/modules/mon-nouveau-module/
├── components/         # Composants UI spécifiques au module
├── manifest.json       # Fichier de description du module
└── index.js            # Point d'entrée du module


### 2. Le `manifest.json`

Ce fichier est la carte d'identité de votre module. Le noyau Hydra l'utilise pour savoir comment charger et afficher votre atome.

```json
{
  "id": "mon-nouveau-module",
  "name": "Mon Nouveau Module",
  "version": "1.0.0",
  "icon": "icon-name-from-icon-library",
  "entrypoint": "index.js",
  "permissions": [
    "notifications",
    "filesystem.read"
  ]
}
id : Un identifiant unique en kebab-case.

name : Le nom affiché dans l'interface.

icon : L'icône affichée dans la barre latérale.

permissions : Les [[Guide des APIs Internes|APIs du noyau]] que votre module a le droit d'utiliser.

3. Le Point d'Entrée (index.js)
C'est ici que la logique de votre module prend vie. Chaque module doit exposer trois fonctions de cycle de vie :

JavaScript

// /src/modules/mon-nouveau-module/index.js

// L'objet 'core' est passé en paramètre et donne accès aux APIs du noyau.
export default function(core) {
  return {
    /**
     * Appelé lorsque le module est chargé pour la première fois.
     * Idéal pour initialiser l'état, charger les données, etc.
     */
    mount() {
      console.log('Mon Nouveau Module est monté !');
      // Affiche la vue principale du module
      core.ui.setView(import('./components/MainView.vue'));
    },

    /**
     * Appelé lorsque l'utilisateur quitte le module.
     * Idéal pour nettoyer les écouteurs d'événements ou sauvegarder l'état.
     */
    unmount() {
      console.log('Mon Nouveau Module est démonté.');
    },

    /**
     * Appelé lorsque des données sont envoyées à ce module depuis un autre.
     */
    onMessage(payload) {
      console.log('Message reçu :', payload);
    }
  };
}
4. Soumettre votre Module
Une fois que votre module est fonctionnel :

Créez une branche pour votre nouvelle fonctionnalité.

Assurez-vous que le code respecte les [[Standards de Codage et Bonnes Pratiques]].

Soumettez une Pull Request en expliquant ce que fait votre module.

Merci de vouloir améliorer Atomic-Hydra !