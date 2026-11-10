---
title: "Découvrir l'**architecture logicielle**"
sub_title: "Semaine 5 · Lundi · Lovelace Factory V1"
---

# Découverte de l'architecture

<!-- end_slide -->

## Deux architectures, deux questions

Quand on parle d'« architecture », de quoi parle-t-on ?

<!-- pause -->

**L'architecture logicielle** décrit comment les briques du système se parlent.

**L'architecture du code** décrit comment on range le code à l'intérieur d'une brique.

<!-- pause -->

Lundi → la première.
Mardi et mercredi → la seconde.

<!-- end_slide -->

## Comment les briques se parlent

```mermaid +render
flowchart TB
    F["🌐 FRONT<br/>navigateur"] -->|"HTTP · on échange du HTML ou du JSON"| B["⚙️ BACK<br/>votre serveur"]
    B -->|SQL| D[("🗄️ BASE DE DONNÉES")]
```

- Le front ne parle **qu'au back**, jamais à la base de données
- Le back est **le seul** à parler à la base de données
- Entre front et back, le contrat s'appelle **l'API** : quelles URL, quelles données, quelles réponses

<!-- end_slide -->

## Deux questions pour décrire une architecture web

**Question 1 — Où se fabrique la page ?**
Sur le serveur, qui envoie du HTML tout prêt ? Ou dans le navigateur, qui demande des données à une API ?

<!-- pause -->

**Question 2 — En combien de morceaux est coupé le back ?**
Un seul programme ? Un programme découpé en modules ? Plusieurs programmes ? Des fonctions à la demande ?

<!-- pause -->

Les deux réponses sont **indépendantes** : on peut combiner n'importe quelle réponse à la question 1 avec n'importe quelle réponse à la question 2.

<!-- end_slide -->

## Question 1 — Où se fabrique la page ?

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

**Le serveur fabrique la page**

```mermaid +render
sequenceDiagram
    participant N as Navigateur
    participant S as Serveur (+ BDD)
    N->>S: je veux /projets
    S-->>N: page HTML complète
```

Une seule application fait tout. Chaque clic recharge une page.

Exemples : Wikipédia, un blog WordPress.

**On y gagne** — une seule application, simple à lancer.
**On le paie** — un seul front possible, rechargement à chaque clic.

**À explorer** — Lobsters : `github.com/lobsters/lobsters`

<!-- column: 1 -->

**Le navigateur fabrique la page**

```mermaid +render
sequenceDiagram
    participant N as Navigateur
    participant S as Serveur (+ BDD)
    N->>S: GET /api/projets
    S-->>N: données en JSON
```

Le front est une application à part, qui construit l'affichage avec du JavaScript.

Exemple : Excalidraw, qui fonctionne presque entièrement dans le navigateur.

**On y gagne** — plusieurs fronts sur la même API.
**On le paie** — deux applications à coordonner.

**À explorer** — Excalidraw : `github.com/excalidraw/excalidraw` · PeerTube : `github.com/Chocobozzz/PeerTube`

<!-- reset_layout -->

<!-- pause -->

**Aucune n'est meilleure.** La première est plus simple à lancer ; la seconde permet de brancher plusieurs fronts (site, appli mobile) sur la même API.

<!-- end_slide -->

## Question 2 — Le monolithe

```mermaid +render
flowchart TB
    subgraph P["Un seul programme côté serveur"]
        direction LR
        R["Règles métier"] ~~~ A["Accès aux données"] ~~~ H["Pages HTML ?"]
    end
    P --> D[("BDD")]
```

Il peut fabriquer les pages lui-même, ou seulement répondre en JSON à un front séparé : c'est la question 1.

<!-- pause -->

**Exemple réel** — WordPress : un seul programme qui gère les articles, les comptes, les commentaires et fabrique les pages.

<!-- pause -->

**On y gagne** — démarrer vite, tout au même endroit.

<!-- pause -->

