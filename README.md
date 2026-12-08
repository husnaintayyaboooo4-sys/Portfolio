# Husnain Tayyab — Portfolio Website

Files:
- index.html   -> the whole website (HTML, CSS, JavaScript)
- avatar.jpg   -> round profile photo (hero + navbar)
- og-image.jpg -> preview picture when the link is shared on WhatsApp / LinkedIn
- favicon.png  -> small icon in the browser tab

## Run in terminal (pick ONE)

### Option 1 — Python
    cd husnain-portfolio
    python -m http.server 3000
Open http://localhost:3000 in your browser.

### Option 2 — Node.js
    cd husnain-portfolio
    npm start
Open http://localhost:3000 in your browser.

### Option 3 — VS Code
Open the folder, right-click index.html -> "Open with Live Server".

(You can also just double-click index.html.)

## Edit your content
In index.html, search for these and change them:
- `const P=[`       -> your projects (title, description, tech, links)
- `const skills=[`  -> your skills and percentages
- "Experience" section -> your work experience

## Put it online (GitHub Pages)
1. Create a new GitHub repository, e.g. `portfolio`.
2. Upload ALL the files above (index.html and every image).
3. Settings -> Pages -> Branch: main -> Save.
4. Your site will be at https://<your-username>.github.io/portfolio/
