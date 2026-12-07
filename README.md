# OmyTelecom — Website

Static login + home page for OmyTelecom. Ready to deploy on GitHub Pages.

## File structure

```
OmyTelecom/
├── index.html            ← root redirect (sends to Templates/)
└── Templates/
    ├── index.html        ← Login page (entry point)
    ├── home.html         ← Home page (role-based menu)
    ├── style.css         ← Login page styles
    ├── home.css          ← Home page styles
    └── Logo.png          ← Site logo
```

## Role-based menu

- **Admin** → sees all menu items.
- **Salesman 01 / 02** → sees only Home, Product Sell, Total Stock, Log Out.

The selected role is passed to `home.html?role=...` and also kept in `localStorage`.
This is client-side only; real security needs a backend.

## Deploy on GitHub Pages

### Option A — publish the whole project (root)

1. Create a new repository on GitHub.
2. Push this project to it:
   ```bash
   git init
   git add .
   git commit -m "OmyTelecom site"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → **Source: Deploy from a branch** →
   Branch **main**, folder **/ (root)** → **Save**.
4. Wait a minute, then open:
   `https://<username>.github.io/<repo>/`
   (it redirects to `Templates/`)

### Option B — publish only the Templates folder

Upload the **contents of `Templates/`** to the repository root
(so `index.html`, `home.html`, `style.css`, `home.css`, `Logo.png` sit at the root),
then enable Pages with folder **/ (root)**.

Site URL: `https://<username>.github.io/<repo>/`

## Local preview

Just open `Templates/index.html` in a browser.
