# COVID.NoSQL — Plateforme de Suivi Pédagogique

> Base de données orientée documents pour le suivi de l'assiduité et des interactions étudiantes durant les séances d'enseignement à distance.

---

## Présentation

**COVID.NoSQL** est un système de gestion pédagogique conçu pour le département d'Informatique. Il permet d'enregistrer la présence des étudiants ainsi que leurs interactions (questions, commentaires, likes) lors des séances de Cours et de TP — le tout modélisé sous forme de documents JSON, dans l'esprit de MongoDB.

Ce projet a été réalisé dans le cadre du module **BD NoSQL** (M2 ASD) encadré par M. Djouadi.

---

## Collections

| Collection | Description |
|---|---|
| `users` | Tous les acteurs — enseignants et étudiants |
| `structure` | Hiérarchie académique — Spécialité → Modules |
| `activite_covid` | Séances (Cours/TP) avec interactions embarquées |

---

## Conception du Modèle de Données

### Stratégie d'Embarquement — `activite_covid`
Les questions, commentaires et likes sont directement embarqués dans le document de chaque séance. Cela exploite la **localité des données** : une question n'a aucune valeur sémantique en dehors de sa séance, donc un seul accès disque suffit pour récupérer le contexte complet.

> Une approche SQL classique nécessiterait 5 tables et 4 jointures pour reconstituer la même vue "mur de séance". Sur de grands volumes, le modèle document offre un accès en O(1) par identifiant, contre un coût de jointure prohibitif.

### Stratégie de Référencement — `users`
Les utilisateurs sont référencés par `_id` dans les documents de séance plutôt qu'embarqués. Un étudiant participant à de nombreuses séances, copier ses données engendrerait une duplication massive et des **anomalies de mise à jour** (ex. : changer un mot de passe imposerait une mise à jour en cascade sur des centaines de documents).

### Polymorphisme Sans Schéma
Les séances de Cours et de TP partagent des champs communs mais diffèrent structurellement. Les champs creux (questions sans réponse, séances sans interaction) ne coûtent rien dans un modèle sans schéma — contrairement aux NULL SQL qui occupent de l'espace dans des tables rigides.

---

## Structure du Projet

```
covid-nosql/
├── users.json              # Enseignants et étudiants
├── structure.json          # Spécialité et définitions des modules
└── activite_covid.json     # Séances avec interactions Q&R embarquées
```

---

## Scénario du Jeu de Données

Les données couvrent le module **BD NoSQL** (M2 ASD) :

- **1 séance de Cours** — 3 questions, 2 réponses enseignant, commentaires et likes
- **1 séance de TP** — 1 question sans réponse avec commentaire d'un pair
- **1 séance de TP** — aucune question (mur vide)

---

## Choix Techniques Clés

- **Clés `_id` fonctionnelles** (`ens_djouadi`, `etu_Oussama`) plutôt que des UUID aléatoires — améliore la lisibilité des références inter-documents
- **Champ `role`** sur les utilisateurs pour gérer les droits d'accès (qui peut répondre, qui peut liker)
- **Atomicité au niveau du document** — la mise à jour d'un like sur une séance ne bloque pas l'accès aux autres collections, favorisant la scalabilité horizontale

---
