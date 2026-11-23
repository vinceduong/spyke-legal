---
title: Politique de confidentialité
---

# Politique de confidentialité

Dernière mise à jour : 21 novembre 2026

Spyke est une application de suivi d'entraînement éditée par Vincent Duong (éditeur indépendant). Cette politique décrit quelles données sont collectées quand tu utilises Spyke, pourquoi, et quels sont tes droits. Pour toute question : spyke.training@gmail.com.

## L'essentiel

- Spyke fonctionne d'abord sur ton appareil : ton historique, tes programmes, tes photos et vidéos sont stockés localement sur ton téléphone. Tes vidéos d'entraînement peuvent aussi être sauvegardées en ligne, et celles que tu gardes dans le cloud quittent ensuite ton téléphone (voir plus bas).
- Un compte est requis pour sauvegarder ta progression en ligne et la retrouver sur un autre téléphone.
- Aucune publicité ni revente de données. Une mesure d'utilisation facultative est proposée aux adultes, désactivée tant que tu n'as pas accepté.
- Quand l'application rencontre une erreur, un rapport technique est envoyé pour nous aider à la corriger (détails plus bas).
- Tu peux écrire à l'équipe, joindre des photos ou des vidéos et répondre à des questionnaires. L'équipe utilise Claude, un assistant d'IA, pour lire, traduire et comprendre tes messages.
- Tu peux supprimer ton compte et ta sauvegarde en ligne à tout moment, directement dans l'application.

## Données collectées

Quand tu crées ton compte, selon le service de connexion choisi :

- Avec Sign in with Apple (sur iPhone) : ton adresse e-mail (ou l'adresse relais fournie par Apple si tu choisis « Masquer mon adresse e-mail »), et ton nom si tu acceptes de le partager au moment de la connexion.
- Avec Google (sur iPhone et Android) : ton adresse e-mail, ton nom et le lien vers ta photo de profil Google, transmis par Google au moment de la connexion.
- Dans les deux cas, l'identifiant de compte fourni par Apple ou Google, qui permet de te reconnaître à chaque connexion.

Quand ta sauvegarde en ligne est réalisée :

- Le contenu de ta base de données Spyke : historique d'entraînement, programmes, notes, données cardio, et profil (sexe et poids de corps, utilisés pour personnaliser l'application).
- Tes préférences d'application (langue, unités, réglages du coach vocal, préférences vidéo et stockage).
- Des métadonnées techniques : un identifiant aléatoire propre à l'installation (pour coordonner les sauvegardes entre tes appareils), le nom de ton appareil tel que fourni par le système (affiché si ton compte est utilisé sur un autre appareil), la version de l'application et la taille de la sauvegarde.

Le poids de corps et l'historique d'entraînement sont des données de bien-être. En créant ton compte, tu consens à ce qu'elles soient incluses dans ta sauvegarde en ligne. Tu peux retirer ce consentement à tout moment en supprimant ton compte.

Quand la sauvegarde cloud des vidéos est active (activée par défaut, désactivable dans Réglages/Paramètres → Vidéos) :

- Les fichiers vidéo de tes records (tes meilleures performances) et leurs vignettes, envoyés automatiquement.
- Les vidéos et les clips que tu gardes dans le cloud, au tri des vidéos ou avec le bouton cloud, et leurs vignettes.
- Le nom de fichier et la taille de chaque fichier envoyé.

100 Go sont inclus dans ton compte. Une vidéo gardée dans le cloud quitte ton téléphone une fois envoyée, au plus tôt à la fin du délai de tri que tu choisis (7 jours par défaut, réglable dans Réglages/Paramètres → Vidéos), ou tout de suite si tu la supprimes du téléphone seulement. Elle n'existe alors plus que dans le cloud, d'où elle se lit et se télécharge à la demande, sauf si tu choisis de la garder sur le téléphone.

Quand l'application rencontre une erreur (plantage, erreur d'affichage ou échec d'une opération) :

