---
title: "Ce qui ne doit **jamais** partir sur GitHub"
sub_title: "S10 · Arc 3 · CCP 3 — .gitignore et audit d'historique"
author: Ada Tech School
---

# Amorce

## Toyota, 2017 → 2022

Une entreprise sous-traitante développe le site de **T-Connect**, l'application connectée de Toyota.

<!-- pause -->

- Décembre 2017 : une partie du code source du site est poussée sur un repo GitHub **public**
- Dans ce code : une **clé d'accès** au serveur qui stocke les données des client·es
- Septembre 2022 : quelqu'un s'en rend compte. Le repo est passé en privé, la clé est changée deux jours plus tard
- Bilan : les adresses e-mail et numéros client de **296 019 personnes** accessibles à qui trouvait la clé, pendant **presque 5 ans**

## Uber, 2016

<!-- pause -->

- Une ingénieure ou un ingénieur d'Uber laisse une **clé d'accès AWS** dans un repo GitHub
- Le repo est **privé**
- Des attaquants entrent dans le compte GitHub, trouvent la clé, et téléchargent les données de **57 millions** d'utilisateurs et chauffeurs
- Uber paie les attaquants 100 000 $ pour se taire et ne révèle la fuite qu'un an plus tard


<!-- end_slide -->

## Qu'est-ce qui aurait empêché ça ?

Pour chacune des deux histoires :

- À quel moment l'erreur a-t-elle eu lieu ?
- Qu'est-ce qui aurait pu l'empêcher **avant** ?
- Qu'est-ce qui aurait pu la détecter **après** ?
- Qu'est-ce qui aurait pu en limiter les **dégâts** ?

<!-- end_slide -->

## Plusieurs couches de protection

<!-- incremental_lists: true -->

- **Empêcher l'écriture** : le secret n'entre jamais dans un commit (`.gitignore`, secrets hors du code)
- **Bloquer l'envoi** : un outil scanne avant le push (hook local, *push protection* de GitHub)
- **Relire à deux** : la revue de code d'une pull request repère un secret ou un fichier qui n'a rien à faire là avant qu'il n'arrive sur la branche principale (attention : une fois la branche poussée, il est déjà sur GitHub)
- **Détecter** : auditer régulièrement le repo et son historique
- **Limiter les dégâts** : changer les clés régulièrement (*rotation*), donner à chaque clé le minimum de droits
- **S'organiser** : une règle d'équipe claire sur où vivent les secrets et quoi faire en cas de fuite
<!-- incremental_lists: false -->

<!-- pause -->

Le `.gitignore` n'est **pas suffisant**. Mais sans lui, tout le reste rattrape des erreurs qu'on aurait pu éviter.

<!-- end_slide -->

# Apport

## Les 5 familles de fichiers à ignorer

<!-- incremental_lists: true -->

- **Dépendances** — `node_modules/` : se réinstalle avec `npm install`, pèse lourd, contient du code compilé pour *ton* système
- **Secrets** — `.env`, `.env.production`, `.env.local` : mots de passe, clés API, `JWT_SECRET`
- **Build et artéfacts** — `dist/`, `build/`, `coverage/` : se régénèrent à partir du code source
- **OS et éditeurs** — `.DS_Store`, `Thumbs.db`, `.vscode/`, `*.log` : propres à ta machine, sans intérêt pour l'équipe
- **Uploads et données** — `uploads/`, `*.sqlite` : les fichiers et données des utilisatrices, pas le code

<!-- incremental_lists: false -->

<!-- pause -->

### Ce qu'on commite, à l'inverse

Le code source, `package.json` **et** `package-lock.json`, `.env.example`, les schémas et migrations.

<!-- end_slide -->

## Le piège : le .gitignore n'agit que sur l'avenir

Le `.gitignore` dit à Git : *« ne commence pas à suivre ces fichiers »*.

<!-- pause -->

Un fichier **déjà suivi** reste suivi, même si on l'ajoute au `.gitignore` après coup.

<!-- pause -->

```bash
# Arrêter de suivre un fichier sans le supprimer de ton disque
git rm --cached .env
git rm -r --cached node_modules
```

<!-- pause -->

`git rm` sans `--cached` supprime **aussi** le fichier de ton disque.

<!-- end_slide -->

## Démo : « oups, j'ai commité mon .env »

```bash
# Sur Lovelace Factory
echo "JWT_SECRET=super-secret-lovelace" > .env
git add .
git commit -m "feat: ajoute la config"

# On s'en rend compte...
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit -m "fix: retire le .env"
```

<!-- pause -->

Le fichier n'est plus dans le dernier commit. Problème réglé ?

<!-- end_slide -->

## L'historique n'oublie rien

```bash
git log --oneline
# 3c1f2a9 fix: retire le .env
# 8e4d7b1 feat: ajoute la config

git show 8e4d7b1:.env
# JWT_SECRET=super-secret-lovelace
```

