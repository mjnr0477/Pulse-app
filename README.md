pulse-app/
├── README.md
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── .sequelizerc
│   ├── src/
│   │   ├── server.js
│   │   ├── config.js
│   │   ├── models/
│   │   │   ├── index.js
│   │   │   └── mood.js
│   │   ├── routes/
│   │   │   └── api.js
│   │   └── utils/
│   │       └── matcher.js
│   └── .env.example
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── index.html
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── styles.css
│       └── components/
│           ├── MoodInput.jsx
│           ├── PulseFeed.jsx
│           └── Journal.jsx
└── .gitignorenode_modules/
.env
/dist
.DS_Store
/.idea
.vscode/version: '3.8'
services:
  db:
    image: postgres:15
    restart: always
    environment:
      POSTGRES_USER: pulse_user
      POSTGRES_PASSWORD: pulse_pass
      POSTGRES_DB: pulse_db
    volumes:
      - db-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  backend:
    build: ./backend
    depends_on:
      - db
    environment:
      DATABASE_URL: postgres://pulse_user:pulse_pass@db:5432/pulse_db
      PORT: 4000
    ports:
      - "4000:4000"
    volumes:
      - ./backend:/usr/src/app

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      VITE_API_URL: http://localhost:4000
    volumes:
      - ./frontend:/usr/src/app

volumes:
  db-data:{
  "name": "pulse-backend",
  "version": "1.0.0",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.0.3",
    "express": "^4.18.2",
    "pg": "^8.8.0",
    "sequelize": "^6.31.0",
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}DATABASE_URL=postgres://pulse_user:pulse_pass@db:5432/pulse_db
PORT=4000const path = require('path');

module.exports = {
  'config': path.resolve('src', 'config.js')
};require('dotenv').config();

module.exports = {
  development: {
    url: process.env.DATABASE_URL,
    dialect: 'postgres'
  },
  production: {
    url: process.env.DATABASE_URL,
    dialect: 'postgres'
  }
};const { Sequelize, DataTypes } = require('sequelize');
const config = require('../config.js')[process.env.NODE_ENV || 'development'];

const sequelize = new Sequelize(config.url, { dialect: config.dialect });

const db = {};

db.Sequelize = Sequelize;
db.sequelize = sequelize;

db.Mood = require('./mood')(sequelize, DataTypes);

module.exports = db;module.exports = (sequelize, DataTypes) => {
  const Mood = sequelize.define('Mood', {
    id: {
      type: DataTypes.UUID,
      defaultValue: DataTypes.UUIDV4,
      primaryKey: true
    },
    userId: {
      type: DataTypes.STRING,
      allowNull: false
    },
    mood: {
      type: DataTypes.STRING,
      allowNull: false
    },
    text: {
      type: DataTypes.TEXT,
      allowNull: true
    }
  }, {
    tableName: 'moods'
  });

  return Mood;
};// Simple mood matcher: returns recent moods with same mood tag.
async function findMatches(Mood, moodTag, limit = 5) {
  return await Mood.findAll({
    where: { mood: moodTag },
    order: [['createdAt', 'DESC']],
    limit
  });
}

module.exports = { findMatches };const express = require('express');
const router = express.Router();
const { v4: uuidv4 } = require('uuid');

module.exports = (db) => {
  const Mood = db.Mood;

  // Ping
  router.get('/ping', (req, res) => res.json({ ok: true }));

  // Submit a mood
  router.post('/mood', async (req, res) => {
    try {
      const { userId, mood, text } = req.body;
      if (!userId) return res.status(400).json({ error: 'userId required' });
      if (!mood) return res.status(400).json({ error: 'mood required' });

      const record = await Mood.create({ userId, mood, text });
      return res.json(record);
    } catch (err) {
      console.error(err);
      return res.status(500).json({ error: 'server error' });
    }
  });

  // Get public feed (latest moods)
  router.get('/feed', async (req, res) => {
    const limit = parseInt(req.query.limit || 50);
    const list = await Mood.findAll({ order: [['createdAt', 'DESC']], limit });
    res.json(list);
  });

  // Get a user's private journal
  router.get('/journal/:userId', async (req, res) => {
    const { userId } = req.params;
    const list = await Mood.findAll({ where: { userId }, order: [['createdAt', 'DESC']] });
    res.json(list);
  });

  // Simple match by mood
  router.get('/match', async (req, res) => {
    const moodTag = req.query.mood;
    if (!moodTag) return res.status(400).json({ error: 'mood query required' });
    const results = await Mood.findAll({ where: { mood: moodTag }, order: [['createdAt', 'DESC']], limit: 10 });
    res.json(results);
  });

  return router;
};const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

const db = require('./models');
const apiRouter = require('./routes/api')(db);

app.use('/api', apiRouter);

const PORT = process.env.PORT || 4000;

// Sync DB and start
(async () => {
  try {
    await db.sequelize.authenticate();
    console.log('DB authenticated');
    await db.sequelize.sync({ alter: true });
    console.log('DB synchronized');

    app.listen(PORT, () => console.log(`Backend listening on ${PORT}`));
  } catch (err) {
    console.error('Failed to start', err);
  }
})();FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --production
COPY . .
ENV NODE_ENV=production
CMD ["node", "src/server.js"]{
  "name": "pulse-frontend",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 3000"
  },
  "dependencies": {
    "axios": "^1.4.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "vite": "^5.0.0"
  }
}<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Pulse</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(<App />)import React, { useEffect, useState } from 'react'
import MoodInput from './components/MoodInput'
import PulseFeed from './components/PulseFeed'
import Journal from './components/Journal'

