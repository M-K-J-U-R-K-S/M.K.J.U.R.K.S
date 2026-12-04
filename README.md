# Pump Check — J.U.R.K.K.S

Pump Check is a web app that combines gym discovery and reviews, workout tracking, calorie tracking, and community workout plans. Built by Team J.U.R.K.K.S for the CMPE 131 term project. The backend is FastAPI (Python) and the frontend is plain HTML, CSS, and JavaScript. `/docs` shows the implemented API request and response shapes.

**Live demo:** Frontend: https://YOUR-FRONTEND.onrender.com · API docs: https://YOUR-BACKEND.onrender.com/docs (the free servers sleep when idle, so the first load can take about 30 seconds)

## How to install and run

**Requirements:** Python 3.12 or newer, a Supabase project, and a free USDA FoodData Central API key. Node.js is optional (JavaScript tests only). GROQ API key, 

1. Install the backend packages from the repository root:
   - `python -m venv venv`
   - Activate it: `venv\Scripts\Activate.ps1` (Windows PowerShell) or `source venv/bin/activate` (Mac/Linux)
   - `pip install -r requirements-dev.txt` (needed to match our exact library/requirements)
2. Copy `.env.example` to `.env` and fill in `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `DATABASE_URL`, and `USDA_API_KEY` (also `GROQ_API_KEY` if you want the Groq feature). Create the tables by running `backend/schema.sql` in the Supabase SQL Editor, and run `backend/setup/storage.sql` for review photos.
3. Start the backend: `python -m uvicorn app.main:app --app-dir backend --reload` (API docs at http://127.0.0.1:8000/docs).
4. In a second terminal, start the frontend: `python -m http.server 5500 --directory frontend`, then open http://127.0.0.1:5500/login.html. If you have the Live Server extension in VS Code, you can right-click `login.html` and choose "Open with Live Server" instead.
5. Run the tests: `python -m pytest` (and `node --test frontend/api.test.mjs` if Node is installed).