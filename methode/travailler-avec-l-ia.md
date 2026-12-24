# Travailler avec l'IA

> **In English** — How I work with an AI (Claude) on praxora: it acts as a technical architect
> who proposes, implements and tests, while I decide, review and merge. The collaboration is
> framed by written context (a CLAUDE.md per repository), a ticket for every piece of work,
> written decisions, a session journal, reusable procedures ("skills") and hard rules (no
> secrets, no AI-generated images for real clients, legal texts reviewed by a lawyer). Mistakes
> become rules. Since November 2026, every text written for humans (websites, leaflets, client
> documents) goes once through a "humanizer" skill that removes AI writing tics, without changing
> any fact. Two later habits: the AI tests the admin interface it built by actually using it to
> build a real client site, then reports what got in the way; and big audits get a second opinion
> from another AI (ChatGPT), each critiquing the other's conclusions. ChatGPT also helps
> shape the public portfolio and its editorial presentation, with changes reviewed before merging.

_État technique au 19 décembre 2026 ; collaboration éditoriale mise à jour le 24 décembre 2026._

## Le principe

Je travaille avec **Claude** (Anthropic) comme avec un **collègue architecte** : il propose, il
code, il teste et il documente ; **je décide, je relis et je fusionne**. Je lui demande de me
contredire quand un choix technique est mauvais, et de proposer des idées fonctionnelles pour mes
clients. L'IA va vite ; le cadre ci-dessous sert à ce qu'elle aille vite **dans la bonne
direction**, et à ce que tout reste compréhensible sans elle.

## Le cadre écrit

| Outil                      | Rôle                                                                                                                                           |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `CLAUDE.md` (un par dépôt) | le contexte lu au début de chaque session : principes non négociables, méthode, pile, où trouver quoi                                          |
| **Tickets** GitHub         | un ticket avant chaque travail, commenté au début, à la livraison et à la mise en ligne ; tout ce qui est reporté reçoit un ticket « backlog » |
| `docs/decisions.md`        | chaque choix structurant, avec ses raisons et ce qui a été écarté (180 au 19 décembre 2026)                                                    |
| `docs/glossaire.md`        | le vocabulaire : tout nouveau concept y entre avant le code                                                                                    |
| `docs/journal.md`          | une entrée par session, écrite pour un humain : décisions, difficultés, progrès, suite                                                         |
| **Note de passage**        | en fin de session, dans le ticket en cours : ce qui est fait, ce qui reste, les questions                                                      |
| **Skills**                 | les procédures qui reviennent (créer une démo, ajouter un bloc, déployer, clore une session), écrites une fois et suivies à chaque fois        |

## Le déroulé type

