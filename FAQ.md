# ❓ Frequently Asked Questions – OperaDB

A collection of commonly asked questions about OperaDB.

---

## General

### ❓ What is OperaDB?
OperaDB is a modular, event-driven database system where all state is derived from events using reducers.

### ❓ Is OperaDB a blockchain?
No, but it shares similarities like event immutability and state replays. It is optimized for workflow and modularity, not public consensus.

### ❓ What is a reducer?
A reducer is a function that takes an event and current state, and returns the new state.

---

## Development

### ❓ How do I add a new module?
Create a new schema and reducer. No need to touch the database schema manually.

### ❓ Can I change the schema later?
Yes. Schemas are versioned and can be evolved over time using new slots or version tags.

---

## Deployment

### ❓ Does OperaDB support clustering?
Not yet. Multi-node deployments and consensus models are in development.

### ❓ Which database does OperaDB use?
OperaDB is backend-agnostic but typically uses MongoDB or JSON-like stores. Vector DB integration is optional.

---

## Security

### ❓ How is data secured?
Event and actor validation layers ensure only authorized events are processed. Token-based authentication is supported.

---

> Have more questions? Open an issue at https://github.com/ljcom/operadb/issues