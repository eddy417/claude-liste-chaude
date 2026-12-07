# Installation de la Liste chaude

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Liste chaude depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `liste-chaude`, enregistré dans son Claude. Quand il écrit « ajoute M. Roux à ma liste chaude, il a acheté le 12 mars », Claude l'ajoute ;
2. une tâche planifiée chaque vendredi : Claude repère les dates des 14 prochains jours (anniversaire d'achat ou de vente, fin de travaux, emménagement, anniversaire du client, nouvel an), prépare un message personnel par personne, **toujours en brouillon**, et lui envoie un récapitulatif ;
3. l'onglet `Liste chaude` de son Google Sheet « Mon fichier immobilier », avec une première liste (s'il est d'accord) tirée de ses ventes passées ou de son fichier ;
4. un premier passage fait tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-liste-chaude/main/modele/SKILL.md
- Exemple de liste et de passage du vendredi : https://raw.githubusercontent.com/eddy417/claude-liste-chaude/main/modele/exemple-liste-chaude.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, horaires, modèles, liens de « Mes fichiers »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et le lien de votre fichier immobilier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle de message, lien de « Mon fichier immobilier »), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature et son style.

Regarde ensuite ses autres skills :
- **`note-client`** : ses fiches clients (prénoms des enfants, nom du chien, dates clés) rendent les messages bien plus personnels. **S'il est installé**, lis-le et reprends les liens du dossier « Clients » et de « Mon fichier immobilier ». **S'il n'est pas installé**, conseille-le en une phrase : « Pour des messages vraiment personnels, installez aussi la Note client : vous dictez vos notes après chaque échange, et les dates clés arrivent toutes seules dans votre liste. Pour l'installer : Installe la Note client depuis https://github.com/eddy417/claude-note-client . » S'il préfère continuer sans, l'outil marchera avec l'onglet `Liste chaude` seul (colonne `Notes`).
- **`compromis`** : s'il est installé, chaque acte signé (rappel « Signature de l'acte » dans son agenda) ajoutera les acheteurs et les vendeurs à sa liste.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, on prépare votre liste de départ, puis on teste. Ça prend 15 minutes. »

Vérifie que tu as accès à :
- **Google Drive** (lire et remplir l'onglet `Liste chaude`, lire les fiches clients) ;
- **Gmail** (préparer les brouillons, vous envoyer le récapitulatif, retrouver vos ventes passées) ;
- **Google Agenda** (seulement si le skill `compromis` est installé).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil ou dans son skill `note-client`**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ce qu'il a déjà.** « Avez-vous déjà une liste de vos anciens clients ou de vos contacts à garder au chaud (fichier Excel, export de votre logiciel, carnet, liste pour les vœux) ? Et des messages types (anniversaire d'achat, vœux) ? Envoyez-les-moi ici : je m'en sers comme base. » S'il envoie une liste, tu la reprendras à l'étape 4, avec son accord. S'il n'a pas de messages types, dis-lui que tu écriras dans son style.
2. **Les événements suivis.** Montre la liste par défaut et demande s'il veut en ajouter ou en retirer :
   - anniversaire d'achat ou de vente (chaque année, à la date de l'acte) ;
   - emménagement ou déménagement ;
   - fin de travaux ;
   - naissance (juste un rappel pour prendre des nouvelles, pas de message préparé) ;
   - anniversaire du client, s'il est connu (chaque année).
3. **Les vœux.** « Pour la nouvelle année, je prépare des vœux personnels pour chaque personne de votre liste ? » (oui)
4. **La petite phrase.** « Dans ces messages, j'ajoute une phrase discrète pour rappeler que vous êtes là ? Par exemple : "Et si vous ou un proche avez un projet immobilier, je suis là." » (oui, seulement dans les anniversaires d'achat ou de vente et les vœux ; jamais pour un anniversaire ou une naissance)
5. **Sa liste de départ.** « Je peux chercher dans vos mails des 3 dernières années les ventes signées chez le notaire, et vous proposer la liste des acheteurs et vendeurs avec la date de l'acte. Je n'ajoute rien sans votre accord. Je cherche ? » (oui)
6. **Le jour et l'heure.** « Quel jour et à quelle heure je prépare les messages ? » (le vendredi à 9h : les messages des 2 semaines suivantes sont prêts avant le week-end)

Dis-lui aussi, sans le demander : « Les messages sont toujours en brouillon. Vous les relisez et les envoyez le bon jour : vous gardez la main. »

Regarde aussi, sans lui demander, où est « Mon fichier immobilier » : dans son profil (« Mes fichiers »), dans son skill `note-client`, puis dans son Drive. S'il n'existe pas, dis-lui que tu vas le créer à la racine de son Drive avec un onglet `Liste chaude`, que ses autres outils Claude utiliseront aussi.

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Si « Mon fichier immobilier » n'existe pas, crée ce Google Sheet à la racine de son Drive. Ajoute l'onglet `Liste chaude` s'il manque, avec exactement ces colonnes :
   `Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes`
   Ne touche pas aux autres onglets. Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien.
