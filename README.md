# Dinner Plan

Pick meals, get a combined grocery list. A static site (no backend) meant
for GitHub Pages.

## Using it

- Select recipes on the **Recipes** tab, then open **Grocery** to see the
  merged list grouped by category.
- Selected recipes are stored in the URL hash (`#slug1,slug2`). Use **Share**
  to send the list to another device.
- Checked items and custom extras are saved per device in `localStorage`.

## Running locally

The app fetches JSON files, so serve it over HTTP rather than opening the file
directly:

```sh
python3 -m http.server
```

Then visit <http://localhost:8000>.

## Adding recipes

Import from a site that publishes schema.org Recipe data (e.g., AllRecipes):

```sh
python3 tools/import_recipe.py <URL>
```

This writes `recipes/<slug>.json` and adds the slug to `recipes/index.json`.
Review the result, since ingredient categories are guessed from keywords.

To add one by hand, create `recipes/<slug>.json` and add the slug to
`recipes/index.json`:

```json
{
  "name": "Lemon Garlic Chicken",
  "description": "Quick weeknight chicken.",
  "servings": 3,
  "prepTime": "25 min",
  "tags": ["chicken", "quick"],
  "ingredients": [
    { "name": "Butter", "amount": "2", "unit": "tablespoons", "category": "dairy" }
  ]
}
```

Categories: `produce`, `meat`, `dairy`, `herbs`, and `pantry`.
