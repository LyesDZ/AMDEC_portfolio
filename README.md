# AMDEC Terrain — signaler une anomalie à bord, depuis son téléphone

Preuve de concept d'une application de maintenance : le technicien saisit une fiche AMDEC sur le terrain, l'ingénieur la valide au bureau.

**Statut : PoC en cours de développement** (données entièrement fictives).

## Démonstration

**[▶ Voir la vidéo (66 secondes, sans son)](AMDEC_Terrain_demo.mp4)**

Parcours enregistré en local avec des données fictives ; la connexion est simulée.

## Aperçu

### Sur le téléphone du technicien

| Équipement | Saisie ou dictée | Notation | Récapitulatif |
|:---:|:---:|:---:|:---:|
| <img src="captures/1-telephone-equipement.png" width="200" alt="Choix de l’équipement"> | <img src="captures/2-telephone-saisie.png" width="200" alt="Saisie du symptôme"> | <img src="captures/3-telephone-notation.png" width="200" alt="Notation de la sévérité"> | <img src="captures/4-telephone-recapitulatif.png" width="200" alt="Récapitulatif de la fiche"> |

### Sur le PC de l’ingénieur

![File de validation](captures/5-bureau-validation.png)

![Registre AMDEC](captures/6-bureau-registre.png)

![Tableau de bord](captures/7-bureau-tableau-de-bord.png)

*Captures des écrans de l’application, avec des données de démonstration fictives.*


## Le problème

Rédiger un rapport d'anomalie prend du temps au technicien, les oublis sont fréquents et le vocabulaire varie d'une personne à l'autre.

## La réponse

- Saisie guidée en quelques écrans, avec de gros boutons utilisables avec des gants.
- Équipement choisi dans une arborescence du navire (inspirée d'ISO 14224) au lieu d'un texte libre.
- Dictée vocale pour les descriptions.
- Criticité calculée à partir de Sévérité × Occurrence × Détectabilité.
- Côté ingénieur : file de validation, renvoi d'une fiche avec motif, registre, export CSV et tableau de bord.

## Parcours d'une fiche

```mermaid
flowchart LR
    T[Technicien<br/>application Android] -->|envoie la fiche| API[API FastAPI]
    API --> DB[(PostgreSQL)]
    API --> I[Ingénieur<br/>interface PC]
    I -->|valide ou renvoie avec motif| API
```

## Choix techniques

| Besoin | Choix |
|---|---|
| Application mobile | HTML / JavaScript emballé avec Capacitor (APK Android) |
| API | Python, FastAPI |
| Base de données | PostgreSQL (`ltree` pour l'arborescence, `pg_trgm` pour la recherche) |
| Authentification | Supabase Auth, jetons JWT vérifiés par l'API |
| Déploiement prévu | Docker, Render (API), Vercel (pages), Supabase (base) |
| Qualité | Tests automatisés avec pytest et `node --test` |

## Ma démarche

- Spécifications écrites avant le code : une fiche par fonctionnalité, avec ses critères de validation.
- Schéma de données validé table par table.
- Maquette testée sur un vrai téléphone avant de construire l'application.
- Développement assisté par IA (Claude Code), sous mes spécifications et mes validations.

## Avancement

| Étape | État |
|---|---|
| Base de données et jeu de données fictif | Terminé |
| API et authentification | Développé et testé en local |
| Interface ingénieur (PC) | Développée, vérification partielle |
| Application Android | Développée, essai avec l'API hébergée à faire |
| Mise en ligne | À faire |
| Photos et tableaux de bord Metabase | À faire |


Le code source est dans un dépôt privé ; je peux le présenter en entretien.
