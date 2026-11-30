# Ressources à fournir — suivi de la refonte Z03

Ce document est la **liste de travail des captures d'écran, images, fichiers téléchargeables et autres ressources** nécessaires aux rencontres du cours.

Il sert à éviter qu'une page étudiante demande soudainement « utilisez le fichier fourni par l'enseignant » alors que ce fichier n'a pas encore été préparé.

## Règle de travail

Lorsqu'une page de cours, un exercice ou un Projet Web a besoin d'une nouvelle ressource qui n'existe pas encore dans le dépôt :

1. ajouter immédiatement la ressource dans ce document;
2. lui donner un **nom de fichier prévu** et un **emplacement prévu**;
3. décrire précisément ce que la ressource doit montrer ou contenir;
4. ne pas créer de lien étudiant vers le fichier tant qu'il n'existe pas réellement;
5. une fois le fichier fourni, l'intégrer au dépôt puis passer son état à `Prêt`.

Ne jamais laisser une dépendance implicite du type « image fournie en classe » sans entrée correspondante dans cette liste.

## Convention pour les téléchargements étudiants

| Ressource | Emplacement | Contenu | État |
|---|---|---|---|
| `rencontre8-classes-attributs.zip` | `web/static/files/rencontre8/` | Labo 14 dérivé : exercice 1 réduit aux classes et attributs; exercice 2 conservé | Prêt |
| `rencontre9-conditions-dom.zip` | `web/static/files/rencontre9/` | Deux tâches DOM avec `if/else` issues du labo 14 | Prêt |
| `rencontre12.zip` | `web/static/files/` | Deux exercices essentiels R12, tableaux et parcours `while`, sans réponses | Prêt |
| `rencontre12-corrige.zip` | `web/static/files/` | Corrigé distinct des deux exercices essentiels R12 | Prêt |
| `rencontre12-pour-aller-plus-loin.zip` | `web/static/files/` | Quatre activités facultatives R12 : deux compléments et anciens exercices Amis/Cochons | Prêt |
| `rencontre12-pour-aller-plus-loin-corrige.zip` | `web/static/files/` | Solutions distinctes des quatre activités facultatives R12 | Prêt |
| `rencontre11.zip` | `web/static/files/` | R11, boucle `while` : ex. 1–2 essentiels, ex. 3 défi facultatif; dossiers `exercice01`–`exercice03` sans corrigés | Prêt |
| `rencontre11-corrige.zip` | `web/static/files/` | Corrigé distinct des trois exercices R11; exercices 4 et `do...while` conservés dans les sources historiques, non distribués | Prêt |

Lorsqu'un fichier doit être téléchargé par l'étudiant, la page doit le signaler de façon très visible avec un encadré portant le libellé **📥 Fichier à télécharger**.

Le bloc doit contenir au minimum :

- un lien direct vers le fichier;
- le nom exact du fichier à obtenir;
- une courte indication sur l'endroit où le placer lorsque cela est important pour l'exercice.

Modèle à utiliser dans les pages Docusaurus :

```md
:::info 📥 Fichier à télécharger
**[Télécharger `nom-du-fichier.png`](pathname:///files/rencontreN/nom-du-fichier.png)**

Enregistrez le fichier à l'endroit indiqué dans l'exercice.
:::
```

Ne pas afficher cet encadré tant que le fichier n'existe pas réellement dans `web/static/files/`.

### Format des nouvelles images

Pour les **nouvelles images préparées spécialement pour les exercices**, utiliser **PNG par défaut** (`.png`), sauf lorsqu'un autre format a une raison pédagogique ou technique claire.

Les ressources existantes n'ont pas besoin d'être converties simplement pour uniformiser leur extension. L'image `chat.jpg` de la rencontre 2 reste donc en JPEG.

## Convention de dossiers

Les ressources sont regroupées par rencontre.

### Images affichées dans la documentation