<!-- pause -->

- Chaque commit est une **photo complète** du projet à ce moment-là
- Supprimer le fichier crée une nouvelle photo, sans effacer les anciennes
- Toute personne qui a cloné, forké ou simplement accès au repo peut relire le secret

<!-- pause -->

**Un secret qui est entré dans l'historique est un secret compromis.**

<!-- end_slide -->

## Un secret a fuité : la procédure

<!-- incremental_lists: true -->

1. **Le considérer comme compromis** — même si le repo est privé, même si « personne n'a dû le voir »
2. **Le révoquer** — désactiver la clé chez le fournisseur, changer le mot de passe de la base
3. **En générer un nouveau** — et le mettre uniquement dans `.env` (local) ou dans la config de l'hébergeur
4. **Commiter la correction** — `.gitignore` à jour, `.env.example` à jour, jamais la nouvelle valeur
5. **Vérifier les accès** — les logs du service montrent-ils une utilisation suspecte ?

<!-- incremental_lists: false -->

<!-- pause -->

### Et réécrire l'historique ?

Des outils existent (**BFG Repo-Cleaner**, **git filter-repo**). Ils sont **destructifs** : toute l'équipe doit re-cloner, et les copies déjà faites gardent le secret. Ils ne remplacent jamais la révocation. **On ne le fait pas aujourd'hui.**

<!-- end_slide -->

## Et GitHub, il ne me protège pas ?

En partie. Depuis 2024, GitHub active par défaut la **push protection** sur les repos publics : un push contenant un secret reconnu est bloqué.

<!-- pause -->

Mais :

- elle ne reconnaît que les formats de secrets **connus** (clés AWS, tokens GitHub, Stripe…)
- un `JWT_SECRET=lovelace2025` ou un mot de passe Postgres maison passent sans alerte
- elle peut être contournée en un clic

<!-- pause -->

C'est un filet de sécurité, pas une stratégie.

<!-- end_slide -->

## Les commandes d'audit

```bash
# Un fichier .env est-il déjà passé dans l'historique ?
git log --all --full-history -- '*.env*'

# Les dépendances sont-elles suivies par erreur ?
git ls-files | grep node_modules
```

<!-- pause -->

Attention au motif de la première commande : avec `'*.env'` (sans la deuxième étoile), Git ne trouve **pas** `.env.production` ni `.env.local`.

<!-- end_slide -->

# Pratique

## Auditer ton propre repo (individuel)

Sur ton repo Lovelace Factory :

1. **Construis ou améliore ton `.gitignore`** — génère une base sur <https://www.toptal.com/developers/gitignore> (ex-gitignore.io) pour ta stack (`node`, ton OS, ton éditeur), puis ajoute ce qui est propre à ton projet (`.env*`, `uploads/`…). Garde `.env.example` suivi avec la ligne `!.env.example`.
2. **Audite l'historique** — un secret a-t-il déjà été commité ? Des fichiers sont-ils suivis alors qu'ils ne devraient pas l'être ?
3. **Documente** ce que tu as trouvé dans un fichier `AUDIT.md` à la racine du repo.

### Commandes

```bash
git log --all --full-history -- '*.env*'
git ls-files | grep node_modules
```

### Format de `AUDIT.md`

- Ce que j'ai ajouté au `.gitignore`, et pourquoi
- Fichiers suivis qui ne devraient pas l'être (et ce que j'en ai fait)
- Secrets trouvés dans l'historique : lesquels, dans quel commit — **sans recopier leur valeur**
- Ce que je dois faire pour chaque secret trouvé (révoquer ? régénérer ?)

### Règles

- **Ne réécris pas l'historique Git** (pas de BFG, pas de `filter-repo`, pas de `push --force`)
- Si tu trouves un secret : note-le dans `AUDIT.md` sans sa valeur, puis régénère-le

<!-- end_slide -->

## Revue croisée (en binôme)

Clone le repo de ta binôme et audite-le comme si tu le découvrais.

1. Son `.gitignore` couvre-t-il les 5 familles : dépendances, secrets, build, OS/éditeurs, uploads ?
2. Des fichiers sont-ils suivis alors qu'ils ne devraient pas l'être (`node_modules`, `.env`…) ?
3. Un fichier `.env` est-il passé dans l'historique ?
4. Son `AUDIT.md` a-t-il raté quelque chose ?
5. Quelles sont tes **3 propositions d'amélioration**, de la plus urgente à la moins urgente ?

### Commandes

```bash
git log --all --full-history -- '*.env*'
git ls-files | grep node_modules
```

### Règles

- Tu trouves un secret ? **Tu le dis à ta binôme en message privé**, jamais sur un canal public
- Tu ne recopies jamais la valeur d'un secret dans ton retour : seulement le fichier et le commit
- Tu ne modifies pas son repo : tu proposes, elle décide

<!-- end_slide -->

