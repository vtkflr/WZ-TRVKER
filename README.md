# W4RZ0NE TRVCK3R

Centre de commande et tracker Call of Duty: Warzone, adapté sous l'identité **W4RZ0NE TRVCK3R**. Interface gaming néon avec palette principale rose `#FF39B8`, violet `#922BFF` et noir `#08080D`.

## Fonctionnalités présentes dans cette archive

- Tableau de bord et suivi des statistiques de match.
- Profils, codes d'invitation, amis et statistiques partagées.
- Méta des armes, défis hebdomadaires et saisonniers.
- Progression des camouflages, textures PNG et récompenses XP.
- Application web installable (PWA) et cache hors ligne.
- Intégration Supabase pour les fonctionnalités cloud.

## Lancer en local

Ouvre `index.html` dans un navigateur, ou lance un serveur statique depuis ce dossier :

```bash
python -m http.server 8000
```

Puis visite `http://localhost:8000`.

## Publier sur GitHub Pages

1. Crée un dépôt GitHub nommé `W4RZ0NE-TRVCK3R` (ou un autre nom).
2. Envoie **tout le contenu** de cette archive à la racine de la branche `main`, y compris les fichiers cachés et `assets/`.
3. Dans **Settings → Pages**, choisis **GitHub Actions** comme source.
4. Le workflow `.github/workflows/deploy-pages.yml` publiera automatiquement le site à chaque push sur `main`.

## Supabase

Le projet inclut `supabase/schema.sql` et une configuration Supabase côté navigateur. La clé `anon/publishable` est destinée à être publique, mais les politiques RLS du schéma doivent être appliquées et vérifiées avant d'utiliser des données réelles. N'ajoute jamais de clé `service_role` dans le code client.

Pour activer la base, ouvre l'éditeur SQL de ton projet Supabase et exécute `supabase/schema.sql`.
