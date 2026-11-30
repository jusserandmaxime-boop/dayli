# Daily 3 — OLED
Mise à jour : exporter une sauvegarde JSON dans Réglages, puis remplacer les fichiers du même dépôt GitHub Pages par ceux de cette archive. Ne pas supprimer l'application installée ni changer son URL. Ouvrir en ligne, fermer et rouvrir. Ne jamais publier les sauvegardes personnelles.

La clé de stockage daily-budget-v1 reste inchangée. Les événements existants gardent leur budget initial sous forme de poste prévisionnel. Les postes prévisionnels ne sont pas des dépenses réelles. Les plafonds mensuel, hebdomadaire et journalier sont indépendants lorsqu'ils sont explicitement renseignés ; le mensuel est prioritaire pour le calcul glissant, puis l'hebdomadaire, puis le journalier (multiplié par les jours du mois). Les valeurs dérivées dépendent du nombre de jours calendaires. L'ancien budget glissant est conservé si aucun plafond n'est renseigné, jusqu'à l'enregistrement de nouveaux réglages.

Les échéances sont des dépenses datées, automatiquement comptabilisées à leur date, sans confirmation bancaire. Les montants sont répartis en centimes et les dates mensuelles sont ramenées au dernier jour du mois si nécessaire. Modifier ou supprimer individuellement dans Budgets > Dépenses programmées. Les échéances futures sont visibles dans le calendrier et le filtre À venir de l'historique.

Aucune dépendance externe. Le service worker conserve les fichiers hors ligne. Les taux Frankfurter nécessitent Internet pour leur actualisation. Pas de synchronisation entre appareils.

Tests : syntaxe JavaScript et calculs centraux vérifiés avec Node. Le navigateur de test a bloqué la navigation locale ; rendu Safari, installation, migration réelle et fonctionnement hors ligne restent à vérifier sur appareil.
