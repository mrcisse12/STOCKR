# Engram — flashcards IA, en cinq langues

App de flashcards nouvelle génération, dans l'univers d'une salle de lecture : **photo ou PDF de cours → fiches**, **Mentor**, un assistant IA qui agit dans l'app et construit votre **programme jusqu'au jour de l'examen**, répétition espacée **FSRS-5** visualisée comme une boîte de Leitner, **correction des réponses par l'IA** même quand elles ne sont pas mot pour mot (tapées, dictées ou **écrites à la main au stylet**), **import et export Anki**, jeux, examen blanc noté au barème de chaque pays.

**Français · English · Español · Deutsch · Português** : interface, exemples, consignes de l'IA, dates, nombres et pluriels.

| Fichier | Contenu |
|---|---|
| [`index.html`](index.html) | L'application, en un seul fichier, sans compilation |
| [`server/`](server/) | Le serveur Engram : sert l'app et relaie l'API Claude (clé côté serveur) ; le relais est dans `server/core.mjs` |
| [`netlify.toml`](netlify.toml), [`netlify/`](netlify/), [`package.json`](package.json) | Mise en ligne sur Netlify, IA comprise (fonction `/api/ai`, qui emporte le SDK Claude déclaré dans `package.json`) |
| `manifest.webmanifest`, `sw.js`, [`icons/`](icons/) | App installable (iPad, iPhone, Android, ordinateur) et hors-ligne |
| [`FICHE_TECHNIQUE.md`](FICHE_TECHNIQUE.md) | Fiche technique complète : fonctionnalités, architecture, coûts, budget, planning |
| [`dossier.html`](dossier.html) | La page de présentation du projet |

## Lancer

**Sans IA** : ouvrez `index.html` dans un navigateur. Tout fonctionne hors-ligne, avec la génération locale de fiches (texte collé ou PDF) et la correction locale.

**Avec l'IA** :

- **Dans l'app Claude** (page publiée comme artefact) : rien à configurer, l'IA utilise le compte Claude de la personne, et les paquets sont synchronisés sur tous ses appareils.
- **Partout ailleurs** : lancez le serveur, qui garde votre clé d'API.

```bash
cd engram/server
npm install
ANTHROPIC_API_KEY=sk-ant-... npm start        # → http://localhost:8787
```

Ou avec Docker, depuis `engram/` :

```bash
docker build -f server/Dockerfile -t engram .
docker run -p 8787:8787 -v engram-data:/app/server/data -e ANTHROPIC_API_KEY=sk-ant-... -e ENGRAM_ACCESS_CODE=un-code engram
```

### Sur Netlify

Le site de STOCKR n'est pas touché : Engram a son propre site.

1. Netlify → **Add new site → Import an existing project** → ce dépôt, branche `main`.
2. **Base directory** : `engram` (tout le reste est dans `engram/netlify.toml` ; `engram/package.json` fournit le SDK Claude à la fonction `/api/ai`).
3. **Environment variables** : `ANTHROPIC_API_KEY`, et `ENGRAM_ACCESS_CODE` (fortement conseillé pour un site public).
4. **Deploy** : l'app trouve seule l'IA à `/api/ai`.
5. Ouvrez l'adresse du site suivie de `#bilan` : le bilan de l'installation vérifie l'IA (un appel d'essai), le hors ligne, l'installation et la mémoire, et dit quoi corriger.

Netlify limite la durée d'une fonction : si une très longue lecture (gros PDF scanné, Mentor Expert) est coupée, hébergez l'image Docker et indiquez son adresse dans **Réglages → IA et Mentor**.

### Paiements (Stripe)

Les formules **Pro** (7,99 €/mois ou 79,90 €/an) et **Élite** (14,99 €/mois ou 149,90 €/an) se paient par Stripe.

1. Stripe → **Développeurs → Clés API** : copiez la **clé secrète** (`sk_test_…` pour essayer, `sk_live_…` pour de vrai).
2. Netlify → **Environment variables** : ajoutez `STRIPE_SECRET_KEY` avec cette clé. Ne la mettez jamais dans le code ni dans un message.
3. Redéployez. Au premier passage sur la page Pro, le serveur crée seul dans Stripe les produits « Engram Pro » et « Engram Élite », leurs quatre prix et le portail client. Rien à créer à la main.
4. Essayez en mode test avec la carte `4242 4242 4242 4242`, une date future et n'importe quel code.