```text
web/static/img/
├── rencontre1/
├── rencontre2/
├── rencontre3/
└── ...
```

Utiliser ces dossiers pour :

- captures d'écran;
- schémas;
- illustrations;
- images utilisées directement dans les pages Docusaurus.

### Fichiers que l'étudiant doit télécharger ou manipuler

```text
web/static/files/
├── rencontre1/
├── rencontre2/
├── rencontre3/
└── ...
```

Utiliser ces dossiers pour :

- images de départ à télécharger;
- archives ZIP;
- fichiers HTML/CSS/JS à corriger;
- documents ou projets de départ.

Les dossiers n'ont pas besoin d'être créés tant qu'ils ne contiennent aucune ressource réelle.

## États utilisés

- **À décider** : il faut d'abord confirmer si la ressource ou l'activité est encore pertinente.
- **À produire** : la ressource est définie, mais elle doit être créée ou capturée.
- **À fournir** : la ressource doit être fournie par l'enseignant.
- **À intégrer** : le fichier existe, mais il n'est pas encore placé ou référencé dans le site.
- **Provisoire intégré** : une ressource existante est déjà utilisée dans le cours, mais pourra être remplacée plus tard par une version plus récente sans changer la structure de la page.
- **Prêt** : le fichier est dans le dépôt et la page qui l'utilise est prête.
- **Non retenu** : la ressource a été examinée et ne sera pas utilisée.

# Rencontre 1 — Environnement et HTML

## Sources déjà disponibles

| Source | Utilité | État / décision |
|---|---|---|
| Ancien PowerPoint **Environnement de travail** (12 diapositives) | Arborescence, création de dossiers, extensions, affichage des extensions, compression/décompression ZIP | **Source reçue et auditée**. Six captures Windows/7-Zip sont maintenant intégrées provisoirement au préambule; elles pourront être remplacées plus tard en conservant leurs noms stables. |
| `web/docs/01-cours/01-rencontre1.1.md` — ancien **Cours 1 - Atelier** | Connexion aux postes, 2FA, Teams, stockage infonuagique, ancien autodiagnostic | **Source historique conservée et auditée**. Compte/2FA ont leur page, Teams/Mio sont dans Fonctionnement, OneDrive remplace Google Drive et l'autodiagnostic n'est pas retenu dans la nouvelle formule. |
| `web/static/img/atelier/VSCODE/` — quatre captures VS Code | Ouverture d'un dossier depuis Windows, démarrage de VS Code et résultat après ouverture du projet | **Réutilisées** dans le préambule. Les fichiers originaux sont conservés et des copies aux noms stables sont placées dans `web/static/img/rencontre1/`. |
| `web/static/img/atelier/leaEtudiant.png` | Ancienne capture associée à l'atelier | **À décider**. Ne pas l'utiliser automatiquement tant que son rôle dans la nouvelle rencontre n'est pas confirmé. |

## Captures de la rencontre 1

