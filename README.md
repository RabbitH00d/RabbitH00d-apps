# Rabbit's Apps

Toutes mes petites applis, publiées avec GitHub Pages : https://rabbith00d.github.io/RabbitH00d-apps/

Chaque appli vit dans son dossier, avec son propre `manifest.webmanifest` et ses icônes : sur Android, chacune s'installe séparément depuis Chrome.

| Dossier | Appli | Données |
|---|---|---|
| `projets/` | Mes projets : suivi de projets, priorités, rappels | Supabase (projet `apps`, table `projets`, accès limité au compte connecté) |
| `pense-bete/` | Pense-bête : capture rapide de choses à faire (`!` urgent, `#étiquette`, dictée) | Supabase (projet `apps`, table `pense_bete`, accès limité au compte connecté) |
| `semaine/` | Ma semaine : choses à faire par jour (sans horaire), saisie naturelle (« demain », « samedi », « ce soir »), report au lendemain en un geste, bloc « En retard » | Supabase (projet `apps`, table `semaine`, accès limité au compte connecté) |
| `reunions/` | Réunions d’asso : boîte à sujets remplie pendant la semaine ; en réunion une carte par sujet (notes, tâches « @Prénom », ⭐ intéressés, « + Sujet » quand ça part ailleurs) ; récap au format WhatsApp ; « Qui fait quoi » et « Qui est intéressé par quoi » par asso ; sujets non traités renvoyés dans la boîte ; plusieurs assos | Supabase (projet `apps`, tables `assos` et `asso_reunions`, accès limité au compte connecté) |
| `decouverte-maker/` | Découverte maker : une découverte par jour | `decouverte-maker/decouvertes.json`, complété chaque matin par une tâche programmée |

Style des icônes : carré de couleur pleine, pictogramme blanc simple, une couleur par appli.

`.github/workflows/garde-eveil.yml` appelle la base Supabase chaque jour pour éviter sa mise en pause (offre gratuite).
