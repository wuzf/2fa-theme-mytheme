# Thèmes de la communauté 2FA

**[Essayer les thèmes en ligne](https://2fa-themes.pages.dev/)**

Ce dépôt public rassemble les thèmes de la communauté [2FA](https://github.com/wuzf/2fa). Les auteurs soumettent un paquet complet par pull request (PR). Une fois la PR examinée et fusionnée par l’équipe de maintenance, le thème est directement accessible dans les versions de 2FA qui prennent en charge le catalogue communautaire.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · **[Français](README.md)** · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Les paquets sont conservés dans ce dépôt. Les auteurs peuvent indiquer l’adresse de leur dépôt personnel à titre de référence. Si un auteur supprime ou renomme son dépôt, le rend privé ou cesse de le maintenir, les thèmes déjà intégrés restent ici et les installations existantes ne sont pas affectées.

## Utiliser un thème

Dans 2FA, ouvrez **Paramètres → Apparence et thèmes → Thèmes → Thèmes de la communauté**. Choisissez un thème, consultez son aperçu et appliquez-le. Les thèmes sont disponibles depuis 2FA 2.0.0. Si vous utilisez une version antérieure, mettez-la d’abord à jour. Si le catalogue est temporairement indisponible, téléchargez `themes/<manifest.id>/2fa-theme.zip` et importez le fichier dans **Apparence et thèmes**.

Vous pouvez importer vos thèmes personnels depuis un fichier ou l’URL de votre dépôt sans les publier dans le catalogue.

Pour créer votre propre thème, partez du modèle [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Les formats et les interfaces sont décrits dans les guides du projet principal [Thèmes personnalisés](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) et [Thèmes pour l’ensemble de l’interface et SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md), tous deux en chinois.

## Soumettre et mettre à jour un thème

Le [guide de contribution](../../CONTRIBUTING.md) (en chinois) détaille la procédure. Chaque dossier de thème ne contient que les fichiers de la version actuelle.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Paquet complet du thème, prêt à installer
├── theme.json      Identifiant de licence et URL facultative du dépôt de l’auteur
└── LICENSE         Texte intégral de la licence d’origine
```

Pour mettre à jour un thème, remplacez le ZIP dans le même dossier et régénérez `catalog.json`. N’ajoutez pas de dossiers portant un numéro de version, d’anciens ZIP, de sous-modules ni de pointeurs Git LFS. L’équipe consulte l’historique Git pour examiner les changements. Le catalogue de l’application n’affiche que la version actuelle.

Le nom, l’auteur, la description, la version, l’identifiant du paquet, la taille et l’empreinte SHA-256 inscrits dans `catalog.json` proviennent du ZIP lui-même. L’application télécharge les paquets depuis ce dépôt. Elle ne contacte pas le dépôt de l’auteur indiqué dans les métadonnées et n’exécute pas ses scripts de compilation sur le serveur.

## Vérifier le dépôt

Exécutez les commandes suivantes avec Node.js 22 ou une version ultérieure.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

L’intégration continue lance le workflow de la branche cible via `pull_request_target`. Le validateur et ses dépendances proviennent du commit de base exact de la PR. La branche soumise est extraite uniquement pour ses données. Le validateur compare chaque fichier à l’arborescence de référence de la branche cible. Une PR de thème ordinaire ne peut modifier que `themes/**` et `catalog.json`. Tout ajout, modification ou suppression de workflows, du validateur, de tests, de manifestes de dépendances, de documentation ou d’autres fichiers fait échouer la vérification. Les liens et les dossiers `node_modules` soumis sont également refusés. Le fichier `.gitignore` de la branche soumise ne détermine pas les fichiers à vérifier.

Le validateur contrôle aussi les formats de fichiers, les listes de ressources, les empreintes, la correspondance entre le dossier et l’identifiant du thème, les licences et la cohérence du catalogue. Le workflow dispose uniquement de l’autorisation `contents: read`. Il ne lit aucun secret, n’exécute ni JavaScript ni script d’installation de la branche soumise, n’installe pas les dépendances du dépôt de l’auteur et ne fusionne pas automatiquement les PR. L’équipe vérifie le fonctionnement du thème, son apparence, les droits sur les ressources tierces et son comportement à l’exécution.

Le code des outils de ce dépôt est sous licence [MIT](../../LICENSE). Chaque thème relève de la licence présente dans son dossier et son paquet. Les polices, images et autres ressources tierces conservent leur licence d’origine.