const API = import.meta.env.VITE_API_URL || 'http://localhost:4000'

function getUserId() {
  let id = localStorage.getItem('pulse_user_id')
  if (!id) {
    id = crypto.randomUUID()
    localStorage.setItem('pulse_user_id', id)
  }
  return id
}

export default function App() {
  const [userId] = useState(getUserId)
  const [feed, setFeed] = useState([])

  async function loadFeed() {
    const res = await fetch(`${API}/api/feed?limit=50`)
    const data = await res.json()
    setFeed(data)
  }

  useEffect(() => { loadFeed(); const iv = setInterval(loadFeed, 4000); return () => clearInterval(iv) }, [])

  return (
    <div className="app">
      <header>
        <h1>Pulse</h1>
        <p>Feel. Express. Connect.</p>
      </header>

      <main>
        <aside className="left">
          <MoodInput userId={userId} onSent={loadFeed} />
          <Journal userId={userId} />
        </aside>

        <section className="feed">
          <PulseFeed items={feed} />
        </section>
      </main>
    </div>
  )
}body { font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; margin:0; background:#f7f7fb; color:#111 }
.app { max-width:1000px; margin:20px auto; padding:20px }
header { text-align:center }
main { display:flex; gap:20px; margin-top:20px }
.left { width:320px }
.feed { flex:1 }
.card { background:white; padding:12px; border-radius:10px; box-shadow:0 6px 18px rgba(0,0,0,0.06); margin-bottom:12px }
.mood-tag { font-weight:700; font-size:14px }
.small { font-size:12px; color:#666 }
textarea { width:100%; min-height:60px }
button { padding:8px 12px; border-radius:8px; border:none; cursor:pointer }import React, { useState } from 'react'

const API = import.meta.env.VITE_API_URL || 'http://localhost:4000'

export default function MoodInput({ userId, onSent }) {
  const [mood, setMood] = useState('calm')
  const [text, setText] = useState('')
  const [loading, setLoading] = useState(false)

  async function send() {
    setLoading(true)
    try {
      await fetch(`${API}/api/mood`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ userId, mood, text }) })
      setText('')
      if (onSent) onSent()
    } catch (e) { console.error(e) }
    setLoading(false)
  }

  return (
    <div className="card">
      <div style={{display:'flex', justifyContent:'space-between', alignItems:'center'}}>
        <div>
          <div className="small">How do you feel right now?</div>
          <div className="mood-tag">{mood}</div>
        </div>
      </div>

      <div style={{marginTop:10}}>
        <select value={mood} onChange={(e) => setMood(e.target.value)}>
          <option value="happy">happy</option>
          <option value="sad">sad</option>
          <option value="lonely">lonely</option>
          <option value="anxious">anxious</option>
          <option value="calm">calm</option>
          <option value="angry">angry</option>
        </select>
      </div>

      <div style={{marginTop:10}}>
        <textarea value={text} onChange={(e)=>setText(e.target.value)} placeholder="Say more (optional)"></textarea>
      </div>

      <div style={{marginTop:10, display:'flex', gap:8}}>
        <button onClick={send} disabled={loading}>{loading ? 'sending...' : 'Share your pulse'}</button>
      </div>
    </div>
  )
}import React from 'react'

export default function PulseFeed({ items = [] }) {
  return (
    <div>
      <h2>Pulse Flow</h2>
      {items.length === 0 && <div className="card">No pulses yet</div>}
      {items.map(item => (
        <div key={item.id} className="card">
          <div style={{display:'flex', justifyContent:'space-between'}}>
            <div>
              <div className="mood-tag">{item.mood}</div>
              <div className="small">{new Date(item.createdAt).toLocaleString()}</div>
            </div>
            <div className="small">{item.userId.slice(0,6)}</div>
          </div>
          {item.text && <div style={{marginTop:8}}>{item.text}</div>}
        </div>
      ))}
    </div>
  )
}import React, { useEffect, useState } from 'react'

const API = import.meta.env.VITE_API_URL || 'http://localhost:4000'

export default function Journal({ userId }) {
  const [items, setItems] = useState([])

  async function load() {
    const res = await fetch(`${API}/api/journal/${userId}`)
    const data = await res.json()
    setItems(data)
  }

  useEffect(() => { load() }, [userId])

  return (
    <div className="card">
      <h3>Your Journal</h3>
      {items.length === 0 && <div className="small">No entries yet</div>}
      {items.slice(0,8).map(it => (
        <div key={it.id} style={{marginTop:8}}>
          <div className="small">{new Date(it.createdAt).toLocaleString()} • {it.mood}</div>
          <div>{it.text}</div>
        </div>
      ))}
      <div style={{marginTop:8}} className="small">Your journal is private — keep it safe.</div>
    </div>
  )
}FROM node:18-alpine AS builder
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --production
COPY --from=builder /usr/src/app/dist ./dist
EXPOSE 3000
CMD ["npx", "serve", "-s", "dist", "-l", "3000"]# Pulse — Full Stack Starter

This repository contains a minimal full-stack implementation for Pulse: a place to share how you feel.

## Quick start (local, without Docker)

1. Start Postgres locally or use a hosted Postgres.
2. In `backend/` create a `.env` copying `.env.example` and set `DATABASE_URL` to your DB.
3. Run backend:
   ```bash
   cd backend
   npm install
   npm run devcd frontend
npm install
npm run devdocker compose up --build# Pulse-app
Social application to bring about connection 
