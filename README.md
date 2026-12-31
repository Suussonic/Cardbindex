<p align="center">
  <img src="./ASSET/CARDBINDEX%20V4.png" alt="Logo CardBinDex" width="200">
</p>

# CardBinDex

> 🎓 **Projet réalisé dans le cadre d'un TP de cours.**

CardBinDex est une application web de gestion de collection de cartes Pokémon (TCG). Elle permet de parcourir les extensions, de rechercher des cartes et de composer son propre classeur virtuel. Une extension de navigateur permet aussi de rechercher des cartes rapidement.

## Fonctionnalités

### Côté utilisateur
- **Inscription / connexion** avec mots de passe hachés (bcrypt), contrôle de la robustesse du mot de passe et **captcha** à base de questions.
- **Collection** : navigation par extension (XY, Soleil et Lune, Épée et Bouclier, Écarlate et Violet, Platine, Diamant et Perle, etc.) avec les images des cartes récupérées via l'API [Pokémon TCG](https://pokemontcg.io/).
- **Recherche de cartes** par nom de Pokémon.
- **Classeur personnel** : ajout de cartes depuis la collection ou la recherche, et suppression de cartes.
- **Gestion du compte** et paramètres, avec **thème clair / sombre**.
- **Newsletter** envoyée par e-mail (PHPMailer).
- **Easter egg** : Konami Code 🎮.
- Page d'erreur 404 personnalisée.

### Côté administrateur
- Liste des utilisateurs.
- Gestion des questions du captcha.
- Journal d'activité (logs) avec **graphiques** (connexions, modifications).
- **Export PDF** de la liste des utilisateurs (FPDF).

### Extension de navigateur
Le dossier [EXTENSION](./EXTENSION) contient une extension Chrome (Manifest V3) pour rechercher des cartes Pokémon depuis la barre du navigateur (archive prête à l'emploi : `EXTENSION.zip`).

## Technologies

- **Back-end** : PHP, PDO, MySQL
- **Front-end** : HTML, CSS, JavaScript, jQuery, Lodash, Bootstrap 5
- **API externe** : [Pokémon TCG API](https://pokemontcg.io/)
- **Bibliothèques** : [PHPMailer](https://github.com/PHPMailer/PHPMailer), [FPDF](http://www.fpdf.org/)

## Structure du projet

```
Cardbindex/
├── index.php        # Page d'accueil
├── 404.html         # Page d'erreur personnalisée
├── PHP/             # Pages et logique côté serveur (connexion, compte, classeur, newsletter...)
├── BACK/            # Espace d'administration (utilisateurs, captcha, logs, PDF)
├── collection/      # Pages et scripts des extensions de cartes
├── recherche/       # Recherche de cartes par nom
├── JS/  CSS/        # Scripts et feuilles de style communs
├── ASSET/           # Images, polices et sons
├── EXTENSION/       # Extension de navigateur
├── fpdf186/         # Bibliothèque FPDF
└── phpmailer/       # Bibliothèque PHPMailer
```

## Installation

### Prérequis
- Un serveur web avec PHP 7.4+ (Apache recommandé pour le `.htaccess`), par exemple XAMPP ou WAMP
- MySQL / MariaDB
- Une connexion Internet (API Pokémon TCG et CDN Bootstrap)

### Étapes
1. Cloner le dépôt dans le dossier du serveur web :
   ```bash
   git clone https://github.com/Suussonic/Cardbindex.git
   ```
2. Créer une base de données MySQL nommée `promo4` avec les tables utilisées par l'application : `users`, `classeur`, `captcha`, `captcha_questions` et la table de logs.
3. Configurer la connexion dans [PHP/db.php](./PHP/db.php) et [BACK/db.php](./BACK/db.php) (hôte, base, utilisateur, mot de passe).
4. Configurer le compte SMTP dans [PHP/newsletter.php](./PHP/newsletter.php) pour l'envoi d'e-mails.
5. Ouvrir `http://localhost/Cardbindex/` dans le navigateur.

### Installer l'extension (Chrome)
1. Ouvrir `chrome://extensions` et activer le **mode développeur**.
2. Cliquer sur **Charger l'extension non empaquetée** et sélectionner le dossier `EXTENSION`.

## ⚠️ Avertissement

Ce projet est un **TP de cours** : il peut contenir des imperfections (sécurité, gestion d'erreurs, etc.). Les identifiants présents dans le code doivent être remplacés par les vôtres et ne doivent jamais être réutilisés tels quels.

CardBinDex est un projet non officiel, sans lien avec Nintendo, Creatures Inc. ou The Pokémon Company. Pokémon et les noms de personnages associés sont des marques déposées de leurs propriétaires respectifs.

## Licence

Ce projet est distribué sous licence [MIT](./LICENSE). Les bibliothèques tierces incluses (PHPMailer, FPDF) conservent leurs licences respectives.

## Auteurs

- [Suussonic](https://github.com/Suussonic)
- [ngerault](https://github.com/ngerault)
- [Tmelchio](https://github.com/Tmelchio)