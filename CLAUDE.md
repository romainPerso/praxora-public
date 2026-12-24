# CLAUDE.md — praxora-public

Contexte à lire au début de chaque session de travail sur ce dépôt, quel que soit l'assistant.

## Le projet

**praxora-public** est le book technique public de Romain Moussac, développeur full-stack senior
à dominante front-end. Praxora est et reste l'étude de cas principale : le book explique la
conception, les choix, les résultats et les enseignements, sans ouvrir les dépôts privés.
Adelarts peut constituer une seconde étude de cas, en distinguant expérimentation et livraison.

- **Public visé** : recruteurs, responsables techniques et entreprises, en France ou à
  l'international (salariat et missions freelance), et prospects curieux de la technique.
  Un lecteur pressé doit comprendre en deux minutes qui est Romain et ce qu'il sait faire ; un lecteur technique doit pouvoir creuser.
- **Dépôt public** : tout ce qui est poussé ici est visible de tous, pour toujours (l'historique
  git garde ce qu'on supprime). Dans le doute, on ne publie pas.
- Évolue **en parallèle** des projets privés : on y reporte ce qui mérite d'être montré, quand
  c'est stable.

## Langue et format (choix de Romain, 2026-10-31)

- Contenu en **français**. Accueil (`README.en.md`), profil (`profil.en.md`) et résumé de chaque
  étude de cas aussi en **anglais**. Maintenir les deux accueils et les deux profils cohérents.
- **Markdown lisible directement sur GitHub** : titres courts, paragraphes brefs, tableaux, schémas
  Mermaid (GitHub les affiche). Un petit site GitHub Pages viendra plus tard (ticket).
- **Le fait et le prévu** (choix de Romain, 2026-10-31) : le présent est réservé à ce qui existe
  dans le code ou en ligne. Ce qui est décidé mais pas construit se dit au futur ou « à venir »,
  et toute page qui en parle se termine par une section **« En étude, bientôt »**, mise à jour à
  la livraison.
- Ton : précis, sobre, à la première personne pour Romain (« je »). Pas de superlatifs ni de
  chiffres invérifiables ; on montre plutôt qu'on affirme.

## Confidentialité : ce qu'on publie, ce qu'on ne publie jamais

Les dépôts d'origine sont **privés**. Rien n'est copié automatiquement : chaque page est **écrite
pour ce dépôt**, et chaque extrait de code est **choisi, simplifié et relu**.

**Jamais** :

- identifiants, jetons, clés, mots de passe, même factices ressemblant à des vrais ;
- adresses IP, noms de machines, ports, chemins du serveur ou du poste de Romain, configuration
  du serveur (Caddy, Docker de production, DNS), procédures d'administration ;
- code de sécurité tel quel : authentification, cloisonnement (requêtes et politiques exactes),
  contrôles d'accès — on en décrit le **principe**, pas l'implémentation ;
- données ou noms de clients, prospects, personnes réelles (sauf Romain), échanges privés.
  **Une seule exception** (Romain, 2026-12-19) : une cliente dont le site est en ligne peut être
  citée par le nom de son activité, son métier, sa ville et l'adresse de son site, **avec son
  accord**, que Romain recueille avant la fusion de la PR ; jamais ses données, ses échanges, ses
  tarifs ni une capture de son administration ;
- tarifs, offres et éléments commerciaux non publiés sur www.praxora.fr ;
- textes juridiques en brouillon (`docs/juridique/` du webbuilder).

**Oui** :

- principes d'architecture, schémas, décisions et leurs raisons (le « pourquoi ») ;
- extraits de code **non sensibles** et autonomes (déclaration d'un bloc, migration, test,
  composant d'affichage), avec leur origine (dépôt, fichier, date) ;
- méthode de travail, y compris la façon d'utiliser l'IA et ses limites ;
- démos publiques (`*.praxora.fr`) et le site www.praxora.fr ;
- captures d'écran des démos (contenus fictifs).

Aucun nouvel extrait de code issu d'un dépôt privé sans accord explicite de Romain. Les exemples
publics déjà relus restent accessibles.

**Avant chaque PR** : relire le diff avec la liste « Jamais » ci-dessus ; un doute = retirer, ou
demander à Romain. Romain relit et fusionne lui-même chaque PR.

## Sources

| Projet             | Dépôt (privé)                    | Ce qu'on y trouve pour le book                         |
| ------------------ | -------------------------------- | ------------------------------------------------------ |
| praxoraXwebbuilder | `romainPerso/praxora-webbuilder` | `docs/decisions.md`, `docs/blocs.md`, code des blocs   |
| praxora-compta     | `romainPerso/praxora-compta`     | `docs/` (étude), `docs/ecosysteme.md` (vue d'ensemble) |

Chaque page indique **à quelle date** elle reflète le projet (« État au … ») : le book montre une
étape, pas la vérité du jour.

## Organisation

| Dossier ou fichier          | Contenu                                                                            |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `README.md`, `README.en.md` | Accueil (français, anglais)                                                        |
| `profil.md`, `profil.en.md` | Parcours, compétences, façon de travailler                                         |
| `praxora/`                  | L'entreprise et l'écosystème de projets                                            |
| `projets/<projet>/`         | Une étude de cas par projet : présentation, conception, choix techniques, exemples |
| `methode/`                  | Méthode transverse : IA, qualité, sécurité et RGPD                                 |

## Skills du dépôt

Procédures détaillées, chargées à la demande : `.claude/skills/<nom>/SKILL.md`.

| Skill         | Quand                                                                      |
| ------------- | -------------------------------------------------------------------------- |
| `book-public` | Reporter une étape d'un projet privé dans le book (écrire, relire, livrer) |

Comme dans les projets privés, Claude **propose** une nouvelle skill quand une procédure revient,
et ne la crée qu'après l'accord de Romain.

## Méthode

- Claude reste le référent technique des projets. ChatGPT peut préparer des propositions
  éditoriales et des PR dans ce book public. Les mêmes règles de confidentialité et de validation
  s'appliquent aux deux assistants.

- Même méthode que les projets privés : **un ticket** (issue de ce dépôt) avant chaque travail,
  commenté au début et à la livraison ; **une PR par lot cohérent**, fusionnée par Romain ; une PR
  qui termine un ticket écrit « Closes #N ».
- Les tickets de ce dépôt sont **publics** : pas de détail confidentiel dedans non plus.
- Langue des commits, tickets et PR : français.
- Quand un projet privé franchit une étape (nouvelle décision importante, démo, mise en ligne),
  sa fin de session ouvre un ticket ici ; le report suit la skill `book-public`.
- Fin de session : note de passage dans le ticket en cours (fait, reste, questions).
- **Relecture d'humanisation** (webbuilder D-104) : chaque page du book passe une fois par
  `humaniseur-fr` (français) ou `humanizer` (anglais), skills globales de Romain, sans changer
  aucun fait.
- **Dossier inaccessible** (Romain, 2026-11-12, #25) : quand la session n'a pas accès à un dossier
  dont elle a besoin (ces skills, fichiers du poste de Romain), Claude **lui demande l'accès** au
  lieu de chercher un autre chemin (copie publique, recréation de mémoire).