Comment ça marche : après le paiement, le serveur vérifie la session Stripe et remet à l'app un **code d'abonnement** signé, joint ensuite à chaque appel à l'IA. Les abonnés n'ont pas besoin du code d'accès ; les autres ont `ENGRAM_FREE_DAILY` appels d'IA gratuits par jour (60 par défaut) ; le modèle le plus puissant est réservé à Élite. « Gérer mon abonnement » ouvre le portail Stripe (changer de formule ou de carte, factures, arrêt en fin de période). Sur un autre appareil, on colle son code d'abonnement dans la page Pro.

| Variable | Rôle |
|---|---|
| `STRIPE_SECRET_KEY` | Active les paiements |
| `ENGRAM_FREE_DAILY` | Appels d'IA gratuits par jour et par adresse (60) |
| `ENGRAM_PRICE_PRO_MONTH`, `_PRO_YEAR`, `_ELITE_MONTH`, `_ELITE_YEAR` | Prix créés au premier lancement, en euros (7.99, 79.90, 14.99, 149.90) |
| `STRIPE_TAX` | `on` : Stripe calcule la TVA (Stripe Tax doit être activé) |
| `ENGRAM_SITE_URL` | **Conseillé sur un serveur Node** : l'adresse publique du site (ex. `https://engram.example.com`), où Stripe ramène l'élève après le paiement. Sans elle, l'adresse est lue dans la requête (Netlify la fournit déjà). |
| `ENGRAM_LICENSE_SECRET` | Facultatif : secret des codes d'abonnement (sinon dérivé de la clé Stripe ; changer de clé Stripe invalide alors les anciens codes, qui se renouvellent seuls) |

### Synchronisation entre appareils (Pro et Élite)

Un abonné retrouve ses paquets et sa progression sur l'iPhone, l'iPad et l'ordinateur : il colle son code d'abonnement (page Pro) sur l'autre appareil. Chaque paquet, chaque image et le profil sont un document stocké sous son numéro de client Stripe : Netlify Blobs en ligne (magasin `engram-sync`, rien à régler), des fichiers dans `server/data/` avec le serveur Node (`ENGRAM_SYNC_DIR`). Pour un même paquet modifié sur deux appareils, la version la plus récente l'emporte ; un paquet supprimé ne revient pas d'un autre appareil. 2,5 Mo par document, 300 Mo par abonné. La synchronisation démarre seule quand les paiements sont actifs (`STRIPE_SECRET_KEY`).

### Comptes

Avec le serveur d'Engram (Node ou Netlify), chacun peut créer un compte : e-mail et mot de passe (avec un code de secours), clé d'accès (Face ID, Touch ID, Windows Hello), « Continuer avec Google », « Continuer avec Apple ». Le compte garde les paquets (25 Mo en gratuit, 300 Mo abonné) et l'abonnement : un achat fait connecté suit le compte sur tous les appareils. Les comptes vont dans Netlify Blobs (magasin `engram-accounts`) ou dans `server/data/acct/`. Rien n'est obligatoire pour l'e-mail et les clés d'accès ; à régler en production :

| Variable | Rôle |
|---|---|
| `ENGRAM_RP_ID` | **Conseillé** : le domaine du site (ex. `engram.example.com`), auquel les clés d'accès sont liées. Sans lui, il est déduit de l'en-tête Host. |
| `ENGRAM_SESSION_SECRET` | Facultatif : secret des sessions (sinon tiré une fois et gardé dans le stockage). Le changer déconnecte tout le monde. |
| `GOOGLE_CLIENT_ID` | « Continuer avec Google » : identifiant client OAuth (Google Cloud → Identifiants), avec le domaine du site en origine autorisée. Bouton absent sans lui. |
| `APPLE_CLIENT_ID` | « Continuer avec Apple » : Services ID créé dans le compte Apple Developer, avec le domaine du site et son adresse de retour. Bouton absent sans lui. |
| `ENGRAM_TRUST_PROXY` | Serveur Node derrière un proxy : nombre de proxys devant lui (1 en général, 2 avec un CDN), pour lire la vraie adresse des visiteurs. |

### Installer l'app