## Restitution

Pour 3 binômes :

- Qu'as-tu trouvé chez ta binôme qu'elle n'avait pas vu ?
- Quelle commande t'a été la plus utile ?
- Quelle est ta proposition d'amélioration la plus urgente ?

Aucune valeur de secret à l'écran : on parle du fichier et du commit, pas du contenu.

<!-- end_slide -->

# Correction collective

## Cas 1 — un `.env.production` dans l'historique

Dans le repo d'un projet, on trouve un commit vieux de trois semaines qui ajoute `.env.production`, avec l'URL de la base de production et le `JWT_SECRET` de prod. Il a été supprimé deux commits plus tard.

- Quelle est la conséquence ?
- Quelle est l'action immédiate ?
- Quelle est l'action à long terme ?

<!-- pause -->

**Conséquence** — Toute personne ayant accès au repo peut se connecter à la base de prod et, avec le `JWT_SECRET`, fabriquer un token valide pour se faire passer pour n'importe quelle utilisatrice. La suppression deux commits plus tard ne change rien. Et l'audit avec `'*.env'` ne l'aurait pas trouvé : il faut `'*.env*'`.

<!-- pause -->

**Action immédiate** — Changer le mot de passe de la base, générer un nouveau `JWT_SECRET` (toutes les sessions seront déconnectées : c'est voulu), vérifier les logs d'accès, ajouter `.env*` et `!.env.example` au `.gitignore`.

<!-- pause -->

**Long terme** — Les secrets de prod ne vivent pas sur les ordinateurs de l'équipe mais dans la configuration de l'hébergeur ou un gestionnaire de secrets. Un scan avant commit (hook) attrape les erreurs suivantes.

<!-- end_slide -->

## Cas 2 — `node_modules` commité, un repo de 80 Mo

Un repo met plusieurs minutes à cloner. `git ls-files | grep node_modules` renvoie des milliers de lignes. Le dépôt pèse 80 Mo.

- Quelle est la conséquence ?
- Quelle est l'action immédiate ?
- Quelle est l'action à long terme ?

<!-- pause -->

**Conséquence** — Clones lents, pull requests illisibles (des milliers de fichiers modifiés à chaque mise à jour d'une dépendance), et des paquets compilés pour le système d'une autre personne qui peuvent planter sur le tien. Ce n'est pas une faille de sécurité, mais le projet devient pénible à livrer.

<!-- pause -->

**Action immédiate** — `git rm -r --cached node_modules`, ajouter `node_modules/` au `.gitignore`, commiter. Vérifier que `package-lock.json`, lui, est bien suivi : c'est lui qui garantit les mêmes versions pour tout le monde.

<!-- pause -->

**Long terme** — Le repo restera lourd : les 80 Mo sont dans l'historique. Seule une réécriture les retirerait, et c'est une décision d'équipe, pas un réflexe. Pour un projet de formation, on peut vivre avec.

<!-- end_slide -->

## Cas 3 — le dossier `uploads/` versionné

Sur Lovelace Factory, les utilisatrices peuvent joindre des fichiers à leurs tâches. Le dossier `uploads/` est suivi par Git : on y trouve des photos de profil et des PDF ajoutés pendant les tests… et lors de la démo avec de vraies utilisatrices.

- Quelle est la conséquence ?
- Quelle est l'action immédiate ?
- Quelle est l'action à long terme ?

<!-- pause -->

**Conséquence** — Des données personnelles d'utilisatrices sont lisibles par toute personne qui a accès au code : c'est une question de RGPD, pas seulement de propreté. Le repo grossit à chaque upload, et les fichiers de l'une écrasent ceux de l'autre.

<!-- pause -->

**Action immédiate** — `git rm -r --cached uploads`, puis dans le `.gitignore` : `uploads/*` et `!uploads/.gitkeep` (pour garder le dossier vide). Prévenir les personnes concernées si de vraies données ont été exposées.

<!-- pause -->

**Long terme** — Les fichiers des utilisatrices vont dans un stockage dédié, hors du code (stockage objet type S3). Les fichiers de test utiles à l'équipe vont dans un dossier volontairement versionné, comme `seeds/`.

<!-- end_slide -->

# Clôture

## À retenir

<!-- incremental_lists: true -->

- Le `.gitignore` **protège à l'écriture** : il empêche les fichiers d'entrer
- L'audit **protège à la lecture** : il trouve ce qui est déjà entré
- Le `.gitignore` n'agit pas sur les fichiers déjà suivis : `git rm --cached`
- Supprimer un fichier ne l'efface pas de l'historique
- **Un secret dans l'historique = un secret compromis** → on révoque, on régénère

<!-- incremental_lists: false -->

<!-- pause -->

### Cet après-midi

Le **README d'installation** : la partie la plus visible d'un projet livrable. Un `.env.example` propre et un `.gitignore` solide, c'est déjà la moitié du travail.
