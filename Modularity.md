# 📦 Modularity & Schemas – OperaDB

OperaDB is designed to be fully modular. This allows you to define new entity types (modules) such as `coin`, `contract`, `user`, or any domain-specific object — all without modifying core logic.

---

## 🧱 What is a Module?

A **module** is a combination of:
- A **Schema**: Defines the structure and validation of the data
- A **Reducer**: Defines how events affect the state
- A **Workflow** *(optional)*: Defines allowed transitions or steps

---

## 🧩 Schema Anatomy

Each schema contains:

| Field         | Description |
|---------------|-------------|
| `schemaId`    | Unique identifier for the module |
| `fields`      | List of fields with types and requirements |
| `format_type` | Type of module (e.g. `actor`, `asset`, `coin`) |
| `reducerCode` | Reducer logic to process events |
| `workflow`    | Optional steps/stages for the entity lifecycle |

---

## 📝 Sample Schema: Asset

```json
{
  "schemaId": "mod:asset",
  "format_type": "unique",
  "fields": [
    { "name": "assetId", "type": "string", "required": true },
    { "name": "name", "type": "string", "required": true },
    { "name": "qty", "type": "number" }
  ],
  "reducerCode": "// reducer logic",
  "workflow": []
}
```

---

## 🔄 Versioning & Slots

- Each schema can have multiple **versions**
- Each record can be stored in a different **slot** (0 = default)

This supports:
- Schema evolution without downtime
- Multiple states of the same module under one account

---

## 🧬 Inheritance

Modules can inherit from base schemas using logic in the reducer or schema loader. This allows:

- Child modules (e.g., `customAsset`) to extend `asset` schema
- Override or extend only specific fields

---

> Next: [API Overview](./API) to see how to interact with modules programmatically.