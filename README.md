# Diet Recommendation System

A web app that suggests recipes for a daily meal plan from a person's age,
height, weight and activity level, or from target nutrition values.

## Credit

**This is not my original project.** It is a modified copy of
[zakaria-narjis/Diet-Recommendation-System](https://github.com/zakaria-narjis/Diet-Recommendation-System)
by Zakaria Narjis, used under the [Apache License 2.0](LICENSE). Most of the code,
the recommendation approach and the assets are his. See [NOTICE](NOTICE) for the
changes made here and [CITATION.cff](CITATION.cff) to cite the original.

## How it works

1. BMR is estimated with the Mifflin-St Jeor equation and multiplied by an
   activity factor; a weight-loss factor gives the calorie target.
2. The target is split across 3, 4 or 5 meals.
3. For each meal, nutrition values are sampled from fixed ranges, and the nearest
   recipes are found with scikit-learn `NearestNeighbors` (cosine distance on
   standardised nutrition columns).

There is no trained model and no evaluation of recommendation quality. This is
not medical or dietary advice.

## Tech stack

FastAPI, pandas, scikit-learn, React, TypeScript, Vite, Tailwind CSS, Docker

## Run locally

```bash
docker compose up --build        # frontend on :80, API on :8080
```

Or separately:

```bash
cd FastAPI_Backend
pip install -r requirements.txt
uvicorn main:app --port 8080

cd react_frontend
npm install
npm run dev                      # http://localhost:3000
```

The streamlit app in `Streamlit_Frontend/` is the original author's alternative UI.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `DATASET_MAX_ROWS` | 20000 | Recipes loaded from `Data/dataset.csv` (limits memory) |
| `LOAD_RECIPE_INSTRUCTIONS` | true | Load the cooking steps |
| `ALLOWED_ORIGINS` | local dev URLs | Comma-separated CORS origins |
| `ALLOWED_ORIGIN_REGEX` | `*.vercel.app` | Extra CORS pattern |
| `VITE_API_URL` | (frontend) | Backend URL |

Recipe images are looked up by recipe name on TheMealDB, with stock-photo
fallbacks, so most pictures are illustrative.

## Tests

```bash
cd FastAPI_Backend
pip install -r requirements.txt -r requirements-dev.txt
pytest tests
```
