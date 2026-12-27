# MuscleCoach Plus

Application web de musculation « prête à l'emploi » : 8 groupes musculaires, 40 exercices détaillés, un chronomètre de repos, un suivi de progression et un exemple de semaine d'entraînement. Tout tient dans un seul fichier `index.html`, sans dépendance ni build : il suffit d'ouvrir la page ou de l'héberger telle quelle.

## Fonctionnalités

- **Accueil** : vue d'ensemble des 8 groupes musculaires avec la progression de chacun (0/5, 2/5…) et les chiffres clés du programme.
- **Programme** : pour chaque groupe, 5 exercices avec matériel, description, séries, répétitions, temps de repos et conseils techniques. Trois niveaux (Débutant, Intermédiaire, Doux / reprise) ajustent le volume de séries, et le programme se filtre par matériel (machines, haltères / poids du corps) ou par recherche texte.
- **Illustrations anatomiques** : chaque exercice affiche une illustration réaliste du mouvement, étiquetée par famille (poussée horizontale, tirage vertical, flexion du genou…) avec la zone musculaire principalement sollicitée mise en évidence en vert. Ce sont des reconstitutions pédagogiques, pas une analyse biomécanique.
- **Validation** : on coche un exercice, ou tout un groupe d'un seul geste. La progression est conservée sur l'appareil et rechargée à la prochaine visite.
- **Suivi** : nombre d'exercices validés sur 40, barre de progression, historique des 7 derniers jours, objectif hebdomadaire de séances réglable et progression détaillée par groupe.
- **Export CSV** : un bouton télécharge le suivi complet (état des 40 exercices, séries, répétitions, historique des 7 jours) dans un fichier CSV prêt pour un tableur, séparateur point-virgule et encodage UTF-8 avec BOM.
- **Chronomètre de repos** : durées de 45, 60, 90 ou 120 secondes, démarrage / pause, +15 s, réinitialisation, alerte sonore et vibration en fin de repos.
- **Semaine type** : trois séances (haut du corps, bas du corps, bras et rappel) avec accès direct aux groupes concernés.
- **Application installable** : manifeste, icônes et service worker permettent de l'ajouter à l'écran d'accueil et de la consulter hors ligne.
- **Accessibilité et confort** : navigation clavier, libellés ARIA, respect de la préférence « réduire les animations », interface responsive du mobile au grand écran.

## Structure

```
index.html              application complète (HTML, CSS, JavaScript)
manifest.webmanifest    métadonnées de l'application installable
sw.js                   service worker (cache de la coquille applicative)
icon.svg                icône vectorielle
icons/                  icônes PNG 192/512 px et icône Apple
img/exercises/          illustrations des 14 familles de mouvements (JPEG 1120×630)
```

## Utilisation locale

Aucune installation n'est nécessaire :

```bash
# ouvrir directement le fichier
open index.html

# ou servir le dossier (recommandé pour le service worker)
python3 -m http.server 3000
```

Puis ouvrir <http://localhost:3000>.

## Déploiement sur GitHub Pages

1. Pousser les fichiers à la racine du dépôt.
2. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/ (root)`.
3. L'application est publiée sur `https://<compte>.github.io/musclecoach/`.

Le fichier `.nojekyll` présent à la racine évite tout traitement Jekyll inutile des fichiers statiques.

## Données et confidentialité

Aucun compte, aucun serveur, aucune requête réseau : la progression, l'historique et les préférences sont stockés uniquement dans le `localStorage` du navigateur, sous la clé `musclecoach.v3`. Le bouton « Effacer le suivi » du tableau de bord efface les exercices validés et l'historique après confirmation, en conservant l'objectif hebdomadaire. Les données d'une ancienne version (`mc2done`) sont migrées automatiquement. Le bouton « Exporter mon suivi en CSV » génère le fichier localement, sans envoi sur un serveur.

## Avertissement

Les consignes, charges et temps de repos sont donnés à titre indicatif. Échauffez-vous, adaptez les charges à votre condition physique et arrêtez l'exercice en cas de douleur inhabituelle. En cas de pathologie, de grossesse, de reprise après blessure ou de doute sur votre pratique, demandez l'avis d'un professionnel de santé.
