# Données

## Où sont les fichiers ?

Dans l'onglet **Files** de la compétition, téléchargez :
- **Public Data** : les données, un dossier par phase (`public_data/`) ;
- **Starting Kit** : les programmes de départ (`baselines.py`, `evaluate_dev.py`) et des exemples de soumission (`starting_kit/`).

Dans chaque dossier de phase, il y a trois sortes de fichiers :

| Fichier | Rôle | Réponses ? |
|---|---|---|
| `train` | **Entraînement** : pour apprendre | oui |
| `dev` | **Développement** : pour vous tester pendant que vous travaillez | oui |
| `test_inputs` (ou `test_texts`) | **Test** : ce que vous prédisez et envoyez sur Codabench | non, cachées |

Les réponses du test sont cachées : seul Codabench les connaît et calcule votre score.

Tous les fichiers sont des CSV en UTF-8 avec une ligne d'en-tête.

## Calculer votre score sur le jeu de développement

Le fichier `dev` a des réponses : vous pouvez donc mesurer vos résultats vous-même, sans Codabench. Depuis le dossier `starting_kit/` :

```
python evaluate_dev.py phase1 mes_predictions.csv ../public_data
```

Remplacez `phase1` par `phase2` ou `phase3`. Votre fichier doit contenir une ligne par `row_id` de `dev.csv` (phases 1-2) ou de `dev_texts.csv` (phase 3), avec les mêmes colonnes que pour une soumission. Le score est calculé par le même programme que sur Codabench, mais sur le jeu de développement : ce n'est pas le score du classement.

## Liens utiles
- Parcourir les données d'entraînement dans le navigateur : https://emanuelaboros.github.io/ledger-detectives/
- Code du kit (`baselines.py`, `evaluate_dev.py`) : https://github.com/EmanuelaBoros/ledger-detectives

## Phase 1 : `public_data/phase1_direction/`
`train.csv` (59 lignes) et `dev.csv` (14) sont étiquetés ; `test_inputs.csv` (19) ne l'est pas.
Colonnes : `row_id`, `domain` (`GA` assemblée générale / `PRESSE`), `pre_context`, `span_text`, `post_context`, `e1_event`, `e2_event`, et `rel_type` (fichiers étiquetés). Les événements sont les étiquettes courtes des annotateurs, dans l'ordre de mention. Classes très déséquilibrées : la plupart des lignes sont `CAUSES`.

## Phase 2 : `public_data/phase2_stance/`
`train.csv` (77), `dev.csv` (29), `test_inputs.csv` (23). Mêmes colonnes de texte, étiquette `stance` dans {`LEGITIMATE`, `NA`}.
Une troisième étiquette, `ILLEGITIMATE`, existe dans le schéma d'annotation, mais il n'y a qu'un seul exemple : elle est écartée de ce pilote.

## Phase 3 : `public_data/phase3_actors/`
`{train,dev}_texts.csv` et `test_texts.csv` contiennent `row_id`, `domain` et `text` (contexte avant, passage et contexte après, séparés par une ligne vide). `{train,dev}_spans.csv` donnent les spans de référence sous forme de décalages de caractères `start`, `end` dans `text` (fin exclue, premier caractère = 0), avec la chaîne du span.
Ces spans sont les passages du texte où l'on retrouve les acteurs de chaque événement (les annotateurs les appellent des « preuves »). Un span ne nomme pas toujours l'acteur : par exemple « Le dividende brut a été maintenu à 100 fr. » renvoie aux actionnaires sans les nommer. Ce sont des segments (médiane d'environ 40 caractères), parfois des groupes nominaux comme « la clientèle », parfois des propositions plus longues. Ce ne sont pas des annotations exhaustives d'entités : les autres acteurs du texte ne sont pas marqués. La catégorie d'un span n'est pas évaluée.

## Lire les données
`NA` est une vraie étiquette, pas une valeur manquante. Avec pandas : `pd.read_csv(chemin, keep_default_na=False)`. Les textes sont des transcriptions historiques corrigées après OCR et peuvent contenir des erreurs.

## Limites connues
- Les passages au texte identique restent dans le même découpage, mais 119 des 159 lignes sources viennent d'une seule assemblée générale de 1934 : l'entraînement et le test partagent donc des documents.
- Les étiquettes proviennent d'un classeur d'annotation antérieur à la version 2 du guide ; elles ont été normalisées par les organisateurs et certaines étaient incohérentes.
