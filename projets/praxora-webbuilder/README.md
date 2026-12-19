# praxoraXwebbuilder

> **In English** — A multi-site platform that builds and manages showcase websites for
> freelancers and small businesses (yoga teachers, restaurants, tradespeople, shops). Sites are
> assembled from a catalogue of typed blocks. Clients edit their content in a restricted admin;
> the first client sites went live in December 2026, with online payment for gift vouchers and
> online booking. Coming next: the export of any site as a standalone application with its data.
> One Next.js codebase, PostgreSQL with row-level security, self-hosted on a European VPS. Built
> by one person, with an AI used as an architect colleague under explicit rules.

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

## En chiffres (19 décembre 2026)

- **Une seule application** Next.js : les sites publics, sur la plateforme ou en mode autonome,
  l'administration des clients et la mienne ([voir](administration.md)).
- **Plus de quarante types de blocs** (héros, planning de cours, carte du restaurant, horaires,
  réalisations avec avant / après, prise de rendez-vous, bons cadeaux, frise d'avis, vidéo…) et
  des **fiches** partagées (personnes, lieux, réalisations, produits).
- **Treize sites de démonstration** en ligne, pour cinq familles de métiers : [voir les démos](demos.md).
- **Deux sites de clientes ouverts au public** en décembre 2026, un troisième en fabrication :
  [voir](parcours-client.md#les-premiers-sites-en-ligne).
- **180 décisions** écrites, de la pile technique au libellé d'un bouton ; **environ 1 500 tests**
  automatiques (unitaires, intégration sur PostgreSQL, bout en bout dans un navigateur).

## Pour aller plus loin

| Page                                          | Contenu                                            |
| --------------------------------------------- | -------------------------------------------------- |
| [Conception](conception.md)                   | les idées qui structurent la plateforme            |
| [Choix techniques](choix-techniques.md)       | la pile, ce qui a été écarté et pourquoi           |
| [Exemples de code](exemples/)                 | extraits commentés                                 |
| [Démos](demos.md)                             | les sites en ligne et ce que chacun montre         |
| [Commerces](commerces.md)                     | vendre sans paiement en ligne                      |
| [Administration](administration.md)           | l'interface des clients et la mienne               |
| [Parcours client](parcours-client.md)         | du premier appel au site en ligne                  |
| [Fonctions des sites](fonctions-des-sites.md) | paiement, rendez-vous, vidéo, avis, zone desservie |

## Calendrier

| Étape                                               | Date visée           |
| --------------------------------------------------- | -------------------- |
| Premières démos en ligne                            | octobre 2026 (fait)  |
| Premiers sites clients en ligne                     | décembre 2026 (fait) |
| Version 1 (administration client, export, aides IA) | janvier 2027         |

## En étude, bientôt

| Quoi                                                                | Quand (visé)          |
| ------------------------------------------------------------------- | --------------------- |
| Sauvegardes hors du serveur et restauration                         | à venir               |
| Paquet d'export (application, données, médias, guide)               | version 1, janv. 2027 |
| Aides IA (rédaction, traduction), mesurées et plafonnées par client | version 1, janv. 2027 |
| Proposition commerciale construite dans l'application               | version 1, janv. 2027 |
| Panier payé en ligne, comptes d'acheteur                            | version 2, févr. 2027 |

Aujourd'hui en place : le catalogue de blocs et de fiches, les thèmes, les deux langues, le
cloisonnement par la base, les médias (photos et vidéos), les formulaires, le paiement en ligne
(bons cadeaux, codes promo), la prise de rendez-vous, les sites publics (démos, www.praxora.fr et
sites de clientes sur leur propre domaine), le suivi des projets du premier appel à la mise en
ligne, l'espace du client, et son administration : demandes, ventes, rendez-vous, contenus publiés
un par un, atelier des pages, ouverture au public.