| Ressource | Emplacement | Utilisation | État |
|---|---|---|---|
| Repérer Ce PC et les disques | `web/static/img/rencontre1/windows-ce-pc-disques.png` | Montrer le point de départ de l'arborescence et les supports disponibles. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Créer un dossier dans Windows | `web/static/img/rencontre1/windows-creer-dossier.png` | Montrer le clic droit puis **Nouveau → Dossier** dans l'Explorateur. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Afficher les extensions dans Windows | `web/static/img/rencontre1/windows-afficher-extensions.png` | Montrer l'option **Extensions de noms de fichiers** dans l'Explorateur Windows. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Compresser des fichiers dans un ZIP | `web/static/img/rencontre1/windows-compresser-zip.png` | Montrer la sélection et la commande de compression avec 7-Zip. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Extraire une archive ZIP | `web/static/img/rencontre1/windows-extraire-zip.png` | Montrer clairement une commande d'extraction de l'archive. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Ne pas travailler dans le ZIP | `web/static/img/rencontre1/windows-ne-pas-travailler-dans-zip.png` | Renforcer visuellement l'avertissement d'extraire l'archive avant de modifier ses fichiers. | **Provisoire intégré** — extrait du PowerPoint historique; remplacement moderne facultatif en conservant ce nom. |
| Clic droit sur le dossier du projet | `web/static/img/rencontre1/vscode-clic-droit-dossier.png` | Montrer l'ouverture du dossier avec VS Code directement depuis l'Explorateur Windows. | **Provisoire intégré** — repris de `web/static/img/atelier/VSCODE/VsCode-right-click-open.png`; remplacement moderne facultatif. |
| Clic droit depuis l'intérieur du dossier | `web/static/img/rencontre1/vscode-clic-droit-dans-dossier.png` | Montrer une deuxième façon de lancer VS Code lorsque le dossier est déjà ouvert dans Windows. | **Provisoire intégré** — repris de `web/static/img/atelier/VSCODE/VsCode-inside-folder-right-click-open.png`; remplacement moderne facultatif. |
| Démarrage de VS Code | `web/static/img/rencontre1/vscode-demarrage.png` | Montrer la fenêtre de VS Code au démarrage avant l'ouverture du projet. | **Provisoire intégré** — repris de `web/static/img/atelier/VSCODE/vsCode-opened.png`; remplacement moderne facultatif. |
| Dossier ouvert dans VS Code | `web/static/img/rencontre1/vscode-dossier-ouvert.png` | Montrer le projet après son ouverture et aider à repérer l'Explorateur de VS Code. | **Provisoire intégré** — repris de `web/static/img/atelier/VSCODE/vsCode-opened2.png`; remplacement moderne facultatif. |

Les quatre captures VS Code sont maintenant **suffisantes pour enseigner la procédure**. Une future mise à jour visuelle peut simplement remplacer les fichiers de `web/static/img/rencontre1/` en conservant les mêmes noms.

## Décisions de l'ancien atelier

| Élément de l'ancien atelier | Décision | État |
|---|---|---|
| Teams | Les règles de communication doivent-elles être reprises depuis l'ancien Atelier? | **Décidé** — Teams et Mio sont déjà traités dans `web/docs/fonctionnement-du-cours.md`; aucune nouvelle page Atelier. |
| Test autodiagnostic informatique | Ne pas réintroduire le formulaire dans la nouvelle formule du cours. | **Non retenu** — l'activité reste uniquement dans la source historique de l'ancien Atelier. |
| Liens compte réseau / double authentification | Où les étudiants doivent-ils les retrouver? | **Décidé** — liens publiés dans `web/docs/acces-poste-compte-reseau.md`, sous **Bien débuter**. |
| Google Drive | Faut-il restaurer l'ancien contenu de l'Atelier? | **Non retenu** — OneDrive est le stockage de référence dans le préambule actuel. |
| Formation d'équipes de 2 | Faut-il reprendre l'activité historique? | **Non retenu pour cette passe**. |

# Rencontre 2 — HTML, fichiers et navigation

## Fichiers à fournir

| Ressource | Emplacement prévu | Utilisation | État |
|---|---|---|---|
| Image de chat pour l'exercice guidé | `web/static/files/rencontre2/chat.jpg` | Fichier à télécharger pour pratiquer `images/chat.jpg` et `../images/chat.jpg`, sans perdre du temps à chercher une image pendant le cours. | **Prêt** — fichier présent sur `main` et lien direct ajouté à l'exercice guidé. |

### Contraintes pour `chat.jpg`

- fichier léger et simple à reconnaître;
- format JPEG réel;
- nom final exactement `chat.jpg`;
- image dont l'utilisation dans le cours est permise;
- dimensions raisonnables pour éviter un téléchargement inutilement lourd.

