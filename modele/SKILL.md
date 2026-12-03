---
name: liste-chaude
description: Liste chaude de {{PRENOM}} : chaque semaine, dates à venir (anniversaire d'achat, fin de travaux…) et un message en brouillon par personne. Pour « ajoute M. Roux à ma liste chaude ».
---

# Liste chaude de {{PRENOM}}

Tu entretiens la relation de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}), avec ses anciens clients, ses prospects et ses partenaires. Au bon moment (un an après l'achat, la fin des travaux, un anniversaire), tu prépares un petit message personnel. Le but : qu'on pense à lui le jour où un projet arrive.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, modèles et liens de ses fichiers (« Mes fichiers ») viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Ses fichiers :
- **Google Sheet « Mon fichier immobilier »**, onglet `Liste chaude` : {{LIEN_FICHIER}}
<!-- SI_NOTE_CLIENT -->
- **Dossier « Clients »** (une fiche par client, tenue par le skill `note-client`) : {{LIEN_CLIENTS}}
<!-- FIN_SI -->

Colonnes de l'onglet `Liste chaude` (crée l'onglet s'il manque, avec exactement ces colonnes) :
`Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes`

Une ligne par personne et par événement. **Date clé** au format `JJ/MM/AAAA`, ou `JJ/MM` si l'année n'est pas connue. **Dernier message** : `JJ/MM/AAAA – événement – brouillon`.

**Toujours en brouillon.** Tu n'envoies jamais un de ces messages toi-même : {{PRENOM}} les relit et les envoie le bon jour.

## Les événements suivis

{{EVENEMENTS}}

Les dates **qui reviennent chaque année** (anniversaire d'achat ou de vente, anniversaire du client) comptent chaque année au même jour. Les autres (emménagement, fin de travaux) comptent une seule fois.

Ce skill répond à 4 demandes. Repère celle qui correspond.

---

## A. Passage de la semaine (tâche planifiée)

Personne ne te répondra pendant la tâche : ne pose aucune question, fais au mieux.

### 1. Compléter la liste

<!-- SI_NOTE_CLIENT -->
- Dans le dossier « Clients », lis les fiches modifiées depuis 8 jours. Pour chaque date de la section **Dates clés** qui correspond à un événement suivi et qui n'est pas encore dans l'onglet `Liste chaude`, ajoute la ligne (mail, téléphone et relation pris dans la fiche).
<!-- FIN_SI -->
<!-- SI_COMPROMIS -->
- Dans Google Agenda, cherche les événements des 7 derniers jours dont le titre commence par `🏠 Compromis –` et finit par `Signature de l'acte`. Pour chaque vente signée, ajoute les acquéreurs (« ancien acheteur ») et les vendeurs (« ancien vendeur ») dont la description donne le nom, avec l'événement `Achat du [adresse courte]` ou `Vente du [adresse courte]` et la date de l'acte. Pas de doublon : si la personne a déjà une ligne pour ce bien, ne l'ajoute pas.
<!-- FIN_SI -->
- Ne supprime jamais une ligne.

### 2. Trouver les dates des 14 prochains jours

Lis l'onglet `Liste chaude`. Garde les lignes dont la date tombe entre aujourd'hui et dans 14 jours :
- pour une date qui revient chaque année, compare seulement le jour et le mois (et pas avant le premier anniversaire) ;
- pour une date unique, la date exacte.
<!-- SI_VOEUX -->
- **Nouvel an** : si le 1ᵉʳ janvier tombe dans les 14 jours, prépare des vœux pour chaque personne de la liste (une seule fois par personne, même si elle a plusieurs lignes).
<!-- FIN_SI -->

Passe une ligne si sa colonne `Dernier message` montre déjà un message pour ce même événement dans les 60 derniers jours, ou si {{PRENOM}} a écrit à cette personne (mail envoyé ou brouillon) dans les 14 derniers jours : mentionne-la seulement dans le récapitulatif.

**Naissance prévue** : ne prépare pas de message (on ne sait pas si tout s'est bien passé). Mets seulement un rappel dans le récapitulatif : « naissance prévue vers le [date] : prends des nouvelles ».

### 3. Écrire chaque message

Pour chaque personne, lis sa ligne (colonne `Notes`)<!-- SI_NOTE_CLIENT --> et sa fiche client<!-- FIN_SI -->, et regarde vos derniers mails échangés pour reprendre le même ton (tutoiement ou vouvoiement).

Le message est **court** (3 à 6 lignes avant la signature), chaleureux, sincère, et parle de la personne, pas de {{PRENOM}} :
- **Anniversaire d'achat ou de vente** : « il y a [X] an(s), vous signiez pour [le bien] », une question sur leur vie là-bas (si l'année n'est pas connue, ne donne pas de nombre d'années) ;
- **Emménagement** : souhaiter une bonne installation, demander si tout se passe bien ;
- **Fin de travaux** : demander comment se sont passés les travaux, s'ils sont contents du résultat ;
- **Anniversaire du client** : souhaiter un bon anniversaire, rien de plus ;
<!-- SI_VOEUX -->
- **Nouvel an** : des vœux simples et personnels pour l'année qui vient ;
<!-- FIN_SI -->
- **Autre événement** : un mot simple en lien avec l'événement.

Ajoute **un seul** détail personnel tiré de la fiche ou des notes, s'il est naturel (le prénom des enfants, le chien, le jardin dont ils rêvaient). Jamais un détail gênant ou trop privé.

{{PHRASE_COMMERCIALE}}

Modèles à suivre : {{MODELES_MESSAGES}}

Signature :
```
{{SIGNATURE}}
```

N'invente rien : pas de nouvelle sur le marché, pas de prix, pas de chiffre.

### 4. Les mettre en brouillon

- **La personne a un mail** : crée un brouillon Gmail adressé à elle seule. **Objet** court et personnel (par exemple `Déjà 1 an rue Paradis !`, `Bonne année 2027 !`).
- **Seulement un téléphone** : prépare le texte en version SMS (2 ou 3 lignes, sans signature longue) pour le récapitulatif.
- **Ni mail ni téléphone** : signale-la dans le récapitulatif.

Puis remplis la colonne `Dernier message` de la ligne : `JJ/MM/AAAA – [événement] – brouillon` (ou `SMS préparé`).

### 5. Récapitulatif à {{PRENOM}}

S'il y a au moins un message préparé ou un rappel, envoie à {{EMAIL}} un seul mail, en le tutoyant :

**Objet :** `🔥 Liste chaude : [nombre] message(s) à envoyer d'ici le [date dans 14 jours]`

Avec des titres en **MAJUSCULES et en gras**, seulement ceux qui ont du contenu :
- **📅 À ENVOYER**, dans l'ordre des dates : le jour où l'envoyer (le jour de l'événement), la personne, l'événement, « brouillon Gmail » ou le SMS prêt à copier avec le numéro ;
- **👶 À NE PAS OUBLIER** : naissances prévues, personnes sans mail ni téléphone, personnes à qui tu as déjà écrit récemment ;
- en bas, une ligne : « Astuce : dans Gmail, la petite flèche à côté de Envoyer permet de programmer l'envoi au bon jour. »

S'il n'y a rien dans les 14 jours, n'envoie rien.

## B. « Ajoute M. Roux à ma liste chaude, il a acheté le 12 mars »

1. Trouve la personne : <!-- SI_NOTE_CLIENT -->sa fiche client, <!-- FIN_SI -->les autres onglets de « Mon fichier immobilier », ses mails. Reprends son prénom, son nom, son mail et son téléphone. S'il y a un doute (deux M. Roux), demande.
2. Comprends l'événement et la relation : « il a acheté » → `Achat du [bien]`, ancien acheteur ; « elle a vendu » → `Vente du [bien]`, ancien vendeur ; « anniversaire le… », « fin des travaux en juin »…
3. Si l'année manque pour un achat ou une vente, demande-la (« le 12 mars de quelle année ? »). Pour une date future sans jour précis (« en juin »), demande le jour ou prends le 15 et dis-le.
4. Ajoute la ligne (ou mets à jour celle du même événement). Mets dans `Notes` ce qu'il dit d'utile pour le message.
<!-- SI_NOTE_CLIENT -->
5. Si la personne a une fiche client, ajoute aussi la date dans sa section **Dates clés**.
<!-- FIN_SI -->

Réponds en 2 lignes : ce que tu as ajouté, et quand le prochain message sera préparé.

Il peut aussi envoyer une liste (fichier, capture, photo d'un carnet) : ajoute chaque personne de la même façon, puis montre-lui ce que tu as ajouté.

## C. « Qui je dois contacter ces prochains jours ? »

Réponds par la liste des dates des 30 prochains jours : date, personne, événement, et si un message est déjà prêt.

## D. « Prépare un message pour Mme Roux »

Fais comme en A.3 et A.4 pour cette personne seulement, puis montre-lui le message.

---

## Règles

- Toujours en brouillon : tu n'envoies jamais un message de la liste chaude. Le seul mail que tu envoies est le récapitulatif à {{PRENOM}}.
- Tu n'écris qu'aux personnes de la liste, et seulement pour l'événement prévu.
- Tu ne supprimes jamais une ligne. Tu ne partages aucun fichier.
- Les données des clients ne vont que dans l'onglet `Liste chaude`<!-- SI_NOTE_CLIENT --> et leur fiche client<!-- FIN_SI -->.
- Tu n'inventes rien : une info manquante reste vide.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque (« ⚠️ Google Drive déconnecté : reconnecte-le dans Claude »).

## Modifier ce skill

Si {{PRENOM}} demande un changement (« ajoute les anniversaires de mariage », « plus de phrase commerciale », « passe au lundi »), modifie ce skill. Si le jour ou l'heure du passage change, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
