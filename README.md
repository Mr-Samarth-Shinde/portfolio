# Samarth Shinde — Portfolio

Personal cybersecurity portfolio for Samarth Shinde, Junior Penetration Tester.

## 🚀 Deploy on Render (Free)

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "init: portfolio"
git remote add origin https://github.com/Mr-Samarth/portfolio.git
git push -u origin main
```

### Step 2 — Deploy on Render
1. Go to [render.com](https://render.com) and sign in with GitHub
2. Click **New → Web Service**
3. Select your `portfolio` repository
4. Render auto-detects `render.yaml` — just click **Deploy**
5. Your site is live at `https://samarth-portfolio.onrender.com`

## 📁 File Structure
```
samarth-portfolio/
├── index.html        # Portfolio (resume PDF embedded inside)
├── app.py            # Flask server
├── requirements.txt  # Python deps
├── render.yaml       # Render config
└── .gitignore
```

## 🔧 Local Preview
```bash
pip install flask gunicorn
python app.py
# Open http://localhost:5000
```