Sur iPad ou iPhone : Safari → Partager → **Sur l'écran d'accueil**. Sur Android, ordinateur : **Installer** dans le menu du navigateur. L'app s'ouvre en plein écran et fonctionne hors-ligne (seule l'IA demande le réseau).

L'app détecte seule le serveur qui la sert. Si l'app est hébergée ailleurs (Netlify, GitHub Pages…), indiquez l'adresse du serveur dans **Réglages → IA et Mentor** et autorisez son origine avec `ENGRAM_CORS_ORIGIN`.

| Variable | Défaut | Rôle |
|---|---|---|
| `ANTHROPIC_API_KEY` | — | Clé de l'API Claude |
| `ANTHROPIC_WORKSPACE_ID` | — | Seulement si la clé n'est rattachée à aucun espace de travail (erreur « not scoped to a workspace ») : l'identifiant `wrkspc_…` de l'espace (Console → Paramètres → Espaces de travail) |
| `ENGRAM_ACCESS_CODE` | — | Code d'accès à saisir dans Réglages (conseillé pour un serveur public) |
| `ENGRAM_MODEL_QUICK` / `_DEFAULT` / `_COMPLEX` | `claude-sonnet-5-5` / `claude-opus-5-5` / `claude-fable-5-1` | Modèles des niveaux Rapide, Standard et Expert |
| `ENGRAM_EFFORT_QUICK` / `_DEFAULT` / `_COMPLEX` | `low` / `medium` / `high` | Effort de réflexion quand la page n'en demande pas |
| `ENGRAM_EFFORT_TOP` | `max` | Effort le plus haut permis à Élite (la page le demande selon la tâche et la filière ; Pro est plafonné à `high`, Découverte à `low`). `xhigh` réduit nettement le coût d'Élite |
| `ENGRAM_RATE_PER_MIN` | `30` | Requêtes par minute et par adresse |
| `ENGRAM_FALLBACKS` | activé | Repli automatique sur le modèle recommandé si une requête est déclinée (`off` pour couper) |
| `ENGRAM_CORS_ORIGIN` | — | Origines autorisées (`*` ou liste séparée par des virgules) |
| `ENGRAM_TRUST_PROXY` | — | Nombre de relais de confiance devant le serveur : `1` (ou `true`) derrière un seul (hébergeur ou nginx), `2` si un second (Cloudflare…) s'y ajoute. L'adresse comptée par la limite de débit est alors la n-ième en partant de la droite de `X-Forwarded-For` (les valeurs plus à gauche viennent du client) |
| `PORT`, `ENGRAM_MAX_TOKENS`, `ENGRAM_MAX_BODY_MB`, `ENGRAM_LOG` | `8787`, `32000`, `12`, — | Réseau, limites, journal. `ENGRAM_MAX_BODY_MB` vaut pour l'IA ; la synchronisation accepte 2,6 Mo par envoi et les autres routes 64 Ko |

Coûts : environ 0,002 $ par correction, 0,06 $ par page scannée, 0,04 $ par message à Mentor ; environ 5,45 $ par mois pour un abonné Pro normal (détail dans la fiche technique, §11). Astuce : `ENGRAM_MODEL_DEFAULT=claude-sonnet-5-5` divise encore par deux le prix des scans et de Mentor, à valider sur de vraies photos de cours.

Obtenir la clé : créez un compte sur [platform.claude.com](https://platform.claude.com/), ajoutez une carte et une limite de dépense dans **Settings → Billing**, puis **Settings → API keys → Create key** (la clé commence par `sk-ant-` et ne s'affiche qu'une fois). Si la clé manque ou si le budget du mois est atteint, l'app le dit clairement au lieu d'un simple « connexion interrompue ».

## Lancement (ventes réelles)

À faire dans l'ordre, le jour où les ventes s'ouvrent (compte Stripe à votre nom, entreprise immatriculée).

1. **Pages légales** : dans `legal/` (mentions légales, CGV-CGU, confidentialité), remplacez chaque champ surligné entre crochets : `[NOM]`, `[ADRESSE]`, `[SIRET]`, `[E-MAIL DE CONTACT]`, `[TÉLÉPHONE]`, `[MENTION TVA]`, `[MÉDIATEUR]`. Une recherche de `[` dans `legal/` ne doit plus rien trouver. Faites relire les trois pages (voir la note en commentaire en tête de chacune). Si les CGV changent, changez leur date de version **et** `Pay.CGV` dans `index.html` (elle part dans les métadonnées Stripe avec le consentement).
2. **Médiateur de la consommation** : adhérez à un médiateur agréé (liste sur economie.gouv.fr, rubrique médiation de la consommation) et indiquez son nom, son adresse et son site à la place de `[MÉDIATEUR]`.
3. **Stripe en mode réel** : activez le compte (identité, IBAN), puis **Paramètres → Informations publiques** : nom d'entreprise public « Engram », e-mail et site d'assistance, et **libellé de relevé bancaire** (statement descriptor) `ENGRAM` (ou `ENGRAM.APP`), pour que l'élève reconnaisse le prélèvement.
4. **E-mails Stripe** : **Paramètres → E-mails clients** : activez les reçus de paiement et de remboursement, et les rappels avant le renouvellement d'un abonnement annuel (les CGV le promettent, article L215-1). Dans **Factures → Pied de page par défaut**, ajoutez : « Accès immédiat demandé ; renonciation au droit de rétractation acceptée (CGV, art. 8). » : c'est la confirmation sur support durable que demande l'article L221-28 13°.
5. **Clé réelle** : Netlify → **Environment variables** : remplacez `STRIPE_SECRET_KEY` (`sk_test_…`) par votre clé **`sk_live_…`**, puis **Deploys → Trigger deploy**. Au premier passage sur la page Pro, le serveur crée les produits, les prix et le portail dans le compte réel. Les codes d'abonnement de test cessent de marcher (normal).
6. **TVA** : en franchise en base, `[MENTION TVA]` = « TVA non applicable, art. 293 B du CGI ». Au-delà des seuils, ou pour les clients des autres pays de l'UE au-delà de 10 000 € par an, activez Stripe Tax et `STRIPE_TAX=on`.
7. **Connexion Google** (facultatif) : `GOOGLE_CLIENT_ID` sur Netlify, avec l'adresse du site en origine JavaScript autorisée.
8. **Domaine à vous** (facultatif) : ajoutez-le dans Netlify → **Domain management**, puis mettez à jour `ENGRAM_RP_ID` (le domaine nu, ex. `engram.fr`), `ENGRAM_SITE_URL` (`https://engram.fr`), l'origine autorisée de `GOOGLE_CLIENT_ID`, et l'adresse dans les pages légales. `og:url`, `og:image` et les liens canoniques suivent seuls au déploiement (`netlify/build.mjs`) ; les clés d'accès déjà créées restent liées à l'ancien domaine.
9. **Achat réel de contrôle** : avec votre propre carte, abonnez-vous à Pro mensuel depuis le site en ligne (la case des CGV doit bloquer le bouton tant qu'elle n'est pas cochée). Vérifiez : retour dans l'app en Pro, reçu Stripe reçu, métadonnées `cgv_version`, `cgv_accepted_at` et `withdrawal_waiver` sur la session et l'abonnement (Stripe → Paiements → le paiement → Métadonnées), « Gérer mon abonnement » qui ouvre le portail. Puis **remboursez** le paiement et **annulez** l'abonnement dans Stripe.
10. **Partage** : collez l'adresse du site dans le [débogueur de partage de Facebook](https://developers.facebook.com/tools/debug/) ou un aperçu de lien (WhatsApp, iMessage, LinkedIn) : l'image `og-image.png` doit apparaître.

## Mentor

Bouton en bas à droite, **Ctrl/⌘ J** ou **/**. Exemples : « Prépare-moi pour mon bac de SVT du 17 juin », « Crée 15 fiches sur la Révolution française », « Reformule mes cartes les plus oubliées », « Je n'ai que 10 minutes le mardi ». Chaque action laisse un reçu et peut être annulée d'un clic ; les suppressions demandent confirmation.

- **Selon votre filière** : la filière et l'exigence (Réglages → Profil) règlent les fiches, les corrections, les exercices et les explications. En prépa, Mentor donne des exercices façon DS ou colle et des indices avant la solution.
- **Fichiers** (Pro : 5 par demande ; Élite : 20) : trombone, glisser-déposer ou coller. PDF, Word, PowerPoint, Excel, CSV, OpenDocument, EPUB, images, ZIP. Les gros cours sont lus morceau par morceau (en entier en Élite).
- **Fiche de cours** : « Fiche de cours détaillée » rédige notions, définitions, formules (LaTeX, dessinées par MathJax), méthodes, pièges, exemples, démonstrations et « À retenir », dans une liseuse plein écran ; elle se range dans le paquet, et « Créer les fiches » en tire les cartes.
- **Pages web** (Pro et Élite) : collez un lien, Mentor lit la page et en explique le fond.

## Planning heure par heure (Élite)

Programme → **Planning heure par heure** : vos révisions posées dans vos créneaux libres (blocs de 25 min, pauses, le plus exigeant à votre meilleur moment, fiche de cours avant les nouvelles, examen blanc à J−3). « Composer ma semaine avec l'IA » laisse le modèle le plus puissant organiser la semaine. Rappels : notification et son à l'heure de chaque séance quand Engram est ouvert, et **alarmes dans l'agenda** (.ics) même app fermée.

**Raccourcis Apple et Siri** : l'adresse du site suivie de `#now` ouvre la séance du moment (Raccourcis → « Ouvrir les URL » → « Dis Siri, ma séance Engram ») ; `#agenda` ouvre le planning.

## Épreuves : colle orale, copie corrigée

- **Colle orale (Élite)** : Jeux → « Colle orale ». Un examinateur IA interroge à voix haute (ou par écrit), une question de cours puis un exercice ; il relance, donne un indice quand on sèche, regarde le tableau (stylet) et note sur 20 avec un bilan et des fiches tirées des lacunes.
- **Corriger ma copie (Pro et Élite)** : photos ou stylet d'une copie, avec l'énoncé si on l'a ; note sur 20, barème question par question, erreurs relevées, corrigé et fiches. Pro : 4 pages ; Élite : 10 pages, modèle le plus puissant.
- **Fiche vérifiée (Élite)** : dans la liseuse, « Vérifier la fiche » fait relire chaque énoncé, formule et exemple ; les corrections s'appliquent et s'annulent d'un geste.
- Les 12 dernières colles et copies se rouvrent depuis leur page. Le serveur refuse ces fonctions aux formules qui ne les comprennent pas.

## Historique

- **Chaque fiche** garde ses 20 dernières révisions : éditeur → « Historique » (courbe d'oubli, notes, intervalles, prochaine révision). Les paquets Anki importés apportent leur historique.
- **Mentor** garde les 24 dernières conversations (bouton horloge) : recherche, reprise, suppression.

## Au stylet (iPad, Android, Surface)

- **Répondre à la main** : en séance, touchez la plume, écrivez, puis **Faire corriger**. L'IA lit l'écriture, affiche ce qu'elle a lu et corrige selon la sévérité choisie. Sur iPad en paysage, la fiche est à gauche, la feuille à droite.
- **Brouillon** : une feuille transparente sur la fiche pour calculer ou schématiser.
- **Schémas** : dans l'éditeur, « Ajouter un schéma dessiné » au recto ou au verso.
- **Notes → fiches** : dans le scanner, « Écrire mes notes à la main ».

Pression du stylet, paume posée sans effet, gomme au bout du stylet, pointe visible au survol sur les iPad Pro récents.

## Importer, exporter

- **Caméra** : Scanner → « Scanner avec la caméra ». Les bords de la page sont repérés, la photo part seule quand la page ne bouge plus, la page est redressée (filtres Document, Couleur, Noir et blanc), plusieurs pages à la suite.
- **Partager vers Engram** (app installée, Android et ordinateur) : depuis la galerie, un PDF, un navigateur ou une autre app, choisissez Engram : photos → scanner, PDF / Anki / CSV → import, texte ou lien → scanner.
- **Page web** : Scanner → Texte → collez l'adresse, « Lire la page » (lue par le serveur, adresses internes refusées).
- **Capture d'écran** : dans le scanner, Ctrl/⌘ V ajoute l'image copiée.

Glissez un fichier n'importe où sur la page, ou passez par **Le fichier → Importer** : paquet Anki (`.apkg`, `.colpkg`, anciens et nouveaux formats, avec images et progression), liste copiée depuis Quizlet / Excel / Google Sheets / Notion, CSV / TSV / TXT, sauvegarde Engram, PDF de cours. Chaque paquet s'exporte en `.apkg` (Anki, AnkiDroid, AnkiMobile), en fiches à imprimer (PDF recto-verso), en CSV ou en JSON. Le programme s'ajoute à Google Agenda, Apple Calendar ou Outlook.

## Raccourcis

| Touche | Action |
|---|---|
| Espace | Ouvrir la séance / retourner la fiche / valider la note suggérée |
| 1 2 3 4 | À revoir · Difficile · Acquis · Facile |
| A–D, V/F | Répondre à un QCM / vrai-faux |
| Z | Annuler la dernière note |
| E | Modifier la fiche |
| T | Lire à voix haute |
| Ctrl/⌘ K | Palette de recherche |
| Ctrl/⌘ J ou / | Mentor |
