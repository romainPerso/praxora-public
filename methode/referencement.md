# Référencer un site sans laisser passer une seule fausse information

> **In English** — How I handled the search engine optimisation of the first client site, the day
> after it opened. One rule came first: no false information may reach Google. The audit found
> demo text left in page descriptions and sample news items reachable online. I removed them
> rather than writing replacement text in the client's name, then made the mistake impossible in
> code for every site on the platform. Each site now has a single address for search engines, with
> permanent redirects from the others, except files, payment callbacks and links already sent by
> email. Performance scores are only compared when measured the same way, with the same tool.

_État au 19 décembre 2026. Exemple : le premier site client ouvert au public sur praxoraXwebbuilder,
audité le 8 décembre 2026._

## Une règle posée avant l'audit

Le site d'une cliente venait d'ouvrir au public. Le lendemain, avant d'ouvrir le moindre outil,
j'ai posé une règle : **aucune fausse information ne doit arriver dans Google**. Un moteur de
recherche garde longtemps ce qu'il a lu. Une adresse inventée ou un prix d'exemple, vus dans un
résultat de recherche, sont plus difficiles à rattraper qu'une coquille sur une page.

La règle a servi le matin même. Le site était parti, comme tous mes sites, de la démo de son métier
(voir [l'administration](../projets/praxora-webbuilder/administration.md)). Ses textes avaient été
remplacés, mais pas les descriptions de quatre pages, que le visiteur ne voit pas et que Google lit.
Elles décrivaient encore un studio de yoga fictif. Et deux actualités d'exemple, qui gardaient
leurs textes « à compléter », s'ouvraient par leur adresse directe et figuraient dans le plan du
site.

## Retirer plutôt qu'écrire à la place de la cliente

Le réflexe aurait été de réécrire ces descriptions. Je les ai retirées. Sans description, Google
prend un extrait du vrai texte de la page : c'est moins joli, mais c'est vrai, et ce sont les mots
de la cliente. Les titres et les descriptions définitifs ont été écrits ensuite, relus et validés,
en attendant l'écran qui permettra à chaque client de les saisir lui-même.

## Corriger une fois, puis rendre l'erreur impossible

Corriger ce site ne suffisait pas : le même oubli pouvait arriver sur le suivant. Une règle de code
couvre désormais toute la plateforme. **Un contenu qui garde un texte « à compléter » n'est jamais
servi au public**, sur aucun site.

C'est le principe que je retiens de cette journée. Une erreur trouvée par un audit est le signe
qu'un garde-fou manque quelque part. On la corrige, puis on se demande ce qui l'aurait empêchée.

## Une seule adresse par site

À l'ouverture, le site répondait sous trois adresses : son domaine avec et sans `www`, et le
sous-domaine de la plateforme. Chacune se déclarait l'adresse officielle. Pour Google, c'étaient
trois sites en double. _(D-154 du webbuilder)_

```mermaid
flowchart LR
    A[domaine sans www] -->|redirection permanente| P[www.domaine — adresse principale]
    B[sous-domaine de la plateforme] -->|redirection permanente| P
    F[fichiers, paiements, liens envoyés par e-mail] -.->|servis sous toutes les adresses| P
```

Quand un site a son propre domaine, toute page demandée sous une autre adresse redirige
définitivement vers l'adresse principale, chemin et langue conservés. Trois exceptions, qui
restent servies partout sans redirection :

- **les fichiers** (photos, icônes, images de partage) ;
- **les appels du prestataire de paiement**, qui ne suivent pas les redirections : un paiement
  confirmé ne doit jamais se perdre en route ;
- **les liens déjà partis par e-mail** (gérer un rendez-vous, se désinscrire), qui doivent
  fonctionner quelle que soit l'adresse qu'ils portent.

Un site exporté pour être hébergé ailleurs ne redirige jamais : il prend l'adresse de son nouvel
hébergeur.

## Mesurer avec le bon outil

Le même jour, j'ai obtenu deux scores de performance très différents pour le même site. Le premier
venait de Lighthouse, lancé sur une machine de travail distante : 86 sur téléphone. Le second,
de PageSpeed Insights, l'outil en ligne de Google, après les corrections : 100 partout. Le site
n'avait pas changé de nature entre les deux. L'outil et l'endroit d'où il mesurait, si.

La règle est simple : pour suivre une évolution, on mesure toujours de la même façon. Un écart
entre deux outils ne dit rien du site.

## Un guide pour la cliente

Le site appartient à la cliente, et elle a son propre accès de propriétaire à l'outil de suivi de
Google (Search Console). Un guide de quelques pages, écrit pour elle et sans
jargon, explique ce qui est déjà fait, ce qui lui revient (sa fiche d'établissement, ses avis, ses
actualités) et ce qui relève de la légende sur les réseaux sociaux. Pour une seconde cliente, sans
lieu à elle, le guide a pris une autre forme : créer une fiche Google sans adresse
([voir](../projets/praxora-webbuilder/fonctions-des-sites.md#une-professionnelle-sans-adresse)).

## En étude, bientôt

- **Un écran de référencement** dans l'administration : le titre et la description de chaque page,
  avec un aperçu comme dans les résultats de recherche.
- **Des guides en modèles**, pour accompagner chaque nouveau client selon sa situation.
