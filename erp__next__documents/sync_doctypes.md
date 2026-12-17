# JK Sync DocTypes

This document lists all the DocTypes involved in the synchronization process between the Cloud Server and the Local Branch Servers.

## Master Data (Pulled from Cloud Server ➔ Local Server)
These are pulled automatically via the background worker (`jk_sync.sync.master_data.poll_master_data`) from the Cloud to the Local Branch:

1. `Role`
2. `Company`
3. `Branch`
4. `Department`
5. `Designation`
6. `Cost Center`
7. `Account`
8. `Warehouse`
9. `UOM` (Unit of Measure)
10. `Brand`
11. `Tax Category`
12. `Item Tax Template`
13. `Sales Taxes and Charges Template`
14. `Item Group`
15. `Customer Group`
16. `Territory`
17. `Mode of Payment`
18. `Currency`
19. `Sales Person`
20. `Loyalty Program`
21. `Promotional Scheme`
22. `Pricing Rule`
23. `User`
24. `Notification Settings`
25. `Item`
26. `Customer`
27. `Address`
28. `Contact`
29. `Item Price`
30. `POS Profile`
31. `Print Format`
32. `Stock Ledger Entry` (Fetched as "Stock Deltas" to keep local stock bins updated)

---

## Transaction Data (Pushed from Local Server ➔ Cloud Server)
These are queued in the Local Server's `Branch Sync Outbox` whenever a user submits them, and are automatically pushed to the Cloud Server by the background worker (`jk_sync.sync.outbox.process_outbox`):

1. `POS Invoice`
2. `POS Exchange` (Returns/Exchanges)
3. `POS Opening Entry`
4. `POS Closing Entry`
