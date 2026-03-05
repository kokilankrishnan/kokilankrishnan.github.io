# Kokilan K — Portfolio & Blog

Personal portfolio and blog hosted on GitHub Pages.

## How to Deploy on GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. Name the repo `<your-username>.github.io` (for a user site) **or** any name like `kokilan-blog` (for a project site)
3. Set it to **Public**
4. Click **Create repository**

### Step 2: Push This Code
```bash
cd kokilan-blog
git init
git add .
git commit -m "Initial commit: portfolio and blog site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose `main` branch and `/ (root)` folder
4. Click **Save**
5. Your site will be live at `https://<your-username>.github.io/` (user site) or `https://<your-username>.github.io/<repo-name>/` (project site)

### Step 4 (Optional): Custom Domain
1. Add your domain to the `CNAME` file
2. Configure DNS with your domain registrar
3. Enable HTTPS in GitHub Pages settings

## File Structure
```
kokilan-blog/
├── index.html              # Main portfolio page
├── assets/
│   ├── css/
│   │   ├── style.css       # Main stylesheet
│   │   └── blog-post.css   # Blog post styles
│   └── js/
│       └── main.js         # Theme toggle, nav, animations
├── blog/
│   ├── soc2-lessons-learned.html
│   ├── cloud-security-posture.html
│   └── cissp-journey.html
├── .nojekyll               # Tells GitHub not to use Jekyll
├── CNAME                   # Custom domain (optional)
└── README.md
```

## Adding New Blog Posts
1. Duplicate any file in `blog/` as a template
2. Update the title, tag, meta info, and body content
3. Add a new card in `index.html` under the Blog section
4. Commit and push

## Features
- Dark/light theme toggle with localStorage persistence
- Fully responsive design
- Scroll-triggered animations
- Active nav link highlighting
- Mobile hamburger menu
- Clean timeline for work experience
- Blog post template system
