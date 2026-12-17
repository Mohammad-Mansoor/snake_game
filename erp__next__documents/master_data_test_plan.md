# Master Data Testing Checklist (Cloud ➔ Local)

To guarantee that the synchronization doesn't truncate data or fail due to missing dependencies, we will test the Master Data DocTypes one by one in their strict dependency order. 

We will create **one** test record on the Cloud Server for each DocType, manually trigger the sync to the Local Server, and inspect the database to ensure every single field and child table carried over perfectly.

## The Testing Sequence
*Check these off as we complete them:*

- [x] 1. **Role** *(Base permission level)*
- [x] 2. **Company** *(Core entity, requires default currency)*
- [x] 3. **Branch** *(Links to Company)*
- [x] 4. **Department** *(Links to Company)*
- [x] 5. **Designation**
- [x] 6. **Cost Center** *(Links to Company, relies on tree structure)*
- [x] 7. **Account** *(Links to Company, relies on tree structure)*
- [x] 8. **Warehouse** *(Links to Company and Account)*
- [x] 9. **UOM** (Unit of Measure)
- [x] 10. **Brand**
- [x] 11. **Tax Category**
- [x] 12. **Item Tax Template** *(Links to Account)*
- [x] 13. **Sales Taxes and Charges Template** *(Links to Account and Tax Category)*
- [x] 14. **Item Group** *(Relies on tree structure)*
- [x] 15. **Customer Group** *(Relies on tree structure)*
- [x] 16. **Territory** *(Relies on tree structure)*
- [x] 17. **Mode of Payment** *(Links to Account)*
- [x] 18. **Currency**
- [x] 19. **Sales Person**
- [x] 20. **Loyalty Program**
- [x] 21. **Promotional Scheme**
- [x] 22. **Pricing Rule**
- [x] 23. **User** *(Links to Role)*
- [x] 24. **Notification Settings** *(Linked to User)*
- [x] 25. **Item** *(Heavy DocType! Links to UOM, Item Group, Brand, Item Tax Template)*
- [x] 26. **Customer** *(Links to Customer Group, Territory)*
- [x] 27. **Address** *(Links to Customer/Company)*
- [x] 28. **Contact** *(Links to Customer/Company)*
- [x] 29. **Item Price** *(Links to Item)*
- [x] 29. **POS Profile** *(Heavy DocType! Links to Company, Warehouse, Account, Mode of Payment, User)*
- [x] 30. **Print Format**

---

## How We Execute Each Test
For every DocType above, we will follow this loop:
1. **You:** Go to the Hostinger Cloud Server and create one test record for that DocType.
2. **Me (AI):** I will run a raw Python API call from your local terminal to fetch that specific record from the Cloud. I will inspect the JSON payload for any missing child tables or truncated data.
3. **Me (AI):** I will forcefully inject that JSON into your Local Database and report any Traceback errors.
4. **Resolution:** If it fails or drops data, we note the bug and prepare a fix. If it succeeds perfectly, we check the box and move to the next!
