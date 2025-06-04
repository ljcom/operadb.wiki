# 🚀 Getting Started with OperaDB

Welcome to the OperaDB setup guide! This page will help you install, configure, and run OperaDB for development and testing.

---

## 🧱 Requirements

Before starting, make sure you have:

- [Node.js](https://nodejs.org/) (v18 or later)
- [Git](https://git-scm.com/)
- A terminal or command prompt
- Internet connection (for dependencies)

Optional (for frontend):
- [Vite](https://vitejs.dev/)
- [pnpm](https://pnpm.io/) or `npm`/`yarn`

---

## 🛠 Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/ljcom/operadb.git
cd operadb
```

### 2. Install Backend Dependencies

```bash
cd nodes
npm install
```

> ⚠️ Make sure `config.json` is correctly set for your environment.

### 3. Run Backend Server

```bash
mongod --dbpath ~/data/db
node server gateway
node server worker
node server api
```

- API will run at `http://localhost:3000/api`
- Check logs and endpoints to confirm it's running

---

## 💻 Frontend (Explorer UI)

### 1. Go to Frontend Directory

```bash
cd ../explorer
npm install
```

### 2. Start Frontend

```bash
npm run dev
```

Access the UI at: [http://localhost:5173](http://localhost:5173)

---

## 📂 Folder Structure (Simplified)

```
/api            → API endpoints and logic
/explorer       → Frontend UI (React + Vite)
/schemas        → Modular schema definitions
/reducers       → Reducer functions (state processing)
/tests          → Test scripts and tools
```

---

## ✅ First Test

Try running one of the built-in test scripts (example):

```bash
node tests/5testCreateActor.js
```

Or access API manually via Postman/curl:
```bash
curl http://localhost:3000/api/actor.list
```

---

## 🆘 Need Help?

If you get stuck:
- Check `logs/` folder for backend errors
- Verify your `config.json`
- Open an issue at [GitHub Issues](https://github.com/ljcom/operadb/issues)

---

> Continue to [System Architecture](./System-Architecture) to learn how OperaDB works under the hood.