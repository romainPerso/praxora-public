# praxoraXwebbuilder

> **In English** — A multi-site platform that builds and manages showcase websites for
> freelancers and small businesses (yoga teachers, restaurants, tradespeople, shops). Sites are
> assembled from a catalogue of typed blocks. Clients edit only their content in a restricted
> admin (in progress); coming next: the export of any site as a standalone application with its
> data. One
> Next.js codebase, PostgreSQL with row-level security, self-hosted on a European VPS. Built by one
> person, with an AI used as an architect colleague under explicit rules.

## Le problème

Un professeur de yoga, un restaurant ou un plombier a besoin d'un site **beau, rapide, à jour et
lisible sur téléphone**. Les solutions courantes le laissent face à un choix ingrat : un éditeur
« glisser-déposer » où il passe ses soirées sans résultat professionnel, ou un site sur mesure
qu'il ne sait plus modifier ni récupérer.

## La réponse

Une plateforme où **je compose** le site à partir de blocs éprouvés, et où **le client ne touche
qu'à ses contenus** : textes, photos, horaires, planning, carte du restaurant, actualités.

Ce que la plateforme apportera à la version 1 (l'état actuel est détaillé plus bas) :

| Pour le client                                                   | Pour moi                                                |
| ---------------------------------------------------------------- | ------------------------------------------------------- |
| Un site professionnel, mobile d'abord, en français et en anglais | Un site neuf à partir de modèles, sans repartir de zéro |
| Une administration simple, impossible à « casser »               | Un seul code à maintenir pour tous les sites            |
| Ses données lui appartiennent : export complet s'il part         | Des blocs testés une fois, réutilisés partout           |
| Des aides IA facultatives (rédaction, traduction)                | Une IA mesurée et plafonnée par client                  |

## En chiffres (12 novembre 2026)

- **Une seule application** Next.js : aujourd'hui les sites publics, sur la plateforme ou en mode
  autonome, et les administrations ([voir](administration.md)).
- **Près de quarante types de blocs** (héros, planning de cours, carte du restaurant, horaires,
  réalisations avec avant / après, demande de devis, carte géographique…) et des **fiches**
  partagées (personnes, lieux, réalisations).
- **Treize sites de démonstration** en ligne, pour cinq familles de métiers : [voir les démos](demos.md).
- **Plus de 100 décisions** écrites, de la pile technique au placement d'une carte ; **près de 700
  tests** automatiques (unitaires, intégration sur PostgreSQL, bout en bout dans un navigateur).

## Pour aller plus loin

| Page                                    | Contenu                                    |
| --------------------------------------- | ------------------------------------------ |
| [Conception](conception.md)             | les idées qui structurent la plateforme    |
| [Choix techniques](choix-techniques.md) | la pile, ce qui a été écarté et pourquoi   |
| [Exemples de code](exemples/)           | extraits commentés                         |
| [Démos](demos.md)                       | les sites en ligne et ce que chacun montre |
| [Commerces](commerces.md)               | vendre sans paiement en ligne              |
| [Administration](administration.md)     | l'interface des clients et la mienne       |
| [Parcours client](parcours-client.md)   | du premier appel au site en ligne          |

## Calendrier

| Étape                                               | Date visée          |
| --------------------------------------------------- | ------------------- |
| Premières démos en ligne                            | octobre 2026 (fait) |
| Premier client en ligne                             | décembre 2026       |
| Version 1 (administration client, export, aides IA) | janvier 2027        |

## En étude, bientôt

| Quoi                                                                | Quand (visé)              |
| ------------------------------------------------------------------- | ------------------------- |
| Administration : actualités, traductions, historique et versions    | premier client, déc. 2026 |
| Sauvegardes hors du serveur et restauration                         | premier client, déc. 2026 |
| Paquet d'export (application, données, médias, guide)               | version 1, janv. 2027     |
| Aides IA (rédaction, traduction), mesurées et plafonnées par client | version 1, janv. 2027     |

Aujourd'hui en place : le catalogue de blocs et de fiches, les thèmes, les deux langues, le
cloisonnement par la base, les médias, les formulaires (contact, réservation, demande de devis,
commande à retirer), les sites publics (démos et www.praxora.fr) et une première administration :
connexion sur invitation, demandes, éditeur de page et publication, contenus, photos, tâches
courtes sur téléphone, création d'un client et de son site depuis une démo.
