# MonBudget BF

Application web progressive de gestion financière personnelle, en FCFA.

## Contenu
- `index.html` : application complète (interface et logique).
- `manifest.webmanifest`, `sw.js`, `icon.svg` : installation PWA et cache hors ligne.
- `supabase-schema.sql` : table de synchronisation privée avec politiques RLS.

## Publication GitHub Pages
1. Décompresser le dossier.
2. Déposer les fichiers à la racine du dépôt GitHub (ou dans le dossier publié).
3. Commit / Push.
4. Dans Settings > Pages, activer le déploiement depuis la branche voulue.
5. Ouvrir l'adresse HTTPS publiée. L'installation PWA et le service worker nécessitent HTTPS.

## Utilisation hors ligne
L'application conserve les données sur l'appareil avec IndexedDB (repli localStorage). Une sauvegarde JSON est disponible dans Paramètres. Les données ne sont pas envoyées ailleurs en mode local.

## Synchronisation multi-appareils (configuration nécessaire)
1. Créer un projet Supabase.
2. Ouvrir SQL Editor et exécuter `supabase-schema.sql`.
3. Dans Authentication, configurer les méthodes e-mail et les URL autorisées (ajouter l'URL GitHub Pages).
4. Dans l'application > Paramètres, saisir Project URL et la clé publique anon/publishable.
5. Créer un compte puis se connecter sur chaque appareil avec le même compte.
6. Utiliser « Synchroniser maintenant » après la première connexion.

La clé `service_role` ne doit JAMAIS être mise dans le navigateur ou dans GitHub.
La synchronisation de cette première version utilise une stratégie simple de version la plus récente. Si une version distante est plus récente, l'application demande confirmation avant de la charger. Éviter les modifications simultanées sur plusieurs appareils avant une synchronisation.

## Limites de cette première version
- Les soldes des comptes sont des soldes de référence saisis manuellement ; les opérations ne les recalculent pas automatiquement.
- Les valeurs des investissements sont saisies manuellement ; aucun cours de marché n'est récupéré.
- Les données importées remplacent les données locales après confirmation.
- Les virements entre comptes, les dettes détaillées et les exports PDF/Excel pourront être ajoutés dans une version ultérieure.


## Mise à jour Statistiques
- Ajout d'un onglet Statistiques avec filtre de période.
- Indicateurs calculés à partir des opérations, de l'épargne, des investissements, des actifs et dettes renseignés.
- Graphiques de flux financiers et répartition des dépenses.
- Suivi des budgets par catégorie et conseils automatiques.
- Les chiffres de l'interface proviennent des données enregistrées dans l'application.


## Harmonisation des couleurs
- Revenus : vert.
- Dépenses : rouge corail.
- Épargne : bleu.
- Investissements : violet.
- Le code couleur est appliqué aux indicateurs, graphiques, icônes et suivis correspondants.
