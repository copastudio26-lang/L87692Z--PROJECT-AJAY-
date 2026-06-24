# Ajay Dev Portfolio 🚀

A personal portfolio and project showcase website built with **Flask + Tailwind CSS**.

## 📁 Project Structure

```
portfolio/
├── app.py                  # Main Flask application
├── requirements.txt
├── instance/
│   └── data.json           # Auto-created on first run (project data)
├── static/
│   ├── css/style.css
│   ├── js/main.js
│   └── uploads/
│       ├── zips/           # Uploaded .zip source files
│       └── thumbnails/     # Project thumbnails
└── templates/
    ├── base.html
    ├── index.html
    ├── project_detail.html
    ├── 404.html
    └── admin/
        ├── login.html
        ├── dashboard.html
        ├── project_form.html
        └── profile_form.html
```

## ⚡ Quick Start (Local)

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the server
python app.py

# 3. Open in browser
http://localhost:5000

# Admin panel
http://localhost:5000/admin/login
# Default: username=ajay, password=admin123
```

## 🔐 Change Admin Credentials

Set environment variables before running:

```bash
export ADMIN_USERNAME="yourname"
export ADMIN_PASSWORD="your-secure-password"
export SECRET_KEY="a-random-secret-key-for-sessions"
python app.py
```

## 🌐 Deploy to Render (Free)

1. Push this folder to a GitHub repo
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your GitHub repo
4. Build command: `pip install -r requirements.txt`
5. Start command: `gunicorn app:app`
6. Add environment variables: `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `SECRET_KEY`

## 🌐 Deploy to Vercel

Vercel works best with a `wsgi.py` adapter. Or use **Railway** / **Fly.io** for easier Flask deployment.

## ✅ Features

### Public
- 🏠 Hero landing page with skills terminal card
- 🗂️ Projects grid with search & tag filter
- 📄 Detailed project page (description, steps, code preview, YouTube embed)
- ⬇️ One-click ZIP download with download counter
- 🔗 Social media links (GitHub, YouTube, Instagram, Facebook)

### Admin Panel
- 🔒 Password-protected login (session-based auth)
- ➕ Add / ✏️ Edit / 🗑️ Delete projects
- 📁 Upload ZIP files and thumbnail images
- 🧑 Edit public profile (bio, skills, social links)
- 📊 Dashboard with stats (total projects, downloads, top project)

## 🛠️ Customisation

- Change colours in `static/css/style.css` and `templates/base.html` (Tailwind config)
- Profile defaults are in `app.py` → `_default_profile()`
- All data stored in `instance/data.json` (portable, no DB needed)