- Un rapport technique : le message et la trace de l'erreur, le type d'écran affiché à ce moment-là, le fait que l'erreur ait fermé l'application ou non, la version de l'application, le système et le modèle de l'appareil, ainsi que la date et l'heure de l'erreur.
- Le message et la trace décrivent le code en cause, mais peuvent contenir des éléments techniques propres à ton appareil, par exemple le chemin d'un fichier ou un identifiant interne.
- Selon la version installée, les rapports partent vers Supabase après connexion et sont rattachés au compte, ou vers Sentry dès qu'une connexion réseau est disponible, même sans compte Spyke. Nous n'ajoutons aux rapports Sentry ni identifiant de compte, ni nom, ni e-mail, ni données d'entraînement. Aucun enregistrement d'écran ou de session n'est activé. Les rapports Supabase déjà en attente sur l'appareil continuent à être envoyés après connexion.

## Écrire à l'équipe et répondre aux questionnaires

Quand tu écris à l'équipe depuis l'app, tes messages, les photos et vidéos que tu choisis de joindre, ainsi que la version de l'app, la langue, le modèle et le système de ton téléphone sont associés à ton compte. L'équipe utilise ces informations pour te répondre et améliorer Spyke. Pour comprendre ta demande, elle peut aussi consulter le contexte de ton compte, comme ton abonnement, l'état de ta sauvegarde et l'espace utilisé par tes vidéos dans le cloud.

Si tu fais partie des testeurs internes de Spyke, l'équipe peut aussi t'écrire en premier dans cette conversation, par exemple pour t'expliquer ce qui change dans une version de test.

Si tu réponds à un questionnaire, tes choix, ton texte libre facultatif, la langue, la version de l'app et la plateforme sont enregistrés avec ton compte. Le texte libre que tu ajoutes est aussi envoyé comme message dans la conversation.

Quand ton téléphone s'inscrit auprès de notre serveur pour les notifications, le service de notifications Expo reçoit le jeton natif de ton téléphone (APNs sur iPhone, FCM sur Android) et un identifiant d'installation. Nous enregistrons le jeton renvoyé par Expo, lié à ton compte, avec la plateforme, la langue et la version de l'app. Pour une notification de réponse ou d'envoi groupé aux testeurs internes, Expo reçoit ce jeton, la signature affichée du membre de l'équipe et le début du message. Expo transmet la notification au service d'Apple ou de Google selon ton téléphone. Tu peux retirer la permission dans les réglages de ton téléphone. L'app révoque l'inscription auprès de notre serveur dès qu'elle constate ce retrait et peut joindre le serveur. Si l'inscription automatique gérée par Expo Notifications est déjà active, elle peut encore transmettre le jeton natif (APNs sur iPhone, FCM sur Android) et l'identifiant d'installation à Expo lors d'une actualisation après ce retrait.

Pour lire, traduire et comprendre tes messages, l'équipe s'aide de Claude, un assistant d'intelligence artificielle édité par Anthropic. Nous lui transmettons le texte de tes messages et leurs traductions, tes photos, quelques images tirées de tes vidéos, tes réponses aux questionnaires et un résumé de ton compte et de ton activité dans l'app, jamais ton adresse e-mail. Il ne répond jamais à ta place : chaque réponse est relue et envoyée par un membre de l'équipe. Les échanges avec l'assistant sont effacés des ordinateurs de l'équipe 30 jours après leur dernière utilisation ; les photos et vidéos téléchargées pour lui sont effacées après usage, au plus tard 24 heures après.

L'adresse e-mail du compte est retirée du contexte. Le masquage des adresses e-mail détectées s'applique au texte transmis. Une adresse visible sur une capture d'écran, une photo jointe ou une image tirée d'une vidéo peut donc parvenir à l'assistant.

L'équipe peut reprendre une analyse depuis l'historique local de Claude Code. Les téléchargements temporaires incluent les pièces jointes ouvertes depuis le terminal. Les fichiers sont nettoyés après usage et par une purge qui passe toutes les 30 minutes sur les Mac de l'équipe et reprend au réveil si le Mac était en veille. La purge traite les fichiers qui ont franchi le seuil à son passage. Claude Code nettoie son historique au lancement, selon la date de dernière utilisation de la session.

## Ce qui reste sur ton appareil

