# La Poste de Kenza : guide de travail

Boîte aux lettres privée : Sammy écrit, Kenza ouvre. L'app est **en production avec de vraies lettres**.
Le README décrit l'installation et l'usage ; ce fichier dit comment y travailler sans rien casser.

## Garde-fous

- **`main` est publié tel quel** par GitHub Pages. Travailler sur une branche, ouvrir une pull request, et ne fusionner qu'avec l'accord explicite de Sammy.
- **Ne jamais écrire, modifier ou supprimer dans la vraie base Firestore** : Kenza recevrait une notification. Ne pas ouvrir l'app en ligne avec un lien secret pour tester, et ne pas lancer `facteur/index.js` avec la vraie clé de service.
- **Dépôt public** : aucune clé secrète, aucun lien `?cle=…`, aucun texte de lettre dans le code, les commits, les pull requests, les captures ou les journaux. La config Firebase d'`index.html` et la clé VAPID sont publiques par nature.
- **Tout reste gratuit**, sans carte bancaire (Firebase Spark, donc pas de Cloud Functions) et sans création de compte pour les utilisateurs.
- **`firestore.rules` n'est qu'une copie** : les règles se publient à la main dans la console Firebase. Tout changement s'accompagne de l'ordre des étapes (règles d'abord ou app d'abord) et doit fonctionner pendant la transition.
- **Compatibilité** : les lettres existantes, les téléphones déjà reconnus (`membres`) et les icônes déjà installées doivent continuer à marcher. Un champ ajouté peut manquer dans les anciens documents.
- **Univers** : courrier par avion, enveloppes à cachet, trésor avec un K. Textes en français, simples et tendres. Mobile d'abord.

## Architecture

| Élément | Rôle |
|---|---|
| `index.html` | Toute l'app : CSS, HTML et JS dans un seul fichier, sans framework ni compilation. Firebase 10.12.2 par CDN. À modifier directement. |
| `firebase-messaging-sw.js` | Service worker des notifications. Aucun cache hors ligne. |
| `firestore.rules` | Copie des règles publiées. |
| `facteur/index.js` | Envoi des notifications (firebase-admin, Node 22 dans Actions). |
| `.github/workflows/facteur.yml` | Lance le facteur : `workflow_dispatch` toutes les 5 min par cron-job.org, `schedule` en secours seulement. |

Dans `index.html` :

- `CONFIG` est en haut du script. `LIVE` est faux si `apiKey` commence par `COLLE` : c'est le mode démo.
- `createDemoStore` (localStorage) et `createLiveStore` (Firestore) ont la même interface. **Toute nouvelle opération s'ajoute aux deux.**
- `state` puis `render()` ou `refresh()`. Côté Sammy, `refresh()` ne redessine pas les formulaires, pour ne pas perdre la saisie.
- Les clics passent par `data-action` et la fonction `action()`. Tout texte affiché passe par `esc()`.
- `peutAgirKenza()` protège l'aperçu de Sammy : rien ne doit y être marqué comme lu.

### Collections Firestore

| Collection | Contenu |
|---|---|
| `letters` | `type` (`lettre` ou `quand`), `condition`, `title`, `body`, `signature`, `createdAt`, `deliverAt`, `openedAt`, `hearted`, `questionId`, et `notified`, `openNotified`, `heartNotified`. Après un petit mot de Kenza : `reply`, `repliedAt`, `replyNotified` (absents sinon) |
| `questions` | `prompt`, `options`, `createdAt`, `answer`, `answeredAt`, `letterId`, et `notified`, `answerNotified` |
| `membres` | Un document par téléphone reconnu (identité anonyme) : `role`, `cle`, `creeLe` |
| `cles` | Clés des liens secrets, avec `role`. Illisible depuis l'app. |
| `pushTokens` | Appareils à prévenir : `role`, `uid`, `url`, `updatedAt` |

Les champs `…Notified` pilotent le facteur : une lettre créée sans `notified: false` ne sera jamais annoncée, et remettre un de ces champs à `false` renvoie une notification.

### Dates

Tout est saisi et affiché en **heure de Paris** (`heureDeParis`, `fmt`), quel que soit le fuseau du téléphone, et enregistré comme instant exact. Tester aussi avec un autre fuseau et autour des changements d'heure.

## Tester en mode démo

Travailler sur une copie, jamais en changeant `apiKey` dans le dépôt :

```bash
mkdir -p /tmp/demo && cp -r index.html icons fonts photos manifest.webmanifest firebase-messaging-sw.js /tmp/demo/
sed -i -E 's/apiKey: "[^"]+"/apiKey: "COLLE_DEMO"/' /tmp/demo/index.html
grep 'apiKey: "COLLE_DEMO"' /tmp/demo/index.html   # doit afficher une ligne, sinon s'arrêter
python3 -m http.server 8123 --directory /tmp/demo
```

Ouvrir `http://localhost:8123/`. Le bandeau jaune « Mode démo » doit être visible ; il permet de passer de Sammy à Kenza et de réinitialiser.

Parcours à vérifier avant chaque pull request, au format téléphone (Playwright, `devices['iPhone 13']`), captures à l'appui :

1. Sammy poste une lettre, en programme une, envoie une carte-réponse.
2. Kenza ne voit que « en chemin » pour la lettre programmée, ouvre l'autre, envoie un cœur et un petit mot, répond à la carte.
3. Sammy voit la lettre lue, le cœur et le petit mot, puis la retire.
4. Aucune erreur JavaScript, aucun débordement horizontal.

La démo **ne teste pas** Firestore, les règles, l'entrée par lien secret, les notifications ni le facteur. Pour ceux-là : émulateur Firestore local ou faux objets `db` et `messaging` passés aux fonctions exportées par `facteur/index.js`. Dire dans la pull request ce qui n'a pas pu être testé.

## Surveiller le facteur

Onglet Actions, « Tournée du facteur ». Une tournée verte prouve que le script est allé au bout, **pas** qu'une notification est arrivée : lire les compteurs « envoyée(s) » et « échec(s) » du journal. Si les tournées `workflow_dispatch` s'arrêtent, vérifier le jeton GitHub utilisé par cron-job.org.
