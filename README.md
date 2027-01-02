# gearvr-revival-compat
List of GearVR games playable

La liste est dans [jeux.csv](jeux.csv). L'application la relit à chaque ouverture et affiche le résultat sur chaque jeu.

Ce dépôt ne contient que des résultats d'essais : ni jeu, ni lien de téléchargement.

| Colonne | Contenu |
|---|---|
| Jeu | Nom, pour les humains |
| Identifiant | Identifiant Android du jeu. Plusieurs éditions : séparer par une espace |
| En 360, En casque | Un des mots ci-dessous. Vide : pas encore essayé |
| Version | Dernière version de GearVR Revival avec laquelle le jeu a été lancé |
| Date | Jour de l'essai, jj/mm/aaaa |
| Commentaire | Affiché dans la fiche du jeu. Entre guillemets s'il contient une virgule |
| Modules | Corrections à forcer pour ce jeu, séparées par une espace : `profondeur`, `gles31`, `une_vue` ou `sans_lissage`, suivi de `=oui` ou `=non`. Vide : automatique |
| Contrôleur | `Requis` si le jeu réclame un contrôleur. Vide : rien à signaler |

| Mot | Sens |
|---|---|
| Jouable | Quelqu'un y a vraiment joué |
| Se lance | Une image s'affiche, rien de plus n'a été vérifié |
| Instable | Parfois oui, parfois non |
| Défaut | Se lance, mais quelque chose empêche d'y jouer normalement |
| Plante | Se ferme ou reste figé |
| Bloqué par Oculus | S'arrête faute de service Oculus |

Ne pas renommer les colonnes : l'application les cherche par leur titre.
