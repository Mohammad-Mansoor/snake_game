# Transaction Data Testing Checklist (Local ➔ Cloud)

To guarantee that the point-of-sale transactions generated at the local branch seamlessly synchronize and submit on the Cloud Server without errors or validation failures, we will test each of the four core POS documents in their natural lifecycle order.

We will create **one** test record on the Local Server for each DocType, submit it, and then inspect the Cloud Server to ensure it arrived, renamed correctly (with the Branch ID prefix), and submitted itself natively.

## The Testing Sequence
*Check these off as we complete them:*

- [ ] 1. **POS Opening Entry**
- [ ] 2. **POS Invoice**
- [ ] 3. **POS Exchange**
- [ ] 4. **POS Closing Entry**

---

## How We Execute Each Test
1. **You:** Go to the Local Server and Submit the required document.
2. **Me (AI):** I will monitor the `Branch Sync Outbox` locally to verify the hook captured the document and queued it for transmission.
3. **Me (AI):** I will verify the background worker successfully transmitted the payload to the Cloud Server's receiver API.
4. **Resolution:** If it succeeds, you verify the document exists and is "Submitted" on the Cloud Server. We then check the box and move to the next!
