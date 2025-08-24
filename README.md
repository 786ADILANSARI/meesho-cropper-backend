# Meesho Auto Label Cropper (Pro)

## Backend (FastAPI)
1. Navigate to `backend/` folder.
2. Install Python dependencies: `pip install -r requirements.txt`
3. Run locally: `uvicorn main:app --reload`
4. Or deploy to Render:
   - Connect GitHub repo
   - Build: `pip install -r requirements.txt`
   - Start: `uvicorn main:app --host 0.0.0.0 --port 10000`

## Frontend (React)
1. Navigate to `frontend/` folder.
2. Install dependencies: `npm install`
3. Run locally: `npm start`
4. Deploy to Vercel/Netlify:
   - Build: `npm run build`
   - Set API URL in `App.js` to deployed backend URL
