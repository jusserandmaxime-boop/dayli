# Daily 4 — OLED
Mise à jour : exporter une sauvegarde JSON dans Réglages, puis remplacer les fichiers du même dépôt GitHub Pages par ceux de cette archive. Ne pas supprimer l'application installée ni changer son URL. Ouvrir en ligne, fermer et rouvrir. Ne jamais publier les sauvegardes personnelles.

La clé de stockage daily-budget-v1 reste inchangée. Les événements existants gardent leur budget initial sous forme de poste prévisionnel. Les postes prévisionnels ne sont pas des dépenses réelles. Les plafonds mensuel, hebdomadaire et journalier sont indépendants lorsqu'ils sont explicitement renseignés ; le mensuel est prioritaire pour le calcul glissant, puis l'hebdomadaire, puis le journalier (multiplié par les jours du mois). Les valeurs dérivées dépendent du nombre de jours calendaires. L'ancien budget glissant est conservé si aucun plafond n'est renseigné, jusqu'à l'enregistrement de nouveaux réglages.

Les échéances sont des dépenses datées, automatiquement comptabilisées à leur date, sans confirmation bancaire. Les montants sont répartis en centimes et les dates mensuelles sont ramenées au dernier jour du mois si nécessaire. Modifier ou supprimer individuellement dans Budgets > Dépenses programmées. Les échéances futures sont visibles dans le calendrier et le filtre À venir de l'historique.

Aucune dépendance externe. Le service worker conserve les fichiers hors ligne. Les taux Frankfurter nécessitent Internet pour leur actualisation. Pas de synchronisation entre appareils.

Tests : syntaxe JavaScript et calculs centraux vérifiés avec Node. Le navigateur de test a bloqué la navigation locale ; rendu Safari, installation, migration réelle et fonctionnement hors ligne restent à vérifier sur appareil.

# Daily 4 — Apple Pay local

Mettre à jour le même dépôt après sauvegarde. Dans Aujourd’hui, choisir Importer les paiements. Le fichier est lu localement, jamais envoyé sur Internet. L'import nécessite une sélection manuelle du fichier et une validation. Les paiements apparaissent dans tous les totaux et peuvent être modifiés. Le journal des imports est inclus dans la sauvegarde JSON.

## Configuration Raccourcis (iPhone)
1. Dans Fichiers > Sur mon iPhone, créer un dossier Daily si possible. Dans Raccourcis, créer une automatisation Wallet (Transaction selon la version), sélectionner uniquement les cartes payant en EUR, puis Exécuter immédiatement.
2. Créer une action Date actuelle, puis Formater la date avec format personnalisé `yyyy-MM-dd'T'HH:mm:ss` (heure locale).
3. Ajouter une action Texte contenant une seule ligne : `[Date formatée]|[Montant de la transaction]|[Commerçant de la transaction]`. Les crochets désignent des variables à insérer, pas du texte littéral. Montant et Commerçant proviennent de l'entrée Wallet. Le montant doit être en euros, avec ou sans symbole € ou EUR, sans séparateur de milliers autre qu'une espace.
4. Ajouter Ajouter au fichier texte (Append to Text File), choisir un dossier local Sur mon iPhone accessible à Raccourcis et le nom `daily-wallet.txt`, avec nouvelle ligne activée. Si nécessaire, créer d'abord le fichier avec l'action Enregistrer le fichier. Ne pas écraser le journal ni le publier sur GitHub. Si iOS ne permet que iCloud Drive dans cette action, le stockage strictement local n'est pas garanti : ne pas utiliser iCloud si cela est une exigence.
5. Tester avec une ligne fictive datée du jour, par exemple `2026-11-30T12:34:56|12,50 €|Test`. Dans Daily importer le fichier, sélectionner la catégorie puis valider. Supprimer la dépense de test. Pour les vrais paiements, réimporter le même journal : les lignes déjà importées sont ignorées, même après suppression d'une dépense. Les lignes identiques répétées dans un journal sont distinguées par leur occurrence ; conserver le journal dans l'ordre et ne pas le réécrire. Un achat déjà saisi manuellement doit être décoché avant import. Les catégories précédemment attribuées au même commerçant sont proposées automatiquement.

Limites : déclenchement Wallet et accès local du raccourci à vérifier sur l'iPhone ; pas de lecture automatique de Fichiers en arrière-plan par la PWA. Import EUR uniquement, les autres devises restent disponibles en saisie manuelle. Les paiements refusés, remboursements et paiements en ligne ne sont pas réconciliés avec la banque. Ne pas utiliser une carte multidevise sans vérifier chaque montant.
