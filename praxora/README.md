# praxora

> **In English** — Praxora is my business project, built around a proprietary modular web platform
> using open-source building blocks. It focuses on independent professionals, tradespeople and
> small businesses. Client control, portability and optional hosting are design goals, including
> a full export planned for the platform. The first client websites went live in December 2026.

## L'idée

**Praxora** est mon projet entrepreneurial en cours de lancement. Je conçois des sites web
adaptés à mes clients sur un socle modulaire propriétaire, construit avec des briques open source.
La maîtrise du site livré et de ses données par le client, la réversibilité et la simplicité
d'utilisation guident cette conception. Les premiers sites de clientes sont en ligne depuis
décembre 2026 ([voir](../projets/praxora-webbuilder/parcours-client.md#les-premiers-sites-en-ligne)).

Le nom et le logo ont leur page : [la marque](marque.md).

Je m'adresse d'abord aux indépendants, artisans, petits commerces et associations, tout en
restant ouvert aux besoins des PME.

## Les principes communs à tous les projets

| Principe                  | Ce que ça veut dire concrètement                                                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Réversibilité**         | Le client pourra partir avec un export complet (application, données, médias, guide) et le faire tourner ailleurs.                       |
| **Briques ouvertes**      | Socle propriétaire construit avec des briques open source ; objectif d'hébergement indépendant.                                          |
| **IA optionnelle**        | Les aides IA seront un plus, débranchables ; tout reste faisable à la main.                                                              |
| **Cloisonnement**         | Chaque donnée est rattachée à son client, et la séparation est garantie par la base de données elle-même, pas seulement par l'interface. |
| **L'utilisateur d'abord** | À valeur technique égale, l'expérience de l'utilisateur final tranche.                                                                   |

## Les projets

| Projet                                               | Rôle                                                        | État (19 décembre 2026)                                      |
| ---------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
| [praxoraXwebbuilder](../projets/praxora-webbuilder/) | sites vitrines des clients et site de praxora               | premiers sites clients en ligne ; version 1 visée début 2027 |
| [praxora-compta](../projets/praxora-compta/)         | comptabilité et facture électronique des auto-entrepreneurs | étude en pause, le temps de lancer les sites                 |

Les projets partagent la même pile technique, le même serveur et la même méthode ; chacun a son
dépôt, ses décisions et son journal. Le code commun (authentification, cloisonnement, thèmes) ne
sera extrait en paquet partagé que lorsque deux projets en auront besoin en même temps.

```mermaid
flowchart LR
  subgraph praxora
    W[praxoraXwebbuilder<br/>sites vitrines] --- S((socle commun<br/>pile, serveur, méthode))
    C[praxora-compta<br/>comptabilité] --- S
  end
  W --> P[www.praxora.fr<br/>et démos]
  S --> O[(VPS OVH<br/>Europe)]
```

## En étude, bientôt

- **Réversibilité** : le code sait déjà tourner en mode autonome (un seul site, médias sur disque) ;
  le paquet d'export qui le livre au client arrive avec la version 1 du webbuilder (janvier 2027).
- **IA optionnelle** : les aides IA pour les clients (rédaction, traduction), mesurées et
  plafonnées, arrivent aussi avec la version 1.
- **praxora-compta** : l'étude reprendra quand les sites de lancement seront en ligne.
- **Code commun** : rien d'extrait pour l'instant ; ce sera fait quand un deuxième projet en aura
  besoin.

Le cloisonnement, lui, est en place et testé.

## Services

Mon activité s'articule autour de la création de sites personnalisés, de fonctionnalités adaptées
aux besoins, de la formation et de l'accompagnement. L'hébergement est proposé en option et la
réversibilité reste un objectif structurant du socle. Le détail de l'offre est présenté sur
[www.praxora.fr](https://www.praxora.fr).

_Présentation mise à jour le 24 décembre 2026 ; état technique documenté au 19 décembre 2026._