2. Lis le modèle `modele/SKILL.md` (adresse plus haut).
3. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER}}` : le lien de « Mon fichier immobilier » ;
   - `{{LIEN_CLIENTS}}` : le lien du dossier « Clients » (pris dans le skill `note-client`) ;
   - `{{EVENEMENTS}}` : les événements retenus, en liste, en précisant pour chacun s'il revient chaque année ;
   - `{{PHRASE_COMMERCIALE}}` : s'il en veut une, « Dans les messages [d'anniversaire d'achat ou de vente et les vœux], ajoute à la fin cette phrase, une seule fois : "[sa phrase]" » ; sinon « Pas de phrase commerciale. » ;
   - `{{MODELES_MESSAGES}}` : ses messages types s'il en a envoyé (copiés en entier, noms remplacés par des crochets), sinon « aucun : écris dans son style ».

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_NOTE_CLIENT` si le skill `note-client` est installé, `SI_COMPROMIS` si le skill `compromis` est installé, `SI_VOEUX` s'il veut les vœux. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
4. Crée le dossier `liste-chaude/` avec ce `SKILL.md` à l'intérieur. S'il t'a envoyé des messages types en fichier, copie-les dans `liste-chaude/modeles/`.
5. Fais-en une archive `liste-chaude.zip` dont le dossier `liste-chaude/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
6. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
7. Attends qu'il te confirme que c'est fait.

## Étape 4 : sa liste de départ, puis un test

### Sa liste de départ (avec son accord)

Fais seulement ce qu'il a accepté aux questions 1 et 5.

- **Son fichier** (question 1) : lis-le et reprends chaque personne avec ce que tu trouves : nom, mail, téléphone, relation, date clé, événement.
- **Ses ventes passées** (question 5) : cherche dans Gmail, sur les 3 dernières années, les mails qui montrent une vente signée chez le notaire : « acte authentique », « signature de l'acte », « attestation de vente », « remise des clés », « félicitations pour votre acquisition », mails des notaires avec une date de signature. Pour chaque vente, relève le bien, la date de l'acte, les acheteurs et les vendeurs, leur mail et leur téléphone s'ils apparaissent. Si le skill `compromis` est installé, regarde aussi dans son agenda les rappels `🏠 Compromis – … – Signature de l'acte` passés.

Montre-lui un tableau : nom, relation, événement, date, mail, téléphone, d'où vient l'info. Écris « à confirmer » pour une date incertaine. Demande : « J'ajoute ces [nombre] personnes à votre liste chaude ? Dites-moi celles à retirer. » **N'ajoute rien avant son accord.** Puis ajoute les lignes validées dans l'onglet `Liste chaude`, sans doublon.

Tu n'écris à aucune de ces personnes pendant cette étape.

### Tester

Lance son skill (partie A) maintenant. Si rien ne tombe dans les 14 prochains jours, prends la prochaine date de la liste et prépare son message (partie D). Montre-lui les brouillons et le récapitulatif. Demande-lui si le ton lui convient. Rappelle-lui de supprimer lui-même les brouillons de test qu'il ne veut pas envoyer.

Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : les dates à fêter arrivent sans prévenir. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Liste chaude
- **Quand :** chaque [jour choisi] à [heure choisie] (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill liste-chaude : fais le passage de la semaine sur ma liste chaude. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Au premier envoi du récapitulatif, Claude lui demandera l'autorisation. Dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord. Les messages aux clients, eux, restent toujours en brouillon.

## Étape 6 : conclure

Termine par un message court, avec les phrases à retenir :
- chaque [jour] à [heure], les messages des 14 prochains jours sont prêts en brouillon, et il reçoit un récapitulatif avec le jour où envoyer chacun ;
- « ajoute M. Roux à ma liste chaude, il a acheté le 12 mars » ;
- « qui je dois contacter ces prochains jours ? » ;
- « prépare un message pour Mme Roux » ;
- astuce : dans Gmail, la flèche à côté de **Envoyer** permet de **programmer l'envoi** au bon jour ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « liste-chaude », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute les anniversaires de mariage », « plus de phrase commerciale »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

Si le lien de « Mon fichier immobilier » n'est pas encore dans son profil, propose-lui de l'y ajouter.

## Règles

- Tu n'envoies jamais un message à un client : tout est en brouillon. Le seul mail envoyé est le récapitulatif au conseiller.
- Tu n'ajoutes personne à la liste sans son accord pendant l'installation.
- Tu ne supprimes rien, tu ne partages aucun fichier.
- Ne recopie aucune donnée des clients en dehors de l'onglet `Liste chaude` et des fiches clients.
- Si une étape échoue (connecteur, création du fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
