# Relief Graphite — thème Home Assistant

Un thème sombre « en relief » pour Home Assistant. Le fond est graphite, les cartes ont un dégradé, une ombre portée et un liseré de lumière en haut. Les accents sont cyan et bleu électrique.

Le fichier contient deux variantes :

| Thème | Fond |
|---|---|
| **Relief Graphite** | dégradé graphite uni |
| **Relief Graphite+** | fond low-poly gris, cartes un peu plus claires, ombres plus marquées |

Le thème règle aussi les cartes **Mushroom** et **Bubble Card** : fonds, pastilles et pop-ups.

## Installation

1. Copier `themes/relief_graphite.yaml` dans le dossier `/config/themes/` de Home Assistant.
2. Pour la variante **+**, copier `www/fonds/lowpoly_graphite.svg` dans `/config/www/fonds/`. Créer le dossier `fonds` s'il n'existe pas.
3. Vérifier que `configuration.yaml` charge bien les thèmes :
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
4. Recharger les thèmes avec **Outils de développement → Actions → `frontend.reload_themes`**. Un redémarrage marche aussi, et il est obligatoire si le dossier `www` vient d'être créé.
5. Choisir le thème :
   - pour vous : **Profil → Thème → Relief Graphite+** ;
   - pour un tableau de bord : en mode édition, ⋮ → **Modifier** la vue → **Thème**.

## Si les cartes ne changent pas de couleur

Le thème ne peut pas passer devant un style écrit directement dans une carte. Les cartes qui ont un `card_mod` avec un fond forcé gardent ce fond, par exemple :

```yaml
card_mod:
  style: |
    ha-card {
      background: #355c7d !important;
    }
```

Pour qu'elles suivent le thème, il faut retirer ces lignes `background`, ou les remplacer par `var(--ha-card-background)`.
