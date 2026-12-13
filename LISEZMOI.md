# PV Pêche — application installable (iPhone et Android)

Application de saisie des contrôles de pêche : connexion par identifiant et mot de passe, fiche en 5 étapes,
infractions classées par type avec recherche NATINF, photos, signature du contrevenant, numérotation automatique,
archives chiffrées avec recherche. La fiche se **génère en PDF ou en Word** et s'envoie **depuis votre propre messagerie**.

**Aucune donnée ne quitte le téléphone**, sauf quand vous partagez vous-même un document. Pas de serveur, pas de compte en ligne, pas d'envoi automatique.

## Contenu du dossier
`index.html` (l'application) · `sw.js` (fonctionnement hors connexion) · `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` (nom et icône).

## Mise en ligne avec GitHub (gratuit, environ 10 minutes)
1. Créez un compte sur **github.com**.
2. Créez un dépôt : bouton **New** (ou « + » > *New repository*). Nom : `pv-peche`. Choisissez **Public** (les pages gratuites de GitHub l'exigent).
   Ce dépôt ne contient **aucune donnée personnelle** : ni noms, ni adresses, ni fiches.
3. Dans le dépôt : **Add file** > **Upload files**. Faites glisser **les fichiers** de ce dossier (pas le fichier zip), puis **Commit changes**.
4. **Settings** > **Pages** > *Build and deployment* > *Source* : **Deploy from a branch** ; *Branch* : **main**, dossier **/ (root)** ; **Save**.
5. Attendez 1 à 2 minutes : GitHub affiche l'adresse de l'application, de la forme `https://VOTRE-NOM.github.io/pv-peche/`.

*Variante plus simple :* **Netlify Drop** permet de glisser-déposer le dossier et donne une adresse en quelques secondes.

## Installation sur les téléphones
- **iPhone (Safari obligatoire)** : ouvrez l'adresse, touchez **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
- **Android (Chrome)** : ouvrez l'adresse, menu **⋮**, puis **Installer l'application**.

Ouvrez l'application **une première fois avec du réseau** : elle se met alors en cache et fonctionne ensuite sans connexion.

## Première utilisation : votre accès
Au premier lancement, **créez votre identifiant et un mot de passe (10 caractères minimum)**. Ensuite, onglet **Réglages** : saisissez les noms des gardes (un par ligne) ; ils seront cochés par défaut.
À chaque ouverture, l'application demande l'identifiant et le mot de passe. Elle **se verrouille toute seule** après 5 minutes d'inactivité ou si vous quittez l'application plus de 2 minutes ; le bouton cadenas (en haut à droite) verrouille tout de suite.
Après 5 essais ratés, il faut attendre de plus en plus longtemps avant de réessayer.

## Utilisation
1. Onglet **Nouveau PV** : 5 étapes (agent verbalisateur, contrevenant, lieu et faits, reconnaissance et signature, document).
2. À l'étape **Lieu et faits**, vous pouvez renseigner le lieu à la main ou toucher **Utiliser la position GPS de ce téléphone** (le téléphone demande l'autorisation de localisation, et le GPS fonctionne sans réseau). Quand le GPS est utilisé, le lieu précis et la commune sont masqués et les coordonnées figurent dans le document. Le type de milieu, son nom et la catégorie piscicole restent à saisir (la catégorie propose aussi « échappe à la réglementation »).
   **Lieu précis et cartes automatiques :** après la mesure, si le téléphone a du réseau, l'application cherche toute seule la **commune** (service geo.api.gouv.fr), l'**adresse la plus proche** et le **lieu nommé le plus proche** (géocodage de la Géoplateforme de l'IGN, le service de cartes.gouv.fr), et fabrique **deux cartes** avec un repère rouge et une échelle : une vue rapprochée (environ 500 m de large) et une vue d'ensemble (environ 4 km), à partir du Plan IGN. Le cercle bleu autour du repère représente la précision du GPS. Tout cela est ajouté au document. Sans réseau, seules les coordonnées sont enregistrées ; le bouton **Compléter le lieu et la carte** permet de réessayer plus tard, avant de générer le document. Seules les coordonnées du lieu sont envoyées à ces services publics (aucun nom, aucune identité).
3. Toujours à cette étape, le bouton **Pré-rédiger le texte à partir de la fiche** (section Constatations) écrit un premier texte avec les éléments déjà saisis : date et heure en toutes lettres, gardes, lieu ou coordonnées GPS, identité, profession, justificatif, personne présente, infractions retenues. Les passages entre crochets restent à compléter. Ce texte **se met ensuite à jour tout seul** quand vous changez la fiche (date, lieu ou GPS, identité, infractions retenues…), **tant que vous ne l'avez pas modifié à la main**. Si vous passez à l'étape 4 sans texte, il est rédigé automatiquement. Si vous avez déjà modifié le texte, l'application demande confirmation avant de le remplacer par un nouveau brouillon. **La fin du texte est ajoutée automatiquement au document au moment de sa génération**, à partir des choix de l'étape 4 : le pêcheur reconnaît ou conteste les faits (ou ne fait aucune déclaration), ses déclarations, le refus de signer ou la signature, les photos, et l'heure du PV. Cette fin n'est donc jamais figée dans le texte que vous modifiez, et elle est toujours à jour. La position du pêcheur est « À préciser » par défaut : tant que vous n'avez pas choisi, une mention entre crochets vous le rappelle dans le document.
   **Heure du PV :** le champ « Heure à laquelle le PV est dressé » prend l'**heure réelle du téléphone** et se met à jour à chaque génération du document ; vous pouvez la corriger à la main (elle n'est alors plus modifiée). Si le document est généré un autre jour que celui des faits, la date de rédaction est indiquée à côté de l'heure.
4. Choisissez un **type d'infraction** : par exemple « Pêche sans carte » coche d'un coup ses 3 NATINF (vous pouvez en décocher). Vous pouvez aussi chercher par mot-clé ou par code : la recherche couvre **tous** les NATINF, y compris ceux qui ne figurent pas dans les types proposés (vente et commerce du poisson, obstacle au contrôle, exclusion d'une association, etc.). La liste complète n'est affichée que si vous choisissez un type ou tapez une recherche.
5. Étape **Document** : **Générer l'aperçu**, puis **Partager / enregistrer en PDF** (ou en Word). Le téléphone ouvre sa feuille de partage : choisissez **Mail**, **Gmail**, **Outlook**… ; le document est déjà en pièce jointe, vous choisissez les destinataires. Sur ordinateur, le fichier est téléchargé.
6. À ce moment la fiche est **archivée** avec son numéro (`PV-2026-001`…), qui ne change plus et n'est jamais réutilisé.
7. Onglet **Archives** : recherche par n° de PV, nom, prénom ou date de naissance ; on peut y repartager le PDF ou le Word.

## Icône de l'application
L'icône (logo « Police de la pêche – PV GPP87 ») est fournie en quatre tailles : `apple-touch-icon.png` (iPhone), `icon-192.png` et `icon-512.png` (Android, coins arrondis transparents) et `icon-maskable-512.png` (Android, version adaptée aux icônes rondes ou carrées arrondies).
**Pour voir la nouvelle icône sur un téléphone où l'application est déjà installée** : mettez à jour les fichiers sur GitHub, puis supprimez l'icône de l'écran d'accueil et réinstallez l'application (l'iPhone garde l'ancienne icône tant qu'on ne la réinstalle pas ; Android la met souvent à jour seul).
**Attention :** supprimer l'application de l'écran d'accueil peut effacer ses données, archives comprises. Avant de le faire, vérifiez que tous vos PV ont bien été envoyés par e-mail.

## Saisie de matériel (onglet « Saisie »)
L'onglet **Saisie** sert à rédiger le procès-verbal de saisie du matériel de pêche. Deux façons de commencer :
- **Partir d'un PV déjà fait** : l'application cherche dans vos archives (par n° de PV, nom, prénom ou date de naissance) et reprend l'identité du contrevenant ; le n° du PV est rappelé dans le document (« PV rattaché »).
- **Nouvelle saisie (formulaire vierge)** : tous les champs sont à remplir.

Dans les deux cas :
- **Chaque matériel est une fiche séparée** : bouton **+ Ajouter un matériel** pour en créer une, bouton **−** (en haut de la fiche) pour la retirer. Une fiche comprend le type (canne, moulinet, ligne, leurre, appât, épuisette, filet, nasse, hameçons, autre), la marque, le modèle, la référence ou n° de série, la quantité, une description, un n° de scellé, des observations et des photos.
- **Date et heure de la saisie** : l'heure réelle du téléphone est prise par défaut ; le bouton **Marquer l'heure actuelle** la remet à jour, et vous pouvez aussi la corriger à la main.
- Gardes présents, lieu (facultatif), destination du matériel (scellé, dépôt…), observations générales et **signature du contrevenant** (ou case « refuse de signer »).
- **Générer l'aperçu**, puis partager en **PDF** ou **Word** : le document est archivé sous un numéro propre (`SAI-2026-001`…) et apparaît dans l'onglet **Archives**, avec la même recherche que les PV (une étiquette « Saisie de matériel » les distingue).

À savoir : pour les PV archivés **avant** cette mise à jour, certaines informations d'identité (adresse, profession, justificatif…) sont reprises du contenu du PV : vérifiez-les dans le formulaire avant de générer. La liste des types de matériel est modifiable sur demande.

## Écran de connexion
L'écran de connexion affiche le logo de l'application et la mention « Powered by Paul COUTANCEAU – Tous droits réservés ». Le logo est le fichier `icon-512.png` : pour le changer, remplacez ce fichier (et les autres icônes).

## Numéros utiles
L'onglet **Numéros utiles** regroupe les numéros à joindre d'un geste (touchez un numéro pour appeler) :
- **Institutions** (numéros publics, fournis avec l'application) : standard de la FDAAPPMA87 (avec ses horaires), PM de Limoges (avec ses horaires), OFB Limoges.
- **Contacts de la brigade** : numéros de personnes, **saisis sur chaque téléphone** et enregistrés **chiffrés** dans l'application, jamais dans les fichiers publiés sur GitHub. Dépliez « Ajouter ou modifier les contacts » et saisissez un contact par ligne, au format `Nom | numéro | précision (facultatif)`, puis **Enregistrer les contacts**. Ils sont protégés par la connexion comme les archives.
Pourquoi ce choix : le dépôt GitHub est public (offre gratuite) ; y écrire les numéros de téléphone de personnes les rendrait visibles de tous. Si votre dépôt est privé ou si les personnes concernées sont d'accord, ces numéros peuvent être intégrés directement à l'application.

## Échanger des fiches avec un autre utilisateur
Pour qu'un collègue enregistre les mêmes fiches (PV ou saisies) dans son application :

**Envoyer**
1. Onglet **Archives** : touchez **Sélectionner**, touchez les fiches voulues (ou **Tout sélectionner**), puis **Envoyer la sélection à un autre utilisateur**. Pour une seule fiche : ouvrez-la et touchez **Envoyer à un autre utilisateur**.
2. Choisissez un **mot de passe d'échange** (8 caractères minimum) et confirmez-le. Vous pouvez décocher « photos et cartes » pour alléger le fichier.
3. **Créer le fichier**, puis **Partager le fichier** : le téléphone propose Mail, Messages, WhatsApp, AirDrop, etc.
4. **Communiquez le mot de passe par un autre moyen** (appel, SMS), jamais avec le fichier.

**Recevoir**
1. Enregistrez le fichier reçu (`.pvpeche`) sur le téléphone (sur iPhone : dans l'application *Fichiers*).
2. Onglet **Archives** > **Importer un fichier** : choisissez le fichier, saisissez le mot de passe d'échange, **Importer**.
3. Les fiches s'ajoutent à vos archives avec la mention « reçu de … » (l'identifiant de l'expéditeur). Elles **ne remplacent rien** : si une fiche reçue porte le même numéro qu'une des vôtres (la numérotation est propre à chaque téléphone), les deux sont conservées. Importer deux fois le même fichier n'ajoute rien de plus. **Votre numérotation n'est pas modifiée** par les fiches reçues.
4. Les fiches reçues se consultent, se partagent en PDF ou Word, peuvent servir de base à une saisie de matériel, et se renvoient comme les vôtres.

**Sécurité** : le fichier est **chiffré** (AES-256, clé dérivée du mot de passe d'échange). Sans ce mot de passe il est illisible. Il contient les fiches choisies, avec identités, signatures et photos, mais ni vos réglages ni votre mot de passe de connexion. À la réception, le contenu est vérifié et nettoyé avant d'être enregistré (images externes et éléments inconnus refusés).
**Données personnelles** : n'envoyez qu'à des personnes habilitées (à valider avec la fédération). Le fichier reste dans la messagerie et dans les téléchargements des deux téléphones : supprimez-le une fois l'import fait.

Limites : certaines messageries refusent l'extension `.pvpeche` ou les fichiers volumineux (décochez alors les photos) ; l'échange est manuel et ponctuel, il n'y a pas de synchronisation automatique ; les deux utilisateurs doivent avoir une version de l'application qui contient cette fonction.

## Mettre à jour l'application
Dans le dépôt GitHub, remplacez `index.html` (bouton *Upload files*) et changez le numéro de version en tête de `sw.js` (par exemple `pvpeche-v9` → `pvpeche-v10`).
Les téléphones récupèrent la mise à jour à l'ouverture suivante avec du réseau (parfois la deuxième).

## Sécurité et données personnelles : ce que fait (et ne fait pas) la connexion
- Le mot de passe sert à **chiffrer les archives** stockées dans le téléphone (chiffrement AES-256, clé dérivée du mot de passe). Sans lui, les fiches sont illisibles, même avec le téléphone en main. Le mot de passe n'est **jamais envoyé nulle part**.
- **Mot de passe perdu = archives perdues** : il n'existe aucun moyen de le récupérer. L'écran de connexion propose seulement de tout effacer et de recommencer.
- C'est une connexion **propre à chaque téléphone**, pas un compte central : elle n'empêche pas quelqu'un d'ouvrir l'adresse publique de l'application et de créer son propre accès, mais il n'y trouvera aucune de vos données. Pour **réserver l'accès au site lui-même** à des personnes identifiées, il faudrait un service d'authentification devant le site (par exemple Cloudflare Access) : à étudier si besoin.
- Les fiches ne sont **ni sauvegardées ni synchronisées** : téléphone perdu, réinitialisé ou données du navigateur effacées = archives perdues. Le PDF ou le Word envoyé depuis votre messagerie est la **copie de référence** : mettez une adresse de la fédération en destinataire.
- Les fichiers PDF/Word partagés contiennent des données nominatives (non chiffrés) : n'utilisez que des adresses validées avec la fédération.
- Verrouillez aussi le téléphone par code ou biométrie.

## À vérifier avant usage
- **Liste des infractions (NATINF)** : issue d'un guide de l'Agence française pour la biodiversité arrêté à début 2017 ; des codes ont pu changer. Contrôlez sur natinf.fr.
- **Arrêté municipal** : l'application propose le NATINF 6032 (violation d'un arrêté de police, article R.610-5 du code pénal), classé en **2ème classe**, d'après une réponse ministérielle de février 2025 qui indique que, depuis le décret du 15 février 2022, le non-respect d'un arrêté de police du maire est une contravention de 2ème classe (c'était la 1ère classe dans le guide de 2017). Le même texte indique que ces infractions ne sont pas toutes référencées par des NATINF spécifiques : si aucun code dédié n'existe, le guide recommande le code générique 99999. À confirmer auprès de la fédération ou du parquet.
- Les **types d'infraction** sont un classement de commodité ; seul « Pêche sans carte » (NATINF 7384, 20165, 20166, repris de votre PV exemple) coche plusieurs codes d'un coup. Les NATINF de défaut de présentation de la carte (21467, 21468), de vente et commerce du poisson, d'obstacle au contrôle, etc. ne figurent pas dans les types mais restent trouvables par la recherche.
- La formulation des libellés est abrégée ; seuls les trois premiers codes ont leurs textes « prévue par / réprimée par » complets.

## Limites connues
- **Cartes et lieu précis :** testés avec des services simulés, **pas contre les vrais serveurs** (mon environnement n'a pas accès au réseau). Si les cartes de l'IGN refusaient d'être utilisées par l'application (restriction technique des navigateurs), la commune et l'adresse s'afficheraient quand même mais les cartes seraient indisponibles : il suffit alors de le signaler, une source de secours existe (OpenStreetMap, volontairement désactivée pour n'utiliser que des services publics français).
- Testé dans un navigateur de test (connexion, verrouillage, types d'infraction, recherche, signature, photos, archives chiffrées, PDF, Word, mode hors connexion), **pas sur de vrais iPhone et Android**. Sur iPhone, le partage doit être déclenché par un appui direct : si rien ne s'ouvre, réessayez.
- Pas de sauvegarde/export des archives, ni de changement de mot de passe (pour l'instant).
- Pas de publication dans l'App Store / Google Play (compte développeur payant et validation par Apple/Google, possible plus tard).
