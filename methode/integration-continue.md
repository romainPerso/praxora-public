# Intégration continue, tests et mise en production

> **In English** — How every change to praxoraXwebbuilder is checked before it reaches
> production: formatting, lint and type checks, unit tests, integration tests against a real
> PostgreSQL (including tenant-isolation tests), a production build, end-to-end browser tests on
> demo sites, and the Docker images when what builds them changes — on every pull request, with
> documentation-only changes skipping the heavy jobs. The main branch is protected: GitHub refuses
> any merge until the checks pass. After the free CI minutes ran out in November 2026, I measured
> each job and cut usage by about 60 % without removing a check from code pull requests.
> Dependencies are updated weekly by Dependabot, major versions only through dedicated tickets.
> A later audit, cross-checked by a second AI, made the test scope a tested script ("when in
> doubt, run everything") and added a validation proof, checked against GitHub, before every
> deployment. A small reversible experiment avoided a test rewrite that would have gained 3 %.
> Deployment is deliberately a single manual step after merge.

_État au 19 décembre 2026. Exemple : praxoraXwebbuilder ; les autres projets suivent le même
modèle._

## La règle

**Rien n'arrive sur `main` sans être passé par une pull request vérifiée.** La vérification est
automatique (GitHub Actions) ; la décision de fusionner est humaine : c'est moi qui fusionne, après
relecture.

Depuis novembre 2026, la règle n'est plus seulement une discipline : la branche `main` est
protégée, et GitHub refuse la fusion tant que les vérifications ne sont pas vertes. La règle vaut
pour moi aussi, sans exception.

## Les étapes de la CI

```mermaid
flowchart LR
  PR([Pull request]) --> Q[Qualité et périmètre<br/>forme, lint, types,<br/>tests unitaires]
  Q --> B{Du code<br/>a changé ?}
  Q --> D{Ce qui construit<br/>l'image a changé ?}
  B -- oui --> E[Intégration, construction<br/>et bout en bout]
  D -- oui --> I[Images Docker<br/>app et migrations]
  B -- non --> F([Fusion possible])
  D -- non --> F
  E --> F
  I --> F
```

| Étape                           | Ce qu'elle vérifie                                                                                                                                                    |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Qualité et périmètre**        | mise en forme (Prettier), lint (ESLint), types (TypeScript strict), tests unitaires (Vitest) ; et ce que touche la PR, qui décide des étapes suivantes                |
| **Intégration et bout en bout** | une vraie base PostgreSQL et un stockage S3 lancés dans la CI ; migrations ; tests d'intégration ; construction de production ; tests dans un navigateur (Playwright) |
| **Images Docker**               | les deux images de production se construisent (l'application, les migrations), quand la PR touche ce qui les fabrique : Dockerfile, dépendances, configurations       |

Quelques choix qui comptent :

- **Valeurs jetables** : les mots de passe de la base et du stockage de la CI sont générés pour
  chaque exécution ; aucun secret réel n'est nécessaire pour tester.
- **Temps limités** : chaque étape a un délai maximal ; un téléchargement bloqué échoue vite au
  lieu de faire attendre.
- **Cache du navigateur de test** par version de Playwright, et pas d'installation de paquets
  système inutiles : quelques minutes gagnées à chaque PR.
- **Rapport Playwright** gardé une semaine quand un test de bout en bout échoue, pour voir ce que
  le navigateur a vu.

## Une CI plus sobre

Le 11 novembre 2026 au soir, les dernières tâches de la CI n'ont pas démarré : le quota gratuit de
GitHub Actions (2 000 minutes par mois pour un dépôt privé) était épuisé, en onze jours. Aucune
PR n'est passée sans vérification, mais le signal était clair.

J'ai d'abord mesuré, tâche par tâche, avant de changer quoi que ce soit. Trois constats :

- **Près de la moitié des minutes jouait tout en double.** Après chaque fusion, toute la suite
  repartait sur `main`, pour un code déjà vérifié dans sa PR, documentation comprise.
- **L'image Docker était reconstruite à chaque PR**, alors qu'elle ne casse que si ce qui la
  fabrique change ; le code de l'application est déjà construit par l'étape de bout en bout.
- **Une étape de dix secondes coûtait une minute** : GitHub arrondit chaque tâche à la minute
  supérieure.

Ce qui a changé : plus d'exécution sur `main` après une fusion (sauf quand les dépendances
changent, pour garder à jour les caches partagés avec les PR), l'image Docker seulement quand
c'est utile, le périmètre calculé dans l'étape de qualité, et un **filet de sécurité** : la suite
complète tourne chaque lundi matin, et je peux la lancer à la main avant une mise en production
sensible. Gain attendu : environ 60 % de minutes en moins, sans retirer une seule vérification à
une PR de code.

Le risque accepté est écrit avec la décision : deux PR vertes chacune de leur côté qui se
contrediraient une fois fusionnées. L'exécution du lundi le verrait.

## Auditer la CI, avec un second avis

Fin novembre, la CI dépassait de nouveau son forfait : environ 3 430 minutes par mois au rythme
observé, pour 3 000 incluses. Une PR de code faisait attendre une dizaine de minutes, dont près de
la moitié pour les tests dans le navigateur. Plutôt que d'optimiser au jugé, j'ai fait mener un
audit en lecture seule par Claude, puis je l'ai fait contre-auditer par ChatGPT. Chacun a critiqué
les conclusions de l'autre. _(D-139 à D-142)_

Ce qui est en place depuis :

- **Le périmètre des tests est calculé par un script testé**, sorti du fichier de la CI. Une PR
  qui ne touche que de la documentation ne lance que la mise en forme ; une PR qui ne change que
  la feuille de style d'un bloc public lance la vérification rapide. Tout le reste lance la suite
  complète. Et la règle d'or : **en cas de doute, la suite complète**. Un diff illisible, une base
  inconnue, une erreur du script lui-même donnent le niveau le plus prudent.
- **Une preuve de validation avant chaque mise en production.** Environ une fusion sur cinq arrive
  sur une branche `main` qui a bougé depuis le test de la PR. Avant de déployer, un script vérifie
  donc auprès de GitHub qu'une exécution complète et réussie porte sur le même **arbre Git** que le
  code à déployer. Jamais sur des dates. Une donnée introuvable n'est jamais une preuve : sans
  preuve, on relance la CI et on attend.
- **Un résumé de quelques kilo-octets par exécution**, que l'IA lit à la place des journaux
  complets. C'est moins de jetons consommés, et une lecture plus fiable.

Ce qui a été écarté après mesure : lancer les tests de navigateur sur deux processus en parallèle.
Une expérience limitée et réversible a montré un gain d'environ 3 % sur les machines standard, dont
le processeur était déjà saturé. Elle a évité une refonte des tests qui n'aurait rien rapporté.

La leçon est devenue une règle : **avant toute optimisation structurelle, chiffrer quatre coûts**,
le coût financier, le temps humain, les ressources de l'IA et l'entretien, et commencer par la
donnée réelle la moins chère. Ici, le relevé de facturation de GitHub, obtenu en fin de chantier,
montrait un dépassement d'environ six dollars sur le mois. L'audit, lui, avait coûté des heures et
beaucoup de jetons. Les vrais gains étaient la sécurité (la preuve avant déploiement) et la
sobriété, pas les minutes. J'aurais dû regarder la facture en premier.

## Les tests

| Niveau           | Outil      | Ce qu'on y teste                                                                                                 |
| ---------------- | ---------- | ---------------------------------------------------------------------------------------------------------------- |
| **Unitaires**    | Vitest     | blocs (validation, rendu, migrations), thèmes (contraste), calculs (horaires, tournée), démos (contenus valides) |
| **Intégration**  | Vitest     | sur PostgreSQL : publication, médias, formulaires, et surtout le **cloisonnement** entre sites                   |
| **Bout en bout** | Playwright | des sites d'essai et l'administration dans un vrai navigateur : pages, langues, blocs, parcours, publication     |

Quelques règles de test disent beaucoup de la façon de travailler :

- **Les démos sont des tests.** Chaque site de démonstration est vérifié avant même d'être chargé :
  chaque bloc et chaque fiche valides, tout traduit en anglais, chaque lien interne vers une page
  qui existe. Une démo cassée ne peut pas être fusionnée.
- **Le cloisonnement est testé, pas supposé.** Des tests vérifient qu'un site ne lit ni n'écrit
  les données d'un autre, et un **test de garde** échoue si une nouvelle table oublie la protection
  au niveau des lignes.
- **Les protections se testent à leurs vrais seuils.** Pour accélérer la CI, il aurait été tentant
  de relever les limites contre les abus (tentatives de connexion, codes de double
  authentification) pendant les tests. Je l'ai refusé : un test qui vérifie une protection
  affaiblie ne prouve rien. Ces tests tournent isolés, avec les vraies limites.
- **Les tests ne touchent jamais aux vraies données.** Ils utilisent une base dédiée, créée et
  migrée automatiquement ; la remise à zéro refuse toute base dont le nom n'est pas celui d'une base
  de test.

## Les dépendances

- **Dependabot** propose chaque lundi les mises à jour mineures et correctives, **regroupées**
  (une PR pour la production, une pour le développement), ainsi que celles des images Docker et des
  actions GitHub.
- Les **versions majeures** sont ignorées par Dependabot : chacune fait l'objet d'un ticket dédié,
  avec lecture des notes de version.
- Une PR de dépendances passe par la même CI et se relit comme les autres.
- Les scripts d'installation des paquets npm sont **bloqués par défaut** ; chaque autorisation est
  explicite.

## La mise en production

Volontairement **simple et manuelle**, à ce stade du projet :

1. la PR est fusionnée après une CI verte ;
2. sur le serveur, une commande récupère le code, reconstruit les images et redémarre ;
3. l'image de **migrations** met la base à jour avant que l'application ne serve des visiteurs ;
   au démarrage, l'application met aussi à jour les configurations de sites enregistrées
   ([voir](../projets/praxora-webbuilder/exemples/faire-evoluer-un-bloc.md)) ;
4. un contrôle de santé vérifie l'application, la base et le stockage.

Avant chaque mise à jour, la preuve de validation décrite plus haut est vérifiée, puis l'IA me
donne les commandes à lancer. Après le déploiement, une courte vérification dans le navigateur
confirme que les sites répondent.

**Pourquoi pas de déploiement automatique ?** Un seul serveur, et des mises en ligne choisies :
une étape humaine coûte une minute et évite de publier un vendredi soir ce qui a été fusionné par
erreur. Depuis décembre 2026, de vrais sites clients tournent sur ce serveur ; je garde la main,
et la question reste ouverte.

## Le book aussi

Ce dépôt public a sa propre vérification à chaque PR : mise en forme, et **recherche de secrets**
dans tout l'historique (gitleaks), parce qu'un dépôt public ne pardonne pas.

## En étude, bientôt

- **Tests de l'export** : le paquet d'export arrivera avec ses tests dans la même CI (site rechargé
  dans une base vide).
- **Tests d'affichage ciblés** pour une PR qui ne change que le style d'un bloc, sans lancer toute
  la suite.
- **Déploiement** : la question d'une mise en production automatique reste ouverte, maintenant
  que de vrais clients sont en ligne.
- **praxora-compta** : la même CI quand le code commencera, après l'étude.
