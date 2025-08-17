# Installation Détaillée

Cette page fournit des instructions complètes pour installer Atomic-Hydra sur votre système d'exploitation.

### Prérequis

Assurez-vous que votre système d'exploitation est à jour. Aucune autre dépendance n'est requise pour l'installation standard.

---

### Windows

1.  Rendez-vous sur la **[page des Releases](https://github.com/UTILISATEUR/atomic-hydra/releases/latest)**.
2.  Téléchargez le dernier fichier d'installation `.exe` (par exemple, `Atomic-Hydra-Setup-v1.0.0.exe`).
3.  Exécutez le fichier téléchargé et suivez les instructions de l'installeur.
    ---

### macOS

1.  Rendez-vous sur la **[page des Releases](https://github.com/UTILISATEUR/atomic-hydra/releases/latest)**.
2.  Téléchargez le dernier fichier `.dmg` pour votre architecture (Apple Silicon ou Intel).
3.  Ouvrez le fichier `.dmg`. Une fenêtre s'ouvrira.
4.  Faites glisser l'icône **Atomic-Hydra** dans votre dossier **Applications**.
    ---

### Linux

#### Via AppImage (méthode recommandée)

L'AppImage est un format universel qui fonctionne sur la plupart des distributions Linux.

1.  Rendez-vous sur la **[page des Releases](https://github.com/UTILISATEUR/atomic-hydra/releases/latest)**.
2.  Téléchargez le dernier fichier `.AppImage`.
3.  Rendez le fichier exécutable :
    ```bash
    chmod +x Atomic-Hydra-x86_64.AppImage
    ```
4.  Lancez l'application :
    ```bash
    ./Atomic-Hydra-x86_64.AppImage
    ```

#### Via les paquets .deb/.rpm (à venir)

Des paquets natifs pour les distributions basées sur Debian (Ubuntu, Mint) et Red Hat (Fedora, CentOS) sont prévus.