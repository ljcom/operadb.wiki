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
+–––––––––––––+
|        Frontend UI       |   ← React (Explorer)
+–––––––––––––+
|
v
+–––––––––––––+
|        API Layer         |   ← RESTful endpoints (Node.js/Express)
+–––––––––––––+
|
v
+–––––––––––––+
|  Event Dispatcher & Core |   ← Validates, routes, and stores events
+–––––––––––––+
|
v
+–––––––––––––+
|      Reducer Engine      |   ← Converts events to state snapshots
+–––––––––––––+
|
v
+–––––––––––––+
|     State Database       |   ← MongoDB / JSON store / vector DB
+–––––––––––––+

---

## 🔗 Key Components

### 1. **Actor**
Represents the user, bot, or system module initiating an action. Each event is tagged with its actor ID for traceability.

### 2. **Schema**
Defines the format of an entity’s data structure, validations, and field-level properties. Schemas are versioned and modular.

### 3. **Reducer**
Contains logic to process events (`create`, `update`, `transfer`, etc.) into a consistent state. Reducers are assigned per schema.

### 4. **Event**
Each action (like creating a user, issuing a coin, transferring an asset) is recorded as an event. Events are immutable and timestamped.

### 5. **State**
The current representation of an entity, computed by replaying its event history using the appropriate reducer.

---

## 🌀 Data Flow