1. Je décris un besoin ou un retour (souvent après avoir testé sur mon téléphone).
2. Claude lit le contexte, crée ou reprend le ticket, et **propose** : concept, options,
   recommandation. Pour tout ce qui engage (concept d'une démo, nouvelle brique, choix de pile),
   rien n'est codé avant mon accord.
3. Il implémente par **lots cohérents**, chacun dans une PR avec ses tests, et vérifie le rendu
   sur des captures (ordinateur et mobile) avant de me le présenter.
4. Je relis et je fusionne. Il me donne les commandes exactes pour le serveur ; c'est moi qui
   les lance.
5. Fin de session : journal, note de passage, préparation de la suivante.

## L'IA éprouve ce qu'elle a construit

Le 21 novembre 2026, j'ai confié à Claude le montage du site de ma première cliente, directement
dans l'administration qu'il venait d'écrire. Pas par la base de données : par les écrans, avec un
navigateur, comme le ferait un utilisateur. Il devait me rendre compte de ce qui accrochait avant
chaque étape.

En deux soirées, cette façon de faire a trouvé ce que ni la relecture du code ni les tests
automatiques n'avaient vu : une photo perdue avant qu'on ait écrit sa description, une liste qui
se refermait toute seule, un bouton sans effet et sans message, des exemples trop liés à un seul
métier. Chaque accroc a été corrigé le soir même, par une petite modification à part. J'ai trouvé
la méthode plus efficace que mes propres essais : l'IA ne se lasse pas de recommencer un geste
pour voir s'il tient.

Elle est devenue une procédure écrite, appliquée après chaque évolution de l'administration :

```mermaid
flowchart LR
    A[Construire] --> B[Utiliser pour de vrai]
    B --> C[Noter chaque accroc]
    C --> D[Classer]
    D --> E[Rendre compte]
    E --> F[Corriger]
    F --> B
```

Chaque accroc tombe dans une des trois cases : à corriger tout de suite (une donnée perdue, une
action sans effet), à reporter avec son ticket (un confort, un cas rare), ou à me demander (un
choix de contenu ou de produit). Deux consignes tiennent l'ensemble. Un enregistrement se vérifie
en rechargeant la page : le témoin « Enregistré » ne suffit pas. Et quand un manque gêne le
montage, on corrige l'outil plutôt que de bricoler le contenu pour le masquer.

## Un second regard, venu d'une autre IA

Claude reste mon interlocuteur principal pour la conception technique et la réalisation des
projets. ChatGPT m'accompagne sur le cadrage produit, la critique des choix et la présentation
de mon travail. Je lui confie également la préparation de modifications de ce book public,
par ticket et pull request, sans publication de sources internes. J'attends des deux assistants
une critique franche, pas une approbation de principe. Je reste responsable des décisions et des
fusions.

Le cas le plus net est l'audit de l'intégration continue, fin novembre : Claude l'a mené en
lecture seule, ChatGPT l'a contre-audité, et chacun a critiqué les conclusions de l'autre. Une
piste a été abandonnée, une autre mise en réserve, et l'essentiel a été mesuré avant d'être
construit ([le détail](integration-continue.md#auditer-la-ci-avec-un-second-avis)). La méthode de
conception de mes écrans d'administration est née de la même façon : écrite avec ChatGPT, éprouvée
par Claude sur de vrais écrans avant d'être adoptée.

## Des maquettes fidèles au produit

Fin novembre, un site monté à partir de maquettes validées par la cliente s'en éloignait trop. Les
maquettes avaient été dessinées sans tenir compte des blocs qui existaient déjà. Ce qu'elle avait
validé n'était pas constructible tel quel.

La règle est devenue : **une maquette part du catalogue existant**. Une nouveauté reste permise
quand elle est simple et sert tous les sites ; elle est alors marquée « nouveau, à construire » et
reçoit son ticket avant la présentation. Après le montage, chaque page est comparée à sa maquette,
à la même largeur d'écran. Ce travail a enrichi le catalogue de petites briques utiles à tous :
une ambiance de section « douce », un fond à peine teinté tiré du thème ; un sujet de message
déjà choisi quand on arrive au formulaire par un lien précis ; une icône de téléphone sur les
boutons d'appel.

Pour retoucher un écran qui existe, la maquette part d'une **capture de l'écran réel**, pas d'un
dessin de mémoire ([voir](../projets/praxora-webbuilder/parcours-client.md#lespace-du-client)).

## Les règles qui ne se discutent pas

- **Aucun secret** (mot de passe, jeton, clé) n'est répété ni écrit, ni dans le code, ni dans les
  tickets.
- **Je fusionne** chaque PR et **je lance** chaque commande sur le serveur.
- Les **textes juridiques** rédigés avec l'IA sont des brouillons, à faire valider par un juriste
  avant toute facturation.
- **Images générées** : modèles à licence ouverte seulement, sur ma propre machine, toujours
  signalées ; et **jamais** pour un vrai client, dont les réalisations sont ses photos.
- Les **aides IA** qui seront proposées aux clients de praxora resteront facultatives, mesurées et
  plafonnées (prévues pour la version 1).

## Relire ce que lisent les humains

Un texte écrit avec une IA se reconnaît : « crucial », les énumérations par trois, la phrase-chute
qui conclut chaque paragraphe. Un lecteur qui repère ces tics doute du reste, même quand le fond
est juste. Or mes sites, mes dépliants et les documents que je remets à mes clients sont lus par
des humains qui ne me connaissent pas encore.

Depuis le 11 novembre 2026, tout texte destiné à des humains passe donc **une fois** par une
skill de relecture qui retire ces tics : `humaniseur-fr` pour le français, `humanizer` pour
l'anglais, deux skills libres (licence MIT). Mon cadrage passe avant le leur : registre courant
soigné, vouvoiement, guillemets « », et **aucun fait ajouté, retiré ou modifié**. Une seule
passe : chaque passe supplémentaire aplatit le texte un peu plus.

Trois retouches faites sur [www.praxora.fr](https://www.praxora.fr) :

| Avant                                                                                         | Après                                                                                |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Votre site s'exporte en entier, prêt à être installé ailleurs. Vous n'êtes jamais prisonnier. | Votre site s'exporte en entier : vous pouvez l'installer ailleurs quand vous voulez. |
| Le programme part de votre niveau et de vos besoins, pas d'un catalogue tout fait.            | Le programme part de votre niveau et de vos besoins.                                 |
| … une base technique irréprochable …                                                          | … une base technique solide …                                                        |

La phrase-chute disparaît, l'opposition inutile aussi, et le superlatif devient un mot qu'on peut
tenir. Le code, les tickets et la documentation interne ne passent pas par cette relecture : ils
s'adressent à des développeurs, qui ont besoin de précision plus que de style.

## Les erreurs deviennent des règles

L'IA se trompe, comme un collègue. Ce qui compte, c'est qu'une erreur ne se reproduise pas :

- Le 28 octobre 2026, une PR « empilée » sur une autre a été fusionnée dans la mauvaise branche :
  la démo n'est pas arrivée en production. Correction immédiate, puis une règle écrite dans
  `CLAUDE.md` sur la façon de lier deux PR.
- Le même jour, des labels annoncés dans une proposition avaient été oubliés à l'implémentation.
  Je l'ai vu en relisant le site ; Claude a corrigé, puis vérifié les autres démos dans la
  foulée et trouvé le même oubli sur deux d'entre elles.
- Le 11 novembre 2026, la CI avait épuisé son quota mensuel de minutes en onze jours : personne ne
  surveillait sa consommation. Le lendemain : mesure, CI allégée, et une branche `main` que GitHub
  protège lui-même
  ([détail](integration-continue.md#une-ci-plus-sobre)).

- Le 8 décembre 2026, l'audit de référencement d'un premier site client a trouvé des textes de la
  démo de départ dans les descriptions de ses pages, lisibles par Google. Correction le matin même,
  puis une règle de code qui rend l'erreur impossible sur tous les sites
  ([détail](referencement.md)).

Voir aussi : [intégration continue et tests](integration-continue.md),
[gestion de projet sur GitHub](gestion-de-projet-github.md).

## Ce que j'en retire

- L'IA ne remplace pas la conception : elle **rend visible** le manque de conception. Un projet
  sans décisions écrites dérive plus vite avec une IA qu'avec un humain.
- Le meilleur réglage est **la confiance encadrée** : beaucoup d'autonomie dans le cadre, aucune
  sur ce qui est irréversible.
- Tout ce qui est écrit pour l'IA (contexte, décisions, procédures) **sert aussi aux humains** :
  un nouveau développeur trouverait le même chemin.

## En étude, bientôt

- **Les aides IA pour les clients** de praxora (version 1, janvier 2027) : rédaction et
  traduction dans l'administration, débranchables, mesurées et plafonnées par client. Ce sera
  l'IA **dans** le produit, à distinguer de l'IA qui m'aide à le construire, décrite ici.