- Tes photos de séance restent sur ton téléphone, sauf si tu choisis de les joindre à un message à l'équipe. La sauvegarde de la base de données contient leurs noms de fichiers.
- Tes clips montés ne sont sauvegardés dans le cloud que si tu les y gardes (au tri des vidéos ou avec le bouton cloud). Ils ne sont jamais envoyés automatiquement. Tu peux aussi choisir de les joindre à un message à l'équipe.
- Tes vidéos d'entraînement sont envoyées dans le cadre de la sauvegarde cloud décrite plus haut ou si tu choisis de les joindre à un message à l'équipe. Tu peux retirer une copie cloud fichier par fichier ou désactiver la sauvegarde dans Réglages/Paramètres → Vidéos. Les copies déjà dans le cloud restent jusqu'à leur retrait ou à la suppression de ton compte.
- Spyke n'intègre aucun SDK publicitaire et ne dépose aucun cookie.

## Mesure d'utilisation facultative

À l'ouverture de l'app, après la connexion et avant le profil pour un nouveau compte, nous te proposons d'accepter ou de refuser la mesure d'utilisation avec PostHog si tu n'as pas encore répondu sur cet appareil. Accepter signifie déclarer avoir au moins 18 ans et consentir explicitement à cette mesure. Ton choix est mémorisé et reste modifiable dans Réglages/Paramètres → Application → Améliorer Spyke. Tu peux utiliser toutes les fonctionnalités sans accepter. Aucun suivi PostHog ne démarre avant cet accord et son enregistrement sur notre serveur.

Les événements mesurent les ouvertures de l'app et des catégories d'écrans, les étapes de prise en main après accord, les débuts, reprises et fins de séances, les créations et modifications de programmes, l'utilisation du Parcours, des onglets de fiches d'exercice et du coach, les entrées dans l'éditeur, les enregistrements et imports de vidéos ou photos, les résultats des exports de clips et de récaps, l'ouverture du partage et l'enregistrement dans la photothèque, les résultats des sauvegardes et restaurations, le tri des vidéos et les ouvertures depuis une notification. Pendant cette prise en main, nous mesurons la réponse à la demande d'autorisation des notifications, l'enregistrement de performances avec ou sans vidéo (sans leurs valeurs), et la fin ou l'abandon de la visite des onglets. Ils mesurent aussi les téléchargements cloud réussis, les demandes de lecture cloud, d'épinglage ou de retrait du téléphone. Une demande de lecture ou de retrait ne garantit pas son aboutissement. Ces événements contiennent des identifiants techniques de séance, vidéo, programme ou tentative, des catégories d'écran, d'action, de média et de résultat, l'état activé ou désactivé du coach et quelques compteurs. Ils sont associés à ton identifiant de compte Spyke, à l'heure de l'action, à la version de l'app et au système iOS ou Android. Ils ne sont donc pas anonymes. Même sans détail de performance, les événements de séance peuvent renseigner sur ton activité physique.

Si tu as accepté la mesure, la distribution d'un questionnaire déclenche l'envoi de son identifiant à PostHog, même si tu n'y réponds pas. Si tu réponds, PostHog reçoit aussi les choix cochés et l'indication de la présence d'un texte libre. PostHog ne reçoit aucun contenu de message ni texte libre de questionnaire.

Aucun nom, e-mail, poids, charge, répétition, nom d'exercice, note, média, chemin de fichier ou message d'erreur n'est envoyé à PostHog. Nous désactivons l'enregistrement des écrans, la capture automatique des interactions, la géolocalisation par IP, la publicité et le suivi entre applications. L'adresse IP reste nécessaire au transport réseau et peut figurer dans les journaux techniques du prestataire, même si elle n'est pas conservée comme propriété de nos événements.

Le consentement est propre à cet appareil et n'est pas restauré depuis une sauvegarde. Son retrait prend effet immédiatement sur cet appareil, vide les événements en attente et est transmis au serveur dès que possible. Les autres appareils vérifient cet état à leur prochain démarrage ou retour au premier plan avec une connexion. Le retrait arrête les nouvelles mesures, mais n'efface pas automatiquement les événements déjà reçus. Tu peux demander leur effacement à spyke.training@gmail.com ou supprimer ton compte.