L'exercice guidé de la rencontre 2 contient maintenant un encadré **📥 Fichier à télécharger** avec un lien direct vers `chat.jpg` et l'instruction de le placer dans le dossier `images`.

# Rencontre 6 — Variables et affectation

## Fichiers à fournir

| Ressource | Emplacement prévu | Utilisation | État |
|---|---|---|---|
| Version Word du laboratoire sur les variables | `web/static/files/rencontre6/laboratoire-rencontre6-variables.docx` | Permet de télécharger une version Word des 15 activités du laboratoire R6, alignée avec la page étudiante. | **Prêt** — document généré à partir du laboratoire actuel et lien direct ajouté à la page. |

# Rencontres suivantes

## TP2 — Roche-Papier-Ciseaux (R7 à R10)

| Ressource | Emplacement prévu | Contenu attendu | État |
| --- | --- | --- | --- |
| `tp2-roche-papier-ciseaux-etudiants.zip` | `web/static/files/travaux-pratiques/` | Paquet officiel déposé par l'utilisateur : racine `TP2_Etudiants/`, `index.html`, `js/script.js` à compléter, `js/aide-tests.js` avec les aides R7/R8/R9, CSS, huit images et `ENONCE_TP2.html`. Aucun corrigé enseignant. | **Prêt** — 8 629 669 octets; 13 fichiers inspectés, intégrité ZIP et téléchargement HTTP exact vérifiés; lien portable intégré à la page TP2. |

Page : `web/docs/05-travaux-pratiques/01-tp2.md`, encadré **📥 Fichier à télécharger**. ZIP conservé sans modification; SHA-256 : `915807263279e302afca7d179c117dc8065c8dd0aaf2ca9b40c7c8a877a18b73`. L'ancien `web/static/files/tp2.zip` n'est pas utilisé. Validation et livraison décrites dans `PLAN_INTEGRATION_TP2.md`.

La liste doit être enrichie **au moment où chaque nouvelle rencontre est conçue**, avant de considérer son matériel prêt pour la classe.

Pour toute nouvelle ressource, noter au minimum :

| Rencontre | Page concernée | Ressource | Fichier prévu | Description exacte | État |
|---|---|---|---|---|---|
| — | — | — | — | — | — |


## Examen formatif — Rencontre 14

**État au 29 novembre 2026 : Prêt.** Les deux archives V2 transférées sont intégrées à la branche de la PR #39; les téléchargements distincts sont liés dans la page R14. Intégration à main et publication ultérieures.

| Ressource | Emplacement prévu | Contenu | État |
|---|---|---|---|
| `examen-formatif-z03.zip` | `web/static/files/rencontre14/` | Archive étudiante de l'examen formatif final validé, sans solutions; accueil et navigation entre les modules | **Prêt** |
| `examen-formatif-z03-corrige.zip` | `web/static/files/rencontre14/` | Corrigé destiné à l'autocorrection, conservé dans un ZIP distinct du matériel de départ | **Prêt** |

Page : `web/docs/01-cours/14-rencontre14.md`. Deux encadrés `📥 Fichier à télécharger` utilisent les liens `pathname:///files/rencontre14/...`. Le corrigé est à consulter après réalisation, dans un dossier séparé.

Contenus vérifiés octet pour octet et CRC ZIP valides : 22 entrées étudiantes, 23 entrées corrigées. SHA-256 séquentiels des arbres transférés (chemin, NUL, contenu, NUL) :

- Étudiant : `9e0ff0bdf0e5f0aae3f2da88d917dc37204e99b70534ec040f241422c095cef7`.
- Corrigé : `9da9ae566bfec49171b497b559f66479a7cf572381f6c99c8d1ccb4aa7aa3fd1`.

Point connu du paquet conservé à l’identique : le `LISEZ-MOI.txt` du corrigé reprend celui du matériel étudiant et annonce à tort « aucune solution dans cette archive »; `GUIDE_AUTOCORRECTION.md` décrit bien le corrigé V2.