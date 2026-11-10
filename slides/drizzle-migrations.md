---
title: Drizzle ORM & Migrations
sub_title: Des requêtes typées au schema versionné
author: ""
theme:
  name: light
---

C'est quoi un ORM ?
===

**Object-Relational Mapping** : une couche qui fait le pont entre deux mondes.

<!-- pause -->

- **Object** — vos objets et types TypeScript
- **Relational** — vos tables SQL avec leur schema fixe
- **Mapping** — la traduction automatique entre les deux

<!-- pause -->

Concrètement : au lieu d'écrire du SQL en string et de récupérer des `rows` bruts, vous **décrivez vos tables dans le code** et vous **manipulez des objets typés**. L'ORM génère le SQL pour vous.

<!-- end_slide -->

Drizzle : un ORM TypeScript léger
===

Drizzle est un ORM, mais dans la catégorie **légère** :

<!-- incremental_lists: true -->

- La syntaxe reste **très proche du SQL** que vous connaissez
- Pas de magie, pas de modèles abstraits
- Vous gardez le **contrôle** sur les requêtes générées
- Pensé pour TypeScript dès le départ : **tout est typé**

<!-- end_slide -->

SQL vs Drizzle : SELECT
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Driver PG (SQL brut)

```ts
const result = await client.query(
  'SELECT * FROM users WHERE email = $1',
  ['alice@mail.com']
)
const user = result.rows[0] // any
```

<!-- column: 1 -->

### Drizzle

```ts
const user = await db
  .select()
  .from(users)
  .where(
    eq(users.email, 'alice@mail.com')
  )
// user est typé automatiquement
```

<!-- end_slide -->

SQL vs Drizzle : INSERT
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Driver PG (SQL brut)

```ts
const result = await client.query(
  `INSERT INTO users (name, email)
   VALUES ($1, $2)
   RETURNING *`,
  ['Alice', 'alice@mail.com']
)
const newUser = result.rows[0] // any
```

<!-- column: 1 -->

### Drizzle

```ts
const newUser = await db
  .insert(users)
  .values({
    name: 'Alice',
    email: 'alice@mail.com'
  })
  .returning()
// newUser est typé
```

<!-- end_slide -->

Ce qu'on gagne avec un ORM comme Drizzle
===

<!-- incremental_lists: true -->

- **Autocomplétion** sur les noms de tables et colonnes
- **Erreurs de type à la compilation**, pas au runtime
- **Résultats typés** — plus de `rows[0].name as string`
- **Schema versionné** avec le code (Git)
- **Migrations automatisées**

<!-- end_slide -->

<!-- jump_to_middle -->

Le schema
===

<!-- end_slide -->

La notion de schema
===

Un **schema**, c'est la description de la structure d'une base de données :

- Quelles **tables** existent
- Quelles **colonnes** dans chaque table, avec quels **types**
- Quelles **contraintes** (clé primaire, unique, not null…)
- Quelles **relations** entre les tables (clés étrangères)

<!-- pause -->

Ce n'est pas un concept inventé par Drizzle. Quand vous avez écrit `CREATE TABLE`, vous avez défini un schema.

<!-- pause -->

La différence avec un ORM : cette description **vit dans votre code TypeScript** plutôt que dans un fichier SQL ou sur le dashboard Neon.

Avantages : **versionné** avec Git, **typé**, **source de vérité unique**.

<!-- end_slide -->

Un schema Drizzle
===

```ts
// L'équivalent SQL, pour référence :
// CREATE TABLE authors (
//   id SERIAL PRIMARY KEY,
//   name VARCHAR(255) NOT NULL,
//   email VARCHAR(255) UNIQUE
// );
// CREATE TABLE posts (
//   id SERIAL PRIMARY KEY,
//   title VARCHAR(255) NOT NULL,
//   content TEXT,
//   author_id INTEGER REFERENCES authors(id)
// );

export const authors = pgTable('authors', {
  id: serial('id').primaryKey(),
  name: varchar('name', { length: 255 }).notNull(),
  email: varchar('email', { length: 255 }).unique(),
})

export const posts = pgTable('posts', {
  id: serial('id').primaryKey(),
  title: varchar('title', { length: 255 }).notNull(),
  content: text('content'),
  authorId: integer('author_id').references(() => authors.id),
})
```

