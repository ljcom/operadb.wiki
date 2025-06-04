# 🔌 API Overview – OperaDB

OperaDB exposes a lightweight RESTful API for interacting with the system.

---

## 🌐 Base URL

```
http://localhost:3000/api
```

---

## 🧾 Common Endpoints

| Method | Endpoint              | Description |
|--------|------------------------|-------------|
| GET    | `/actor.list`         | List all actors |
| POST   | `/actor.create`       | Create a new actor |
| POST   | `/asset.create`       | Create a new asset |
| POST   | `/event.submit`       | Submit a generic event |
| GET    | `/state.get`          | Get current state of an entity |
| POST   | `/schema.register`    | Add or update a schema |

---

## 🔑 Authentication

Some routes may require tokens or session-based auth. Tokens can be attached via headers:

```http
Authorization: Bearer <your-token>
```

---

## 🧪 Example Request

Create a new actor:

```bash
curl -X POST http://localhost:3000/api/actor.create      -H "Content-Type: application/json"      -d '{"actorId": "user:test001", "roles": ["user"]}'
```

---

## 📄 Response Format

API responses are JSON:

```json
{
  "success": true,
  "data": { "actorId": "user:test001" }
}
```

---

> Next: [Testing & Simulations](./Testing)