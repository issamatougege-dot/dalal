# Dalal

L'appli gratuite du quotidien à Dakar et Abidjan : prix justes des trajets, coupures de courant et d'eau, urgences et pharmacies de garde, démarches administratives, tontine, budget, fêtes et heures de prière.

- Fonctionne dans le navigateur du téléphone, s'installe sur l'écran d'accueil et marche **sans connexion**.
- Chaque information indique sa source : *Officiel*, *Saisi par vous* ou *Exemple*.
- Les coupures et prix payés sont partagés **anonymement** entre voisins (pays, quartier, heure ; jamais le prénom).

## Fichiers
- `index.html` : l'appli (un seul fichier, aucune dépendance).
- `config.js` : adresse et clé publique du serveur de partage (Supabase).
- `sw.js`, `manifest.webmanifest`, icônes : installation et hors ligne.
- `supabase/schema.sql` : tables, règles d'accès et statistiques du serveur.

## Mise à jour des données
Les prix officiels (carburant, riz), numéros et dates sont vérifiés toutes les deux semaines.
