---
title: "Maintenir les **dépendances**"
sub_title: S12 · Arc 3 · CCP 3 — Sécuriser l'application
author: Ada Tech School
---

# Amorce

## Combien de paquets dans Lovelace Factory ?

Dans le `package.json` : combien de dépendances **déclarées** ?

```bash
# dans le dossier du back
cat package.json
```

<!-- pause -->

Et combien de paquets **installés** dans `node_modules` ?

```bash
npm ls --all
npm ls --all --parseable | tail -n +2 | wc -l   # le compte
```

<!-- pause -->

### Question

Qui a écrit tout ce code, et qui le vérifie ?

<!-- end_slide -->

# Apport

## Les dépendances, une surface d'attaque

Chaque paquet installé, même indirect, est du code qui s'exécute **avec les mêmes droits que ton application**.

<!-- pause -->

### event-stream, 2018

<!-- incremental_lists: true -->

- `event-stream` : paquet très utilisé, maintenu par une seule personne, bénévole
- Une personne inconnue propose son aide, fait quelques commits utiles… et obtient les droits de publication sur npm
- Septembre 2018 : la version `3.3.6` ajoute une nouvelle dépendance, `flatmap-stream`
- Cette dépendance contient du code chiffré qui vise un seul projet : le portefeuille bitcoin **Copay**
- Découvert fin novembre 2018, plus de deux mois après. npm retire alors les versions malveillantes

<!-- incremental_lists: false -->

<!-- pause -->

### À retenir

`npm audit` ne connaît que les vulnérabilités **déjà découvertes et publiées**. Il n'aurait rien signalé pendant ces deux mois.

<!-- end_slide -->

## Lire `npm audit`

```
jsonwebtoken  <=8.5.1
Severity: high
jsonwebtoken vulnerable to signature validation bypass due to insecure
default algorithm in jwt.verify() - https://github.com/advisories/GHSA-qwph-4952-7xr6
fix available via `npm audit fix --force`
Will install jsonwebtoken@9.0.3, which is a breaking change
node_modules/jsonwebtoken
```

<!-- pause -->

- **Paquet et versions touchées** : `jsonwebtoken <=8.5.1`
- **Criticité** : `low`, `moderate`, `high`, `critical`
- **Identifiant** : `GHSA-…`, un avis de la GitHub Advisory Database. La page de l'avis donne le **CVE** quand il existe
- **Correctif** : disponible ? cassant ?
- **Chemin** : où se trouve le paquet dans `node_modules`

<!-- end_slide -->

## Direct ou transitif ?

Une vulnérabilité est souvent dans un paquet que tu n'as **jamais installé toi-même**.

```
qs  <=6.16.0
Severity: high
qs vulnerable to Prototype Pollution - https://github.com/advisories/GHSA-hrpp-h998-j3pp
fix available via `npm audit fix`
node_modules/qs
```

<!-- pause -->

Pour savoir qui l'a fait entrer :

```bash
npm explain qs
```

```
qs@6.7.0
  qs@"6.7.0" from body-parser@1.19.0
    body-parser@"1.19.0" from express@4.17.1
      express@"^4.17.1" from the root project
```

<!-- end_slide -->

## `npm audit fix`, sans `--force`

```bash
npm audit fix
```

- Met à jour les paquets **dans les intervalles** autorisés par le `package.json`
- Modifie le `package-lock.json`, pas les intervalles du `package.json`
- Ne passe jamais à une nouvelle version majeure

<!-- pause -->

```bash
npm audit fix --force
```

- Peut installer une **version majeure** : `jsonwebtoken` 8 → 9
- Plusieurs changements cassants d'un coup, sans les avoir lus

<!-- pause -->

### Règle

Une version majeure se fait **à la main** : on lit le guide de migration, on met à jour un seul paquet, on lance les tests.

<!-- end_slide -->

## `npm outdated`

```
Package       Current  Wanted  Latest  Location                   Depended by
cors            2.8.5   2.8.6   2.8.6  node_modules/cors          back
express        4.17.1  4.22.3   5.3.0  node_modules/express       back
jsonwebtoken    8.5.1   8.5.1   9.0.3  node_modules/jsonwebtoken  back
lodash        4.17.15  4.18.1  4.18.1  node_modules/lodash        back
```

<!-- pause -->

- **Current** : la version installée
- **Wanted** : la plus haute version autorisée par l'intervalle du `package.json`
- **Latest** : la version publiée avec l'étiquette `latest` sur npm
- **Rouge** : une version plus récente existe dans l'intervalle → `npm update`
- **Jaune** : une version plus récente existe hors de l'intervalle → prudence

<!-- pause -->

Pourquoi `jsonwebtoken` a-t-il **Wanted = Current** ?

<!-- end_slide -->

## Rappel SemVer

```
   9   .   0   .   3
MAJEURE  MINEURE  CORRECTIF
```

- **Correctif** : corrige un bug, rien ne change pour toi
- **Mineure** : ajoute des fonctionnalités, rien ne casse
- **Majeure** : **peut casser** ton code

<!-- pause -->

### Les intervalles du `package.json`

- `"^8.5.1"` : mineures et correctifs → jusqu'à `8.x.x`, jamais `9.0.0`
- `"~8.5.1"` : correctifs seulement → `8.5.x`
- `"8.5.1"` : cette version exacte

<!-- pause -->

SemVer est une **promesse** des mainteneur·euses, pas une garantie : on relance les tests après chaque mise à jour.

