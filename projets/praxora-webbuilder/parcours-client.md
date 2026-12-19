# Du premier appel au site en ligne

> **In English** — How a client project runs in praxoraXwebbuilder, from the first phone call to
> the site going public. A real first client showed that the admin had no place for the
> commercial phase, so I put a **project** above the site, with seven phases, a mandatory follow-up
> date for any pause, and manual reminders only. The client accepts the proposal online, in two
> clicks, as a simple electronic signature with its evidence kept (account, time, document hash,
> certificate page). During the mock-up phase the client sees and browses the real site, compares
> alternative versions of a section, shares a temporary link with friends, and validates. The
> admin only opens after a training session. Publishing and opening to the public are two separate
> switches. Two client sites have been public since December 2026.

_État au 19 décembre 2026. Ce qui est décrit au présent est en place et sert à de vrais clients ;
le reste est repris en fin de page. Les décisions citées (D-xxx) sont celles du projet._

## Ce qu'un premier rendez-vous a changé

Le 12 novembre 2026, j'ai rencontré ma première cliente, une professeure de yoga. Jusque-là,
l'administration savait créer un client et son site, préparer le site, puis inviter le client.
Ce rendez-vous m'a montré ce qui manquait : avant de voir une maquette, elle voulait comprendre où
on allait, ajouter ses textes et ses photos quand elle les aurait, et choisir entre deux ou trois
ambiances. J'ai repris la feuille de route le soir même. Le suivi des prospects et un espace projet
pour le client sont passés devant le reste.

Trois jours plus tard, j'ai pris du recul. J'avais codé vite, écran par écran, et je ne savais
plus où suivre mes prospects. La cause était simple : tout le suivi était rattaché au **site**. Or
la partie commerciale (premier appel, rendez-vous, proposition) se passe avant qu'un site existe.
Elle n'avait nulle part où vivre. _(D-111)_

J'ai donc écrit le parcours complet, de mon côté et de celui du client, avant de toucher au code.
Il a été validé, maquetté, puis découpé en tickets dans l'ordre de la vie d'un client. Une règle de
méthode en est sortie : **pas de code d'écran sans parcours validé**.

## Un projet au-dessus du site

Trois notions, à ne pas mélanger :

- **le client** : la personne ou la structure. Il est « prospect » tant qu'aucun de ses projets
  n'est confirmé ; ce statut se déduit de ses projets, il n'est pas stocké ;
- **le projet** : l'affaire. Il naît au premier contact et avance par phases. Un client peut en
  avoir plusieurs ;
- **le site** : il naît pendant la fabrication. Avant, il n'existe pas.

```mermaid
flowchart LR
    A[Premier contact] --> B[Rendez-vous]
    B --> C[Proposition]
    C --> D[Confirmation]
    D --> E[Fabrication]
    E --> F[Mise en ligne]
    F --> G[Suivi]
    B -.-> P((En pause))
    C -.-> P
    C -.-> S((Sans suite))
```

Quelques choix de conception, qui comptent plus qu'ils n'en ont l'air :

- **Un client naît toujours avec un projet.** La rubrique Clients n'a pas de bouton « Nouveau
  client ». Une fiche sans projet n'aurait ni prochaine étape, ni raison de garder des coordonnées
  au sens du RGPD, ni date d'effacement.
- **Une pause exige une date de relance**, et un abandon un motif court. Le jour venu, la relance
  remonte dans « À traiter ».
- **Les relances sont toujours faites à la main**, deux au plus. L'application me rappelle qu'il
  est temps et prépare un e-mail court ; je le relis et je l'envoie. Rien ne part tout seul.
- **Le rendez-vous part avec une invitation d'agenda `.ics`** jointe à l'e-mail : un clic l'ajoute
  à Google Agenda, Outlook ou Apple, sans connecter mon outil à un agenda propriétaire.
- **Un garde-fou contre les doublons** : si l'e-mail ou le téléphone saisis appartiennent déjà à un
  client, l'écran le dit sous le champ et propose d'ouvrir un projet pour lui.

Les données existantes ont été reprises dans ce nouveau modèle. La migration a d'abord tourné sur
une copie de la base, vérifiée, avant la production.

## Accepter une proposition en ligne, sans service de signature

Mes clients sont des indépendants et de très petites entreprises. Leur faire imprimer, signer et
scanner un devis, c'est une semaine de perdue. Un abonnement à un service de signature, c'est un
coût et une dépendance de plus. _(D-115)_

Le client lit sa proposition dans son espace sécurisé, à l'écran ou en PDF. Il l'accepte en deux
temps : « J'accepte la proposition », puis « Je confirme mon accord ». S'il a des réserves ou s'il
refuse, il l'écrit dans la même carte. Il le fait chez lui, à tête reposée. Ce point compte : un
contrat signé hors établissement, même avec un petit professionnel, peut ouvrir un délai de
rétractation (article L221-3 du code de la consommation).

C'est une signature électronique simple au sens du règlement européen eIDAS. Sa fiabilité n'étant
pas présumée, la preuve est gardée : le compte connecté, la date et l'heure, l'empreinte du PDF et
une copie envoyée au client par e-mail. Le PDF d'origine ne change jamais. Une seconde version
reçoit un tampon dans ses cases de signature et une page « certificat d'acceptation ».

Pour modifier le PDF, j'ai retenu pdf-lib : sans dépendance native et très répandue. Elle n'évolue
plus depuis 2022, je le sais. Mais elle ne lit que mes propres documents ; je reverrai ce choix le
jour où un PDF venu de l'extérieur devra passer par là.

