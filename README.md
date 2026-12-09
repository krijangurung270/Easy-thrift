# EASY THRIFT – Good Finds. Better Prices.

## Setup

### Frontend
Open `easy-thrift/index.html` in a browser. No build step required.

### Backend
1. `cd backend`
2. `npm install`
3. Create MySQL database and run `schema.sql`.
4. Copy `.env.example` to `.env` and fill credentials.
5. `npm run dev`

### Deployment
- Frontend: deploy static files to Netlify/Vercel/GitHub Pages.
- Backend: deploy to Render/Railway/Heroku with env vars.
- Database: managed MySQL (PlanetScale/RDS).
- Enable HTTPS and configure CORS to frontend origin.