PostHog traite ces événements pour notre compte dans son offre Cloud Europe afin de comprendre l'utilisation et d'améliorer la fiabilité de Spyke. Le traitement repose sur ton consentement, y compris pour les informations relatives à ton activité physique révélées par ces événements. PostHog et ses sous-traitants peuvent avoir des opérations hors de ton pays, notamment aux États-Unis ; les transferts applicables doivent être encadrés par des garanties contractuelles, dont les clauses contractuelles types lorsque nécessaires.

L'éditeur consulte des rapports agrégés sur l'activité, la fidélisation, les fonctionnalités utilisées et la fiabilité des opérations, notamment au moyen du connecteur officiel PostHog pour son assistant d'analyse. Ces rapports portent uniquement sur les personnes ayant accepté la mesure ; ils ne représentent pas tous les téléchargements de l'app.

Quand tu nous écris depuis l'app et que tu as accepté la mesure, l'équipe peut aussi consulter ton activité des 30 derniers jours (séances terminées, vidéos filmées, clips exportés, dernière ouverture, version de l'app) pour comprendre ta demande : une personne à la fois, dans l'outil de support, sans liste ni export. Cela ne modifie pas ton choix et n'autorise aucune collecte supplémentaire.

## Pourquoi ces données sont traitées

- Créer et gérer ton compte, sauvegarder et restaurer ta progression : ces traitements sont nécessaires à la fourniture du service que tu demandes (exécution du contrat).
- L'inclusion de tes données de bien-être (poids de corps, historique d'entraînement) dans la sauvegarde repose sur ton consentement.
- Sauvegarder tes vidéos en ligne (tes records et les vidéos que tu gardes) et te les rendre depuis le cloud : ce traitement est nécessaire au service de sauvegarde que tu utilises (exécution du contrat). Tu peux le désactiver à tout moment dans Réglages/Paramètres → Vidéos.
- Détecter et corriger les erreurs de l'application grâce aux rapports techniques : ce traitement repose sur notre intérêt légitime à te fournir une application qui fonctionne.
- Comprendre l'utilisation des fonctionnalités et mesurer la fiabilité avec PostHog : ce traitement facultatif repose sur ton consentement explicite, que tu peux retirer sans perdre l'accès à l'app.
- Traiter tes messages et les pièces jointes pour répondre à ta demande de support est nécessaire à la fourniture du service demandé (exécution du contrat).
- Utiliser les retours du support et les réponses aux questionnaires pour améliorer Spyke, et communiquer avec les testeurs internes, repose sur notre intérêt légitime à améliorer l'app et ses versions de test. Répondre à un questionnaire est facultatif.
- Nous inscrivons ton téléphone et t'envoyons les notifications de réponse du support sur la base de notre intérêt légitime à t'informer des réponses à tes demandes. L'autorisation des notifications dans les réglages de ton téléphone est une condition technique pour les recevoir.
- Traduire et comprendre tes messages avec Claude repose sur notre intérêt légitime à traiter les demandes de support dans la langue des utilisateurs. La consultation de l'activité issue de PostHog dans ce cadre reste soumise à ton accord pour la mesure d'utilisation.

## Hébergement et destinataires

