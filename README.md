# Tanseeq Backend

REST API for the [Tanseeq](https://github.com/ahmedmsaaid/tanseeq_app) admission predictor. Stores Egyptian university faculties with their minimum admission scores per year and section, and answers prediction and recommendation queries.

**Deployed:** https://tanseeq-back-end.vercel.app

## Stack

Node.js · TypeScript · Express · MongoDB (Mongoose) · Vercel

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/api/faculties` | List faculties |
| `GET` | `/api/faculties/:id` | One faculty |
| `POST` | `/api/predict` | Acceptance prediction for a score and section |
| `POST` | `/api/recommend` | Recommended faculties for a student |

## Data model

A faculty has a university, city, category (Medical, Engineering, Computer Science, Humanities, Business, Science), education type, duration, career opportunities, and a list of minimum scores:

```ts
{ year, section: 'science_nature' | 'science_math' | 'literary', maxScore, minimumDegree, minimumPercent }
```

## Running it

```bash
npm install
# create .env with MONGODB_URI
npm run seed   # load faculty data
npm run dev
```