L'e-mail d'envoi s'adapte à la personne : jamais invitée, invitée sans s'être connectée, ou compte
déjà actif. Un test de bout en bout couvre le chemin entier, du premier contact jusqu'à l'accord.

## L'espace du client

Le client a son espace dès la proposition. Il y suit son projet, une étape sous l'autre, avec la
phase en cours et la prochaine étape : ce qui va se passer, qui agit, et quand. Ses documents
(proposition, comptes rendus, guides) ont leur rubrique, « Mes documents », marqués « Nouveau »
tant qu'il ne les a pas ouverts. _(D-133)_

Au départ, il voyait deux frises : les phases du projet, puis les étapes du site, qui ne
contenaient plus la proposition. Il ne savait plus où il en était. Il n'y a plus qu'un seul suivi,
et une seule couleur pour dire « c'est fait ».

Cette refonte a aussi changé ma façon de faire les maquettes. Une maquette dessinée de mémoire,
même par l'IA qui connaît le code, finit par montrer un écran qui n'existe pas : je me suis perdu
devant l'une d'elles, qui redessinait « Mon projet » autrement que le vrai. Je pars maintenant
d'une **capture de l'écran réel**, posée sur une planche, que l'on fait évoluer en séance jusqu'à
une version figée. Le code vient après.

## La maquette : le vrai site, pas une image

Pendant la fabrication, je crée le site depuis le projet. Il reste caché au client jusqu'à la
présentation. Ensuite, j'ouvre **l'aperçu** : le client navigue dans son vrai site, sur ordinateur
et sur téléphone, et fait ses remarques page par page. _(D-125)_

**L'administration, elle, reste fermée** jusqu'à la formation. Je saisis les contenus que le client
m'envoie. Il n'apprend l'outil qu'une fois, sur un site terminé, au lieu de le découvrir sur un
chantier qui bouge tous les jours. Seules exceptions : ses demandes et son agenda, dès que son site
en reçoit. _(D-144)_

Trois outils accompagnent cette phase.

- **Comparer des propositions dans le site lui-même.** Quand j'hésite entre plusieurs façons de
  présenter une section, je prépare des alternatives. Le client passe de l'une à l'autre sur place,
  dans son aperçu, et dit laquelle il préfère. À la validation, celle qu'il a choisie reste ; les
  autres sont gardées, cachées. Le visiteur du site en ligne ne voit jamais ce choix. _(D-143)_
- **Montrer son site à des proches.** Le client saisit une ou plusieurs adresses e-mail ; chaque
  proche reçoit un lien valable sept jours. Il voit le site, sans aucun bandeau de l'outil.
  _(D-173)_
- **« Je valide la maquette »**, en deux temps, avec une fenêtre qui explique ce que cela engage :
  la maquette est terminée, viennent la mise en ligne et la formation. L'accord est daté et
  nominatif, comme celui de la proposition.

## Voir ce que voit le client, sans prendre sa place

En visio, je dois voir exactement l'écran de mon client. La solution habituelle, « se connecter
en tant que », m'a semblé mauvaise : mes gestes lui seraient attribués, et ma propre session serait
remplacée dans tous mes onglets. _(D-132)_

La **vue client** s'ouvre dans un autre onglet, à une adresse à part, avec ses propres cookies. Je
reste moi-même : le serveur sait qui agit (moi) et par les yeux de qui (le client). Je vois ses
menus et ses textes. Les actions qui valent accord du client (accepter une proposition, valider la
maquette) restent visibles mais refusées par le serveur, avec le message « réservé au client ». Je
décris ici le principe ; le code de contrôle d'accès reste privé.

## Publier n'est pas ouvrir

Le jour de la première mise en ligne, j'ai séparé deux gestes que je croyais n'en faire qu'un.
**Publier** envoie le travail en production. **Ouvrir au public** décide qui le voit. _(D-148)_

Tant que le site n'est pas ouvert, il montre une page d'attente aux couleurs du client, n'est pas
référencé et refuse les nouvelles demandes. Pendant ce temps, je le teste pour de vrai, par une vue
de contrôle : paiement réel, e-mails réels, rendez-vous réels. Pour un public qui n'est pas
technicien, la page d'attente dit « De retour très vite » plutôt que « maintenance », un mot qui
fait penser à une panne.

## Les premiers sites en ligne

| Site                                                    | Activité                                        | Ouvert au public |
| ------------------------------------------------------- | ----------------------------------------------- | ---------------- |
| [Entre F'Âmes](https://www.entrefames.fr)               | massages, à Rodez ; bons cadeaux payés en ligne | 6 décembre 2026  |
| [Nathalie Bessettes](https://www.nathalie-bessettes.fr) | yoga et massages, autour de Rodez               | 19 décembre 2026 |

Un troisième site, pour une productrice de plantes aromatiques dans le Lot, est en fabrication ;
sa page d'attente est déjà sur son propre domaine. Ce sont mes sites de lancement : ils sont faits
avec l'outil, dans l'administration, comme le seront les suivants. Quand l'administration ne savait
pas encore faire quelque chose, je l'ai noté dans un ticket pour l'y ajouter ensuite.

## En étude, bientôt

| Quoi                                                                       | Quand (visé)          |
| -------------------------------------------------------------------------- | --------------------- |
| Proposition construite dans l'application (aujourd'hui, un PDF déposé)     | version 1, janv. 2027 |
| Acompte, délai de rétractation et démarrage anticipé suivis dans le projet | version 1, janv. 2027 |
| Signature électronique avancée                                             | plus tard             |
| Comparer des propositions sur une page entière, pas seulement une section  | selon le besoin       |