<!-- end_slide -->

## `npx depcheck` : les dépendances inutilisées

```bash
npx depcheck
```

```
Unused dependencies
* cors
* lodash
```

<!-- pause -->

- Une dépendance inutile, c'est de la surface d'attaque **gratuite**
- Attention aux faux positifs : un outil appelé seulement dans un script npm ou un fichier de config peut être signalé à tort
- Avant de supprimer : chercher le nom dans le projet, puis tests et CI

<!-- pause -->

`depcheck` n'est plus maintenu depuis juin 2025. Son successeur conseillé est **knip** (`npx knip`), qui trouve aussi les fichiers et exports inutilisés.

<!-- end_slide -->

## Le lockfile et `npm ci`

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### `package.json`

- Des **intervalles** : `"^4.17.1"`
- Seulement les dépendances directes

<!-- column: 1 -->

### `package-lock.json`

- Des **versions exactes**, pour tout l'arbre
- Une **empreinte** (`integrity`) de chaque paquet, vérifiée au téléchargement
- **Se commite**

<!-- reset_layout -->

<!-- pause -->

### En CI : `npm ci` plutôt que `npm install`

- Échoue si `package.json` et `package-lock.json` ne correspondent pas
- N'écrit jamais dans `package.json` ni dans le lockfile
- Supprime `node_modules` et réinstalle tout à partir du lockfile

<!-- pause -->

→ La CI teste **exactement** les versions de ta machine.

<!-- end_slide -->

# Démo

## Lire une entrée et décider

Pour chaque entrée de `npm audit` :

1. Quel paquet, quelle criticité ?
2. Dépendance directe ou transitive ? (`npm explain`)
3. Dev seulement ou aussi en production ? (`npm audit --omit=dev`)
4. Le code vulnérable est-il utilisé par Lovelace Factory ?
5. Le correctif est-il disponible ? Est-il cassant ?

<!-- pause -->

### Trois décisions possibles

- **Corriger** maintenant
- **Risque accepté**, avec une justification écrite
- **À traiter en V2**, avec une raison et une échéance

<!-- end_slide -->

## À toi de décider

<!-- incremental_lists: true -->

- `lodash 4.17.15` · high · prototype pollution · `npm audit fix` passe en `4.18.1`
- **Corriger.** Correctif dans l'intervalle, non cassant : un commit, les tests, c'est fini.
- `express 4.22.3` → `5.3.0` disponible · aucune vulnérabilité signalée sur la 4.22.3
- **À traiter en V2.** Majeure avec changements de routage : un vrai chantier, sans urgence de sécurité.
- `jsonwebtoken 8.5.1` · high · contournement de la vérification de signature · correctif en `9.0.3`, cassant
- **Corriger, dans un commit dédié.** C'est le cœur de l'authentification : on lit le guide de migration 8 → 9 et on teste la connexion.
- Une vulnérabilité `moderate` dans un paquet tiré par `nodemon` (devDependency, seulement sur nos machines) ; le seul correctif impose une nouvelle majeure de `nodemon`
- **Risque accepté.** Absent de la production (`npm audit --omit=dev` ne le montre pas) ; on note la date et on revérifie.

<!-- incremental_lists: false -->

<!-- end_slide -->

# Pratique

## En équipe : audit des dépendances de votre projet

### Étapes

1. Lancer `npm audit`, `npm outdated` et `npx depcheck`
2. Pour chaque entrée, remplir le tableau de décision ci-dessous
3. Appliquer les corrections non cassantes : **une mise à jour par commit**, tests et CI verts avant le commit suivant
4. Bonus : ajouter `npm audit --audit-level=high` comme étape de la CI (elle échoue si une vulnérabilité `high` ou `critical` est trouvée)

### Tableau à remplir

| Paquet | Problème | Criticité | Direct / transitif | Décision | Justification |
|---|---|---|---|---|---|
| | | | | Corriger / Risque accepté / V2 | |

### Règles

- Jamais de `npm audit fix --force`
- Une version majeure = un commit dédié, après lecture du changelog
- Chaque « risque accepté » et chaque « V2 » a une justification écrite
- Gardez le tableau : il servira pour le `SECURITY.md`

<!-- end_slide -->

# Correction collective

## Défendez votre décision

Pour la décision de votre équipe :

1. Quelle entrée, quelle criticité ?
2. Qu'avez-vous décidé ?
3. Quel argument a fait pencher la balance ?
4. Qu'est-ce qui vous ferait changer d'avis ?

<!-- pause -->

### Pour le reste de la promo

Auriez-vous pris la même décision ? Pourquoi ?

<!-- end_slide -->

# Clôture

## On ne met pas tout à jour : on décide et on justifie

<!-- incremental_lists: true -->

- Les dépendances sont du code que tu n'as pas écrit et qui tourne avec tes droits
- `npm audit` lit les vulnérabilités **connues** ; `npm outdated` montre le retard ; `depcheck` ou `knip`, l'inutile
- Dans l'intervalle SemVer : on met à jour. Majeure : on lit, on isole, on teste
- Le lockfile se commite ; la CI installe avec `npm ci`
- Corriger, accepter, reporter : les trois sont légitimes **si c'est écrit et justifié**

<!-- incremental_lists: false -->

<!-- pause -->

### Cet après-midi

Kata, puis rédaction du `SECURITY.md` à partir de votre tableau de décision → livrable de **vendredi**.

<!-- end_slide -->
