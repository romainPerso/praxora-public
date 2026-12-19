# Ce que savent faire les sites

> **In English** — The features that real client sites asked for between November and December
> 2026, and how each was designed. Online payment is a module with one adapter per provider
> (Stripe first, with the hosted checkout page, so no card data ever touches the platform; the
> client enters their own keys). Gift vouchers and promo codes are sold through it. Online booking
> always ends with a written email. The client admin gets one section per site feature (Requests,
> Appointments, Sales), never one per client. A background video is a site medium like a photo,
> prepared by hand and served with byte ranges, with an AV1 version for large screens after a
> measured test. Customer reviews are typed in by the client rather than synced from Google, with
> the legal notice next to them. For a practitioner without premises, the site declares a service
> area instead of an address.

_État au 19 décembre 2026. Chaque fonction décrite au présent est en ligne sur au moins un site
réel ; le reste est repris en fin de page. Les décisions citées (D-xxx) sont celles du projet._

Jusqu'en novembre, les fonctions des sites venaient des démos : je les imaginais pour un métier
fictif. Depuis, elles viennent de vraies clientes, avec une date en face. Une praticienne en
massages voulait vendre des bons cadeaux pour Noël ; c'est ce qui a fait arriver le paiement en
ligne avant la boutique. Chaque fonction reste pourtant écrite pour tous les métiers : un bon
cadeau sert aussi bien un restaurant qu'un atelier de poterie.

## Le paiement en ligne, sans toucher à une carte bancaire

Mes commerces fictifs vendaient sans paiement en ligne (voir [Commerces](commerces.md)). Pour les
bons cadeaux, il fallait encaisser. _(D-119, D-135)_

- **Un module, pas un bloc.** Le paiement n'a pas d'écran à lui. Les blocs qui font payer
  l'appellent, et chaque prestataire a son adaptateur. Le premier est Stripe, choisi par la
  cliente. C'est un écart assumé à mon principe « aucun service propriétaire », avec trois
  garde-fous : la page de paiement est celle de Stripe (aucune donnée de carte ne passe par la
  plateforme), les ventes et les bons restent dans ma base (donc dans l'export du site), et le
  prestataire peut être remplacé.
- **L'argent va directement au client.** Je ne prends aucune commission.
- **Un bon n'existe qu'une fois le paiement confirmé** par le prestataire, jamais sur le simple
  retour du navigateur de l'acheteur.
- **Le client saisit lui-même ses clés**, dans son administration. Au départ, c'est moi qui le
  faisais. Une clé de paiement est une information
  personnelle, qui ne doit pas transiter par mes e-mails. J'ai changé d'avis avant la première
  mise en ligne. Je vois seulement l'état de la liaison :
  le mode (test ou réel), la date de vérification, le dernier avis reçu de Stripe. C'est la preuve
  que tout fonctionne de bout en bout.
- **Le mode se lit dans la clé.** Une clé de test et une clé réelle cohabitent : l'aperçu utilise
  toujours la première, le site en ligne la seconde. Il n'y a donc pas de bouton « passer en
  réel » à oublier.

Sur ce module, les **bons cadeaux** se vendent en ligne, ou se notent quand ils sont vendus en
main propre ou offerts. Ils ont un QR code à l'impression et servent à régler un rendez-vous pris
en ligne. Les **codes promo** valent pour tout ce qui se vend sur le site.

## Une rubrique par fonction, jamais par client

Dans l'administration, une seule rubrique « Demandes » recevait tout : les messages du formulaire,
les rendez-vous, les bons achetés. Les bons, qui vivent un an, noyaient les messages qui attendent
une réponse. Et le paiement en ligne était rangé dans les réglages. _(D-145)_

La règle est devenue : **une rubrique naît d'une fonction du site**. Un formulaire ouvre
« Demandes », un agenda ouvre « Rendez-vous », et dès qu'une chose se vend par le site, « Ventes »
apparaît, avec ses onglets : bons cadeaux, codes promo, paiement en ligne. Une carte de restaurant
avec des prix n'ouvre pas « Ventes » : rien ne s'y vend en ligne.

« Demandes » est redevenue une boîte de réception. On y répond, puis la conversation continue
dans la messagerie habituelle du client ; l'administration garde le suivi (l'état, une note pour
soi), pas la conversation. J'avais d'abord voulu tout garder dans l'outil. En pratique, la réponse
partait par e-mail et le fil se cassait.

Les maquettes ont été critiquées écran par écran avant le code. Le premier lot passe d'un onglet à
l'autre sans recharger la page, avec une silhouette de chargement.

## Des rendez-vous qui finissent toujours par un écrit

Une praticienne prend ses rendez-vous en ligne : des massages de durées différentes, et ses
propres rendez-vous personnels qui bloquent des créneaux. J'ai écrit le module moi-même, sans
outil extérieur, pour qu'il parte avec l'export. _(D-130)_

La règle qui a le plus compté : **chaque changement se termine par un e-mail** à la personne,
quel que soit son auteur (la visiteuse, la praticienne, un appel téléphonique noté à la main). Un
rendez-vous confirmé, déplacé ou annulé laisse toujours une trace écrite. Quand la praticienne ne
peut pas assurer une séance, c'est une annulation de sa part : la visiteuse reçoit un lien pour
replacer son rendez-vous, valable trente jours.

Le premier essai m'a aussi appris à me méfier des mots. « Absence » ne disait pas qui était
absent, la visiteuse ou la praticienne. Le mot a disparu.

