# Github-starter-node-express-javascript
/*
Repository: github-starter-node-express
Single-file bundle shown here contains multiple files. Copy each section into the corresponding file in a new repository.

Files included:
- package.json
- app.js
- routes/hello.js
- public/index.html
- .gitignore
- README.md
- .github/workflows/nodejs.yml (CI)

*/

/* === package.json === */
{
  "name": "github-starter-node-express",
  "version": "1.0.0",
  "description": "Minimal Node.js + Express starter project for GitHub",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "node --version"
  },
  "keywords": ["node", "express", "starter"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}

/* === app.js === */
const express = require('express');
const path = require('path');
const helloRouter = require('./routes/hello');

const app = express();
const PORT = process.env.PORT || 3000;

// Serve static files from /public
app.use(express.static(path.join(__dirname, 'public')));

// JSON body parsing example
app.use(express.json());

// API routes
app.use('/api/hello', helloRouter);

// Fallback route
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

app.listen(PORT, () => {
  console.log(`Server listening on http://localhost:${PORT}`);
});

/* === routes/hello.js === */
const express = require('express');
const router = express.Router();

// GET /api/hello -> simple JSON response
router.get('/', (req, res) => {
  res.json({ message: 'Merhaba! Bu bir örnek API yanıtıdır.' });
});

// POST /api/hello -> echo body
router.post('/', (req, res) => {
  res.json({ received: req.body });
});

module.exports = router;

/* === public/index.html === */
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>GitHub Starter - Node + Express</title>
    <style>
      body { font-family: system-ui, -apple-system, 'Segoe UI', Roboto, Arial; padding: 2rem; }
      code { background:#f2f2f2; padding:.2rem .4rem; border-radius:4px }
    </style>
  </head>
  <body>
    <h1>GitHub Starter - Node + Express</h1>
    <p>API endpoints:</p>
    <ul>
      <li><code>/api/hello</code> - GET/POST</li>
    </ul>
    <p>Try the API (in terminal):</p>
    <pre>curl http://localhost:3000/api/hello</pre>
  </body>
</html>

/* === .gitignore === */
node_modules/
.env
.DS_Store
npm-debug.log

/* === README.md === */
# GitHub Starter - Node + Express

Kısa açıklama: Minimal Node.js + Express starter projesi. Hızlıca çalıştırmak için:

```bash
# kopyala -> repo oluştur
npm install
npm run start
# geliştirme
npm run dev
```

API endpoints:
- `GET /api/hello` -> Basit JSON
- `POST /api/hello` -> Gönderilen JSON'i geri döndürür

Proje lisansı: MIT

/* === .github/workflows/nodejs.yml === */
name: Node.js CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [16.x, 20.x]

    steps:
    - uses: actions/checkout@v4
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node-version }}
    - run: npm ci
    - run: npm test

/* === How to create repository locally (commands to run) === */
/*
mkdir github-starter-node-express
cd github-starter-node-express
# create files from the sections above (package.json, app.js, etc.)
npm install
git init
git add .
git commit -m "Initial commit: starter Node+Express app"
# create a repo on GitHub (via web) and then:
# git remote add origin <your-repo-url>
# git branch -M main
# git push -u origin main
*/
