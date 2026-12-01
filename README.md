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

## Mise à jour 4.1 — rapprochement Apple Pay
Les achats de même date et montant en euros sont proposés au rapprochement. Par défaut ils sont ignorés jusqu’à décision. Choisir Rapprocher conserve la dépense, sa note, sa catégorie et son événement, et ajoute le lien Apple Pay. Un achat distinct peut être ajouté explicitement. Les correspondances de date ou montant différents nécessitent une correction manuelle avant import. Un même achat manuel ne peut être rapproché deux fois.

## Daily 4.2 — widget Shortcuts (English iOS)
Keep your existing Apple Pay automation unchanged. Create a separate shortcut named Add expense:
1. Ask for Input (Number), prompt Amount. Set Variable `Amount` to the result.
2. List: EUR, USD, CNY. Choose from List. Set Variable `Currency` to the chosen item.
3. If Currency is EUR: Number 1. Otherwise Ask for Input (Number), prompt `EUR for 1 unit of selected currency`. End If. Set Variable `Rate` to If Result. Rate is manual and works offline.
4. List: Alimentation, Restaurant, Transport, Shopping, Loisirs, Santé, Logement, Autre. Choose from List. Set Variable `Category` to the chosen item. Custom categories may be added to this list manually.
5. Ask for Input (Text), prompt Note (optional; use '-' for no note). Set Variable `Note` to the result. Dictation on the keyboard can be used, subject to iOS language/offline support.
6. Current Date, Format Date (Custom, `yyyy-MM-dd'T'HH:mm:ss`).
7. Text: `QUICK|[Formatted Date]|[Amount]|[Currency]|[Rate]|[Category]|[Note]` (insert magic variables, not literal brackets). Avoid line breaks in notes. Amount must contain digits and optional decimal comma/point, no currency symbol or thousands separator.
8. Append to Text File, input Text, same local folder as wallet log, path `daily-quick.txt`, Make New Line on. Do not mix the two journals. Do not rewrite or publish them. Verify local folder access; no iCloud if strict local storage is required.
9. Home Screen > long press > Edit > Add Widget > Shortcuts > small widget > Add Widget > long press widget > Edit Widget > Add expense.
10. Daily > header > down-chevron button next to Settings. Pick daily-quick.txt, review and validate. Repeat with daily-wallet.txt as needed. Previously imported lines are ignored, including after deleting an expense; potential matches by exact EUR amount and date require confirmation. Import files one at a time, and review the second after validating the first. Keep both journals intact. There is no automatic access to local files from the PWA.

## Daily 4.3 — rapprochement des imports

L’import est accessible par le chevron vers le bas dans l’en-tête, à gauche des réglages. Les journaux Shortcuts existants restent compatibles. L’analyse couvre toutes les dates, sans limite d’ancienneté. Les identifiants déjà traités sont ignorés. Les correspondances de date identique et montant exact sont prioritaires ; une tolérance de ±1 € est activée par défaut (modifiable dans Réglages). Le rapprochement automatique exige une correspondance unique dans les deux sens. Les conflits restent en attente par défaut et peuvent être traités ultérieurement en réimportant le journal. Le montant Apple Pay prévaut sur la saisie approximative, y compris si le journal de saisie rapide est importé ensuite. La catégorie, la note et l’événement existants sont conservés. Le récapitulatif indique la variation du total historique avant validation. Les détails et l’annulation du dernier import sont accessibles dans Réglages ; l’annulation est bloquée si une dépense concernée a été modifiée depuis. La restauration d’une sauvegarde conserve les réglages et identifiants d’import, mais pas la possibilité d’annuler l’import antérieur. Aucune correspondance ne peut être garantie à partir des seuls montants et dates. Ne supprime pas les journaux et conserve une sauvegarde JSON privée avant une mise à jour.

## Daily 4.3.1 — en-tête
Le bouton d’import est désormais un chevron à gauche des réglages, sans texte visible. Aucune modification du stockage ou du rapprochement.

## Daily 4.3.2 — en-tête
Le bouton affiche de nouveau « Importer Apple Pay / raccourcis », avec un chevron de 12 px à côté des réglages. Stockage et logique inchangés.

## Version 4.3.3 — Apparence
Réglages → Apparence : huit couleurs, sélecteur personnalisé et réinitialisation. Fond OLED conservé. La préférence est stockée séparément sur chaque appareil et ne figure pas dans la sauvegarde financière JSON.

## Daily 5.0 — OLED Glass
Nouvelle carte d'accueil, budget restant, anneau de progression, animations, icônes SVG, cartes rétractables, préférences d'accueil, mode monochrome, gestes sur les histogrammes et le calendrier, carte thermique mensuelle et projection. La projection extrapole les dépenses courantes et ajoute les échéances futures, sans extrapoler les échéances déjà payées. L'intensité du calendrier est relative au maximum du mois. La vibration dépend du navigateur et n'est généralement pas disponible sur Safari iOS. Les effets de verre sont une approximation CSS, pas les composants natifs Apple. Les clés des dépenses et des imports sont inchangées. Sauvegarder en JSON avant de remplacer les huit fichiers sur GitHub.