## Le compte d'acheteur, une habitude remise en question

En concevant la boutique d'une productrice qui vend à des particuliers et à des professionnels, je
me suis aperçu que je poussais mes clients vers des sites sans compte pour les acheteurs. Je
croyais leur rendre service. C'était surtout une habitude de concepteur, jamais remise en question.
_(D-134)_

J'ai pesé ce que le compte apporte (retrouver ses commandes, son carnet de plantes sur un autre
appareil) et ce qu'il coûte (un formulaire de plus, un mot de passe à oublier, des paniers
abandonnés quand il est obligatoire). La règle retenue :

- **le compte n'est jamais obligatoire**, on commande sans ;
- il est **proposé après la commande**, créé avec le nom et l'e-mail déjà saisis ;
- **pas de mot de passe** : on se connecte par un lien envoyé par e-mail ;
- **un seul compte par adresse**, avec un statut professionnel validé par le commerçant. Un
  professionnel achète pour lui dans la boutique et pour son entreprise dans l'espace
  professionnel, sans second compte.

Ces comptes sont rattachés au site et partent dans son export. Ils seront construits dans cet
ordre : l'espace professionnel d'abord, le compte des particuliers ensuite.

## Une vidéo de fond, mesurée avant d'être choisie

Une cliente avait une vidéo de son terrain filmée par drone : 2 minutes 40, en 1080p, près de
200 Mo. Sa maquette prévoyait un grand visuel animé en haut de l'accueil. _(D-159)_

- **Une vidéo est un média du site, comme une photo** : même stockage, même cloisonnement, et elle
  part avec l'export. Le serveur ne la convertit pas : j'ai écarté ffmpeg de l'image de production.
  Le fichier envoyé est un MP4 déjà préparé, de 8 Mo au plus, gardé tel quel.
- **La photo reste l'affiche.** Les visiteurs qui limitent les animations ou économisent leurs
  données ne chargent pas la vidéo. Un bouton Pause est toujours là (critère 2.2.2 des WCAG).
- **L'application sert la vidéo par plages d'octets.** Sans elles, Safari ne la lit pas.
- **La boucle ne coupe pas** : la fin se fond dans le début, au lieu d'un passage au noir à chaque
  tour.

Restait la netteté sur un grand écran. J'ai comparé avant de décider. À poids égal, un AV1 en
1080p n'était pas plus net qu'un H.264 en 720p : le gain de compression partait dans les pixels
supplémentaires. À 3,5 Mbit/s, il l'était nettement (6,6 Mo, contre environ 13 Mo pour un H.264 de
même rendu). Le grand visuel accepte donc une seconde source en AV1. Le navigateur la prend sur les
écrans d'au moins 900 pixels s'il sait la lire, sinon il garde le MP4 en 720p.

## Des avis clients, sans dépendre de Google

Une cliente voulait montrer ses avis Google sur son site. J'ai regardé les deux interfaces de
Google avant de dire non à la synchronisation. _(D-180)_

- l'API Places ne rend que cinq avis et interdit de les conserver ;
- l'API Business Profile demande un accès accordé par Google et une connexion au compte du client ;
- surtout, un avis malveillant s'afficherait en tête du site, sans que personne l'ait choisi.

Le client choisit donc ses avis et les saisit, avec leur note, leur date et leur source. Ils
partent dans l'export. Ils s'affichent dans une **frise** : des cartes courtes en rangée, celle du
milieu mise en avant, « Lire la suite » pour l'avis entier. La frise défile même sans JavaScript ;
un petit composant ajoute les flèches et les points. Elle ne défile jamais toute seule.

Le cadre légal, lu par un développeur (ce n'est pas un avis de juriste) : une mention près des
avis dit qu'ils sont choisis et qu'aucune procédure ne les contrôle. Elle ne s'affiche que si
chaque avis porte la case d'accord de son auteur. J'ai écarté l'expression « avis vérifiés », qui
obligerait à une vraie procédure de contrôle. Une note moyenne, si elle est affichée, est celle de
la source, avec sa date de relevé, jamais une moyenne calculée sur les avis choisis.

## Une professionnelle sans adresse

Ma première cliente enseigne le yoga dans plusieurs salles et établissements, et masse dans un
cabinet qui n'est pas à elle. Elle n'a pas de lieu. Les données structurées de son site (ce que
lisent les moteurs de recherche) ne donnent donc pas d'adresse, mais une **zone desservie** :
cinq villes, réglées pour son site.

La fiche Google et le site se partagent le travail. La fiche fait trouver ; le site donne les
détails que la fiche ne sait pas montrer (les salles, les horaires des cours). Pour qu'elle puisse
reprendre ses actualités sur sa fiche, chaque actualité en ligne a maintenant un bouton « Copier
l'adresse ». Un guide de quatre pages l'accompagne pour créer sa fiche, pas à pas.

## En étude, bientôt

| Quoi                                                                     | Quand (visé)          |
| ------------------------------------------------------------------------ | --------------------- |
| Comptes d'acheteur : espace professionnel, puis particuliers             | à venir               |
| « Ce que vous vendez » : services et produits dans une seule liste       | à venir               |
| Panier payé en ligne pour la boutique, sur le même module de paiement    | version 2, févr. 2027 |
| Rendez-vous décrits par des modèles de métier (intervention à domicile…) | avec un vrai client   |
| Bloc vidéo avec son et commandes, dans le corps d'une page               | plus tard             |
| Guides de fiche Google en modèles (sans lieu, avec lieu, audit)          | à venir               |
