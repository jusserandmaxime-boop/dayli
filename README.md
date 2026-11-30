# Daily — application de dépenses

PWA autonome en HTML, CSS et JavaScript, sans dépendance ni serveur applicatif.

## Installation gratuite sur iPhone/iPad
1. Crée un dépôt GitHub public (par exemple `daily`). Ne mets jamais tes exports de dépenses dans le dépôt.
2. Décompresse cette archive et téléverse **le contenu** du dossier (index.html, style.css, app.js, sw.js, manifest.webmanifest, deux icônes) à la racine du dépôt via Add file > Upload files, puis Commit changes.
3. Dans Settings > Pages, choisis Deploy from a branch, branche main et dossier / (root), puis Save.
4. Lorsque GitHub affiche l'adresse HTTPS du site, ouvre-la dans Safari sur ton iPhone.
5. Partager > Sur l'écran d'accueil > Ajouter (activer « Ouvrir comme app web » si proposé).
6. Lance l'app une première fois avec Internet pour installer le cache hors connexion.

L'hébergement statique public ne contient que le code, jamais les dépenses. Les données sont propres à chaque appareil et à chaque adresse du site. L'API de taux reçoit seulement la devise demandée, pas le montant ni la note. Aucun compte n'est nécessaire dans l'app. Le stockage web peut être effacé par le système ou par l'utilisateur : exporte régulièrement les sauvegardes JSON dans Fichiers. Pas de synchronisation automatique iPhone/iPad.

## Taux de change
EUR, USD et CNY (yuan chinois). Le taux indicatif de Frankfurter est le nombre d'euros pour une unité de devise étrangère. Il est actualisé à la sélection de la devise (au maximum une récupération automatique par jour, si elle réussit), ou sur demande. En cas d'échec, utilise le dernier taux enregistré ou saisis le taux manuellement. Les taux de référence peuvent dater du dernier jour ouvré. Pour enregistrer le débit bancaire exact, saisis directement le montant EUR ou adapte le taux. Chaque achat conserve son taux et son montant d'origine.

## Test local sous Windows
Si Python est installé : ouvre un terminal dans le dossier, exécute `python -m http.server 8000`, puis ouvre `http://localhost:8000` dans ton navigateur PC. Le double-clic sur index.html permet éventuellement un aperçu, mais ne permet pas de tester correctement l'installation et le cache PWA. Pour iPhone, utilise l'adresse HTTPS de GitHub Pages.

## Mise à jour
Téléverse les fichiers modifiés dans le même dépôt. Incrémente le nom CACHE dans sw.js à chaque nouvelle version (daily-v2, etc.). Garde la même adresse HTTPS et la même clé de stockage. Exporte une sauvegarde avant les mises à jour importantes.
