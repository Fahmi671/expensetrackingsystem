# Blockchain-Based Expense Tracking System

An expense tracker where every record is stored on a **tamper-proof ledger**, so entries can't be quietly changed or erased. The smart contract follows the design of **Hyperledger Fabric** chaincode, and the Fabric network is **simulated** with a Node.js server and a local ledger file.

> Individual final assessment for **Blockchain Technology (BCI3353)**, Semester II 2025/2026, Faculty of Computing, Universiti Malaysia Pahang Al-Sultan Abdullah (UMPSA).

## The problem

Expenses are usually kept in spreadsheets, paper receipts or basic accounting software. In shared settings such as small teams, startups or families, those records can be edited or deleted without a trace. That leads to disputes, undetected errors and fraud, and there is no built-in audit trail.

## The solution

Expense records are kept as immutable assets on a shared ledger. Errors are never erased: instead of deleting a record, the contract marks it `DELETED` and keeps the original entry. Every transaction is logged with a timestamp and the identity of whoever made it, giving a full audit trail.

## Features

- **Create** an expense (amount, category, date, description), with validation and duplicate-ID protection
- **Read** a single expense by ID, or list all expenses
- **Update** the details of an existing expense
- **Delete** an expense by marking it `DELETED`, preserving the original record
- **Web dashboard** to do all of the above from the browser

## Smart contract functions

| Function | Purpose |
|---|---|
| `createExpense` | Record a new expense |
| `queryExpense` | Get one expense by ID |
| `queryAllExpense` | List all expenses |
| `updateExpense` | Change an expense's details |
| `deleteExpense` | Mark an expense as `DELETED` (soft delete) |

## Stakeholders

| Role | Purpose |
|---|---|
| Expense Creator | Records expenses |
| Manager | Reviews, updates and deletes incorrect entries |
| Auditor | Verifies records without modifying them |
| System Administrator | Runs the network and manages identities |

## Tech stack

- **Blockchain model:** Hyperledger Fabric design (chaincode and ledger, simulated)
- **Smart contract and backend:** Node.js, Express, `fs-extra`, `cors`
- **Frontend:** HTML, CSS, JavaScript
- **Ledger storage:** JSON file

## Project structure

```
├── contract/      Smart contract (expenseContract.js)
├── ledger/        Ledger data (ledger.json)
├── simulation/    Test scenarios for the contract
├── web/           Frontend (HTML, CSS, JavaScript)
└── server.js      REST API that simulates the Fabric SDK
```

## Author

Mohamad Fahmi bin Mohd Razali