<!-- end_slide -->

<!-- jump_to_middle -->

Les queries
===

<!-- end_slide -->

Queries de base
===

```ts
// SELECT — tous les posts d'un auteur
const authorPosts = await db
  .select()
  .from(posts)
  .where(eq(posts.authorId, 1))

// INSERT — créer un post
const newPost = await db
  .insert(posts)
  .values({ title: 'Mon premier post', authorId: 1 })
  .returning()

// UPDATE — modifier le titre
await db
  .update(posts)
  .set({ title: 'Titre modifié' })
  .where(eq(posts.id, 1))

// DELETE — supprimer un post
await db
  .delete(posts)
  .where(eq(posts.id, 1))
```

<!-- end_slide -->

Deux API pour les queries
===

Drizzle propose deux façons de récupérer un auteur avec ses posts :

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### API SQL-like

```ts
const result = await db
  .select()
  .from(authors)
  .innerJoin(
    posts,
    eq(posts.authorId, authors.id)
  )
  .where(eq(authors.id, 1))
```

<!-- column: 1 -->

### API Relational queries

```ts
const result = await db.query.authors
  .findFirst({
    where: eq(authors.id, 1),
    with: {
      posts: true
    }
  })
```

<!-- end_slide -->

Deux API — la forme des résultats
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### API SQL-like — résultat **à plat**

```json
[
  {
    "authors": { "id": 1, "name": "Alice" },
    "posts": { "id": 1, "title": "Post A" }
  },
  {
    "authors": { "id": 1, "name": "Alice" },
    "posts": { "id": 2, "title": "Post B" }
  }
]
```

Une ligne par combinaison auteur/post (comme un JOIN SQL classique).

<!-- column: 1 -->

### API Relational — résultat **imbriqué**

```json
{
  "id": 1,
  "name": "Alice",
  "posts": [
    { "id": 1, "title": "Post A" },
    { "id": 2, "title": "Post B" }
  ]
}
```

L'auteur est un objet, ses posts sont dans une liste. Prêt à utiliser.

<!-- end_slide -->

<!-- jump_to_middle -->

Les migrations
===

<!-- end_slide -->

Pourquoi des migrations ?
===

La base de données évolue avec le code — mais ce n'est **pas du code**.

<!-- pause -->

Sans outil dédié :

<!-- incremental_lists: true -->

- Impossible de reproduire exactement le même schéma sur une autre machine
- Pas de trace de *ce qui a changé*, *quand*, *pourquoi*
- Coordination difficile en équipe — "t'as lancé le ALTER TABLE ?"

<!-- incremental_lists: false -->

<!-- pause -->

Les migrations résolvent ça : ce sont des **fichiers versionnés** qui décrivent chaque évolution du schéma, **dans l'ordre**, de manière **reproductible**.

C'est le **Git de votre base de données**.

<!-- end_slide -->

Les migrations UP et DOWN
===

Chaque migration a deux directions :

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### UP — avancer

```sql
ALTER TABLE users
ADD COLUMN avatar_url TEXT;
```

Applique le changement. C'est la direction "normale".

<!-- column: 1 -->

### DOWN — revenir en arrière

```sql
ALTER TABLE users
DROP COLUMN avatar_url;
```

Annule le changement. Revient à l'état d'avant.

<!-- reset_layout -->

<!-- pause -->

**Pourquoi les migrations DOWN sont utiles :**

<!-- incremental_lists: true -->

- **Rollback en prod** — un déploiement casse quelque chose ? On revient à l'état précédent sans panique
- **Développement local** — on peut tester une branche, revenir en arrière, tester une autre approche
- **Revue de code** — lire le DOWN aide à comprendre ce que le UP fait réellement

<!-- end_slide -->

CODE FIRST vs DATABASE FIRST
===

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

**CODE FIRST**

```
schema.ts
    ↓
Base de données
```

Votre TypeScript est la **source de vérité**.

<!-- column: 1 -->

**DATABASE FIRST**

```
Base de données
    ↓
drizzle-kit pull
    ↓
schema.ts
```

La DB existante est la **source de vérité**.

<!-- reset_layout -->

**Database first** : utile pour intégrer Drizzle sur une DB existante.
`drizzle-kit pull` introspecte la DB et génère le schéma TypeScript correspondant.

