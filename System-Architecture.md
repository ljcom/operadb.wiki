# 🧱 System Architecture – OperaDB

OperaDB is built on an **event-driven**, **replayable**, and **modular architecture**, designed to support scalable applications and workflows without the need to mutate the underlying database state directly.

---

## 🧠 Core Principles

| Principle           | Description |
|---------------------|-------------|
| **Event Sourcing**  | All data changes are stored as immutable events |
| **Reducer Pattern** | Events are processed using reducers to build final state |
| **Replayable State**| The state of any entity can be rebuilt from its event history |
| **Schema Modularization** | Entities are defined via JSON-like schema, versioned and extendable |
| **Actor-Centric Model** | All actions are performed in the context of an actor (user/system) |

---

## 🗂 Architectural Layers