Les données de compte, les sauvegardes, les copies en ligne de tes vidéos et les rapports d'erreurs qui lui sont envoyés sont hébergés par Supabase, dans l'Union européenne (région AWS Francfort, eu-central-1). Les rapports d'erreurs envoyés à Sentry sont traités dans sa région Allemagne. Les échanges sont chiffrés en transit (TLS) et les données sont chiffrées au repos. Ces services agissent comme sous-traitants et n'utilisent pas tes données pour leur propre compte. Comme pour tout service en ligne, des journaux techniques (incluant l'adresse IP) sont traités temporairement pour la sécurité et le bon fonctionnement du service.

Supabase héberge aussi la conversation avec l'équipe, ses pièces jointes et traductions, les réponses aux questionnaires, le statut de testeur interne et les inscriptions aux notifications, dans la même région de Francfort.

Anthropic reçoit les données transmises à Claude dans le cadre de l'offre grand public utilisée par l'équipe. Ces données peuvent être traitées aux États-Unis et dans d'autres pays hors de l'Espace économique européen.

La gestion des abonnements s'appuie sur RevenueCat, qui agit également comme sous-traitant. Y sont traités ton identifiant de compte Spyke et l'état de ton abonnement (formule souscrite, dates de début et de fin, essai en cours, code promotionnel éventuel). Aucune donnée d'entraînement, aucune vidéo, aucune photo ni aucune donnée de bien-être ne lui est transmise. Ton moyen de paiement n'est jamais accessible : le paiement est traité uniquement par la boutique d'applications par laquelle tu t'abonnes.

## Durée de conservation

Tes données de compte, tes sauvegardes, les copies en ligne de tes vidéos et les rapports Supabase sont conservés tant que ton compte est actif. Une copie vidéo que tu retires est supprimée immédiatement. Quand tu supprimes ton compte (Réglages/Paramètres → Compte & sauvegarde → Supprimer le compte), ces données et les rapports associés à ton compte sont définitivement supprimés. Les données stockées localement restent sur ton appareil, sous ton contrôle ; les vidéos qui ne sont plus que dans le cloud sont, elles, définitivement perdues.

Les messages du support, leurs traductions et pièces jointes et les réponses aux questionnaires restent dans Supabase tant que ton compte existe. Quand tu le supprimes, ces données, le statut de testeur interne et l'inscription aux notifications sont supprimés de Supabase.

Les rapports Sentry ne sont pas reliés à ton compte Spyke et ne sont donc pas effacés automatiquement avec lui. Dans l'offre gratuite, ils sont consultables pendant 30 jours. Pour demander l'effacement d'un rapport identifiable avant cette échéance, écris à spyke.training@gmail.com en indiquant la date et les circonstances de l'erreur.

Les événements déjà reçus par PostHog sont conservés jusqu'à leur effacement à ta demande ou à la suppression de ton compte, sous réserve des règles de conservation appliquées par PostHog. Son offre gratuite prévoit une fenêtre de consultation d'un an ; cette fenêtre et son application au projet ne garantissent pas une suppression physique automatique après 12 mois. Nous ne promettons donc pas cette durée comme limite maximale de conservation. Le retrait de ton accord arrête les nouvelles mesures ; pour effacer celles déjà reçues, contacte-nous ou supprime ton compte.

Les reçus de consentement sont conservés tant que le compte existe. La suppression du compte déclenche aussi l'effacement PostHog : cette opération est asynchrone et reprise en cas de panne, sans bloquer la suppression du compte. Seuls les identifiants nécessaires au traitement et à la vérification de cette demande restent dans une file de suivi jusqu'à son traitement, puis pendant 90 jours au maximum lorsque le compte a été supprimé. Pour une demande d'effacement sans suppression du compte, un marqueur reste conservé tant que le compte existe afin d'empêcher une réactivation involontaire de la collecte.

## Tes droits

Conformément au RGPD, tu disposes de droits d'accès, de rectification, d'effacement, de portabilité, de limitation et d'opposition sur tes données, ainsi que du droit de retirer ton consentement à tout moment.

- La suppression du compte et des sauvegardes se fait directement dans l'application.
- Pour toute autre demande, écris à spyke.training@gmail.com.
- Tu peux aussi introduire une réclamation auprès de la CNIL (cnil.fr).
- Si tu résides dans un autre pays, les droits supplémentaires prévus par sa législation restent applicables et tu peux contacter l'autorité de protection des données compétente.

## Mineurs

Les conditions d'âge et d'autorisation parentale pour créer un compte dépendent de ton pays. Le seuil français de 15 ans n'est pas une règle mondiale. La mesure d'utilisation PostHog est réservée aux personnes déclarant avoir au moins 18 ans ; ne l'active pas si tu es mineur. Ce choix ne limite pas les fonctionnalités de l'app et ne remplace pas les règles applicables à la création d'un compte.

## Modifications

Cette politique peut évoluer avec l'application (par exemple si de nouvelles fonctionnalités en ligne sont ajoutées). La date de dernière mise à jour figure en tête de ce document, et les changements notables seront signalés dans l'application.

## Contact

Vincent Duong, spyke.training@gmail.com