**On se concentre sur code first pour la suite.**

<!-- end_slide -->

Code first : deux modes
===

```
                    ┌─────────────┐
                    │  schema.ts  │
                    └──────┬──────┘
                           │
               ┌───────────┴───────────┐
               │                       │
               ▼                       ▼
        drizzle-kit push       drizzle-kit generate
               │                       │
               │                       ▼
               │               migrations/*.sql
               │               (dans le repo git)
               │                       │
               │                       ▼
               │               drizzle-kit migrate
               │                       │
               └───────────┬───────────┘
                           │
                           ▼
                    Base de données
```

Deux stratégies, un même résultat : synchroniser le code et la DB.

<!-- end_slide -->

`drizzle-kit push`
===

**Synchronisation directe : pas de fichiers générés.**

```
schema.ts  ──►  introspection DB  ──►  calcul du diff  ──►  ALTER TABLE ...
```

<!-- pause -->

**Trois étapes :**

<!-- incremental_lists: true -->

1. Drizzle lit le schéma actuel de la DB
2. Calcule le diff avec `schema.ts`
3. Applique les changements directement

<!-- incremental_lists: false -->

<!-- pause -->

```bash
npx drizzle-kit push
```

**Avantages** — rapide, zéro friction, idéal pour prototyper et itérer en local.

<!-- end_slide -->

`drizzle-kit generate` + `drizzle-kit migrate`
===

**Les changements passent par des fichiers SQL versionnés.**

```
schema.ts
    │
    ▼
drizzle-kit generate
    │
    ▼
drizzle/
├── 0000_initial.sql
├── 0001_add_email.sql     ◄── committés dans git
└── 0002_add_posts.sql
    │
    ▼
drizzle-kit migrate
    │
    ├── lit les fichiers .sql
    ├── consulte __drizzle_migrations en DB
    └── applique uniquement celles qui manquent
```

<!-- end_slide -->

Pourquoi `generate` + `migrate` en équipe / prod ?
===

**CI/CD non-interactif** — `migrate` applique les fichiers dans l'ordre, sans ambiguïté. `push` peut bloquer s'il attend une confirmation humaine.

<!-- pause -->

**Uniformité entre environnements** — le même fichier SQL est exécuté partout : dev, staging, prod. Ce qui a tourné en dev est exactement ce qui tournera en prod.

<!-- pause -->

**Lisibilité et contrôle** — le SQL est généré dans des fichiers versionnés. On le lit avant de l'appliquer, on peut détecter une erreur (ex: un `DROP TABLE` inattendu), le modifier, ou y ajouter de la logique métier :

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

<!-- end_slide -->

Comment choisir ?
===

```
Prototype,    Équipe, staging,
solo, local    prod, CI/CD
     │              │
     ▼              ▼
   push        generate
  suffit       + migrate
```

Les deux approches peuvent coexister :
- `push` en local pour itérer
- `generate` + `migrate` pour les envs partagés

En pratique, si vous devez générer des migrations, autant les utiliser aussi pour l'environnement local — ça permet d'avoir des environnements cohérents.

<!-- end_slide -->

Récap
===

<!-- incremental_lists: true -->

- Un **ORM** traduit entre vos objets TypeScript et vos tables SQL
- **Drizzle** reste proche du SQL, avec le typage en plus
- Le **schema** dans le code = source de vérité versionnée
- **`push`** pour prototyper vite, **`generate` + `migrate`** pour la prod
- Les **migrations DOWN** permettent de revenir en arrière en cas de problème

<!-- end_slide -->

Pour aller plus loin : setup Drizzle
===

Si vous voulez tester Drizzle sur votre projet (sur une branche !) :

1. Installer les dépendances

```bash
npm install drizzle-orm @neondatabase/serverless
npm install -D drizzle-kit
```

2. Créer `drizzle.config.ts` à la racine

```ts
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  schema: './src/schema.ts',
  out: './drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
})
```

3. Écrire votre schema dans `src/schema.ts`

4. Lancer les commandes

```bash
# Mode push (prototypage rapide)
npx drizzle-kit push

# Mode migrations (recommandé)
npx drizzle-kit generate
npx drizzle-kit migrate
```

Doc complète : <https://orm.drizzle.team/docs/get-started/neon-new>