**Quand le choisir** — petite équipe, première version, on découvre encore le besoin. Un seul projet à lancer, tester, mettre en ligne.

<!-- pause -->

**Sa limite** — tout est lié : une modification peut casser une partie qui semblait sans rapport, et on remet toujours **tout** en ligne d'un bloc.

**À explorer** — Lobsters : `github.com/lobsters/lobsters`

<!-- end_slide -->

## Question 2 — Le monolithe modulaire

```mermaid +render
flowchart TB
    subgraph P["Un seul programme"]
        direction LR
        C["Comptes"] <--> Pr["Projets"] <--> T["Tâches"]
    end
    P --> D[("BDD")]
```

Chaque module ne parle aux autres que par une porte officielle, jamais en fouillant dans leur code.

<!-- pause -->

**Exemple réel** — Shopify : face à un monolithe devenu difficile à faire évoluer, l'équipe a choisi de le découper en modules plutôt qu'en plusieurs programmes.

<!-- pause -->

**On y gagne** — des frontières claires dans un seul programme.

<!-- pause -->

**Quand le choisir** — l'application grossit, plusieurs équipes travaillent dessus, on veut des frontières claires sans gérer plusieurs programmes.

<!-- pause -->

**Sa limite** — les frontières ne tiennent que si l'équipe les fait respecter. Et ça reste un seul programme : s'il plante, tout plante.

**À explorer** — Odoo, découpé en modules (`addons/`) : `github.com/odoo/odoo`

<!-- end_slide -->

## Question 2 — Les microservices

```mermaid +render
flowchart TB
    F["Front"] --> C["Comptes"] & P["Projets"] & T["Tâches"]
    C --> DC[("BDD")]
    P --> DP[("BDD")]
    T --> DT[("BDD")]
```

Chaque programme a son code, ses données, sa propre mise en ligne.

<!-- pause -->

**Exemple réel** — Netflix : après une panne de base de données en 2008 qui a bloqué l'envoi des DVD pendant trois jours, l'entreprise a mis sept ans à découper son application en centaines de services.

<!-- pause -->

**On y gagne** — des équipes indépendantes.

<!-- pause -->

**Quand les choisir** — beaucoup d'équipes qui doivent avancer sans s'attendre, des parties de l'application aux besoins très différents.

<!-- pause -->

**Leur limite** — puissant mais coûteux à faire tourner : les programmes se parlent par le réseau, une panne peut se propager, et suivre un bug demande de fouiller dans plusieurs programmes.

**À explorer** — Jitsi Meet, un programme par rôle : `github.com/jitsi`

<!-- end_slide -->

## Question 2 — Le serverless

```mermaid +render
flowchart LR
    E["⚡ Événement<br/>achat payé au distributeur"] --> Fn["Fonction<br/>compter les points"] --> X[("BDD mise à jour")]
```

La fonction démarre quand l'événement arrive, puis s'arrête.

« Serverless » ne veut pas dire « sans serveur » : les serveurs existent, mais c'est le fournisseur qui s'en occupe.

<!-- pause -->

**Exemple réel** — les distributeurs connectés de Coca-Cola : chaque achat déclenche une fonction qui gère la transaction.

<!-- pause -->

**On y gagne** — ne payer que ce qui tourne.

<!-- pause -->

**Quand le choisir** — des tâches ponctuelles ou irrégulières : envoyer un email, redimensionner une image envoyée, préparer un récapitulatif chaque lundi.

<!-- pause -->

**Sa limite** — on dépend du fournisseur, et le coût peut exploser à grande échelle. En 2023, Prime Video a regroupé un de ses services serverless en un seul programme et a réduit sa facture de plus de 90 %.

<!-- end_slide -->

## Choisir, c'est accepter un coût

**Aucune architecture n'est meilleure que les autres.** Il n'y a que des architectures plus ou moins adaptées à une équipe, un projet, un moment.
