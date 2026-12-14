# Keel

Budgeting app built on a double-entry ledger. Import bank CSVs, categorize
spending, set monthly budgets.

Every transaction is stored as debits and credits that have to sum to zero,
and nothing gets edited after the fact. Mistakes get fixed with a reversing
entry instead.


## Stack (probably)
- React
- Node / Express
- PostgreSQL

## TODO
- [ ] ledger schema (accounts, entries, entry lines)
- [ ] store money as cents
- [ ] CSV import (RBC and TD first)
- [ ] don't double count if the same statement gets imported twice
- [ ] categorization rules
- [ ] monthly budgets
- [ ] frontend
