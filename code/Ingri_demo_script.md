# Live demo: a Fauxton tour of ShopTrack (Ingri)

Everything happens in **Fauxton**, CouchDB's web interface. No terminal.

**URL:** http://127.0.0.1:5984/_utils · **Database:** `shoptrack_500` · **Time:** about 8–9 minutes

> Fauxton labels can differ slightly by version. If a button looks a little different, use the icon or tooltip.
> Zoom the browser to 125–150% (Ctrl + +) so the class can read it.

---

## Before class (10 minutes)

1. Start CouchDB, open http://127.0.0.1:5984/_utils, and log in as `admin`.
2. Check that `shoptrack_500` shows **500** documents.
3. Delete any leftover `demo_order_001` from practice. If it exists, the "create" step will fail.
4. Keep this JSON in Notepad, ready to paste in Part 4:

```json
{
  "_id": "demo_order_001",
  "userId": "syn_usr_003",
  "status": "processing",
  "items": [
    { "sku": "MOUSE-WIRELESS", "name": "Wireless Mouse", "unitPrice": 49.99, "quantity": 1 }
  ],
  "total": 59.98,
  "shippingAddress": { "city": "Austin", "state": "TX", "country": "US" },
  "createdAt": "2026-11-30T10:00:00Z",
  "dataOrigin": "synthetic_demo"
}
```

5. Do one full practice run, then delete `demo_order_001` again so the demo starts clean.

---

## Part 1: Tour of the Fauxton interface (about 1 min)

| Where | What to point at | What to say |
|---|---|---|
| Left sidebar | **Databases** | "Every database on this CouchDB server is listed here." |
| Left sidebar | **Setup**, **Active Tasks**, **Configuration**, **Replication** | "Server administration: single-node or cluster setup, running tasks, settings, and replication to other databases." |
| Left sidebar | **Verify** | "This checks that the installation works. Click it: all green." |
| Databases page | Columns **Size**, **# of Docs**, **Partitioned** | "shoptrack_500 has 500 documents and is not partitioned." |
| Top right | **Create Database** | "This is how we created the database: a name and *Non-partitioned*." |

**Say:** "CouchDB is a document database that we use entirely over HTTP. Fauxton is a web page that sends those HTTP requests for us."

---

## Part 2: How the data was loaded (about 45 s)

Fauxton creates **one document at a time**, so we did not paste 500 orders by hand.

**Say:** "Fauxton creates documents one at a time. To load all 500 orders, we sent the whole JSON file in one bulk request to the `_bulk_docs` endpoint. CouchDB stored each order as its own document, and the count of 500 here confirms it worked." Point at **# of Docs = 500**.

If the professor asks to see it, show these commands. Have them open in Notepad; there is no need to run them.

**1. Check that CouchDB is running:**
```
curl http://127.0.0.1:5984/
```
Response: the welcome JSON with `"couchdb":"Welcome"` and `"version":"3.5.3"`.

**2. Load all 500 orders in one request** (run from the folder that contains the JSON file, into the empty `shoptrack_500` database):
```
curl -u admin -H "Content-Type: application/json" -X POST http://127.0.0.1:5984/shoptrack_500/_bulk_docs --data-binary @orders_500_couchdb.json
```
Response: one line per document, for example `{"ok":true,"id":"syn_ord_0001","rev":"1-..."}`. Then Fauxton shows 500 documents.

**Why it runs only once:** running it again sends the same `_id` values without their `_rev`. CouchDB rejects every one of them with `"error":"conflict"`. This is the same revision rule as in Part 5.

**What the file looks like inside:** `_bulk_docs` expects all the orders inside one `docs` array:
```json
{ "docs": [ { "_id": "syn_ord_0001", "userId": "syn_usr_001", "status": "cancelled", ... },
            { "_id": "syn_ord_0002", ... } ] }
```

---

## Part 3: What the data looks like (about 1.5 min)

1. Click **shoptrack_500**. You are in **All Documents**.
2. Point at the inner menu: **All Documents · Run A Query with Mango · Permissions · Changes · Design Documents**.
3. Switch the view with the toggle at the top: **Table → Metadata → JSON**.
   - **Metadata:** "Each document has an `_id`, the order number, and a `_rev`, its revision."
4. Click **syn_ord_0001** to open it.

**Say:** "One order is one JSON document. The items array and the shipping address are *inside* the order, so one read returns the complete order, with no joins. In MySQL, the same order is split into two tables. Notice `_rev`, which starts with `1-`: it changes every time the order changes."

---

## Part 4: Add a new order (Create) (about 45 s)

1. Back in **All Documents**, click **Create Document** (or the **+** next to All Documents, then **New Doc**).
2. Replace the content with the JSON from Notepad and click **Create Document**.
3. The document opens. Point at `"_rev": "1-…"`.
4. Go to **Databases**: **# of Docs is now 501**.

**Say:** "A new order is one document. CouchDB gave it revision 1. The count went from 500 to 501."

---

## Part 5: Update an order, and the 409 conflict (about 2 min; the key moment)

**Normal update:**
1. Open `demo_order_001`.
2. Change `"status": "processing"` to `"status": "shipped"`.
3. Click **Save Changes**. Point at `_rev` now starting with **`2-`**.

**Say:** "Every update creates a new revision. Fauxton sent the current revision with the update, so CouchDB accepted it."

**Conflict, with two "support agents":**
1. Right-click the document and **open it in a second browser tab**. Now both tabs show revision `2-…`.
2. **Tab A:** change status to `"delivered"` → **Save Changes**. It works, revision `3-…`.
3. **Tab B** (still showing `2-…`): change status to `"cancelled"` → **Save Changes**.
4. Fauxton shows an error: **Document update conflict**.

**Say:** "Tab B is a second support agent who opened the order before the first agent saved. That agent's change carries the old revision, so CouchDB refuses it with a 409 conflict instead of overwriting the newer change. Nothing was locked and no update was lost. Agent B must reload the order and try again. MySQL does this differently: it locks the row, and the second session waits until the first one commits."

5. In Tab B, refresh: you now see `"delivered"` and revision `3-…`.

---

## Part 6: Count orders (about 1.5 min)

**a) Total count:** **Databases** page → **# of Docs**.

**b) Count by status with a MapReduce view.** Skip creating it if our view already exists in **Design Documents**; just open it.
1. **Design Documents** → **+** → **New View**.
2. Design document: `_design/reports` · Index name: `orders_by_status`
3. Map function:
```javascript
function (doc) {
  if (doc.status) {
    emit(doc.status, 1);
  }
}
```
4. Reduce: **_sum** (or **_count**) → **Create Document and then Build Index**.
5. In the view's results, open **Options** → tick **Reduce** → Group level: **exact** → **Run Query**.

Expected: 4 rows, one per status (`cancelled`, `delivered`, `processing`, `shipped`), with about 125 each. Our new demo order is included, so its current status shows 126.

**Say:** "Mango cannot count, so for reports like this CouchDB uses MapReduce views. In MySQL, this is one `GROUP BY` statement. This is an area where MySQL is easier."

---

## Part 7: Queries with Mango (about 1.5 min)

Click **Run A Query with Mango**. Paste a query, then click **Run Query**. After each one, open **Execution Statistics** and point at *documents examined* and *results returned*.

**Query A: support staff, all orders of one customer** (7 results, plus our demo order = 8):
```json
{
  "selector": { "userId": "syn_usr_003" },
  "fields": ["_id", "status", "createdAt", "total"],
  "sort": [ { "userId": "asc" }, { "createdAt": "asc" } ]
}
```

**Query B: manager, multi-field** (12 results):
```json
{
  "selector": {
    "status": "shipped",
    "shippingAddress.city": "San Francisco",
    "total": { "$gt": 1000 }
  },
  "fields": ["_id", "status", "shippingAddress.city", "total"]
}
```

**Query C: show why indexes matter.** Click **Explain** on Query B, then **Manage Indexes** to show our indexes, for example `idx-userId-createdAt`.

**Say:** "A Mango query is a JSON filter. Without an index, CouchDB scans every document and warns us. With an index, it examines far fewer documents. Indexing our delivered-orders query cut documents examined from 89 to 22. Sorting even requires an index."

> If Stephanie is presenting queries, give her Part 7 and hand over here.

---

## Part 8: Delete an order (about 45 s)

1. Open `demo_order_001` → click the **Delete** (trash) icon → confirm.
2. **All Documents**: it is gone. **Databases**: **# of Docs = 500** again.
3. Open **Changes**: the latest entry is `demo_order_001` with **deleted: true** and a new revision.

**Say:** "Delete is also a new revision. CouchDB keeps a small *tombstone*, which you can see in the Changes feed, so that the deletion can replicate to other databases. The count is back to 500."

---

## If something goes wrong

| What you see | Fix |
|---|---|
| "Document update conflict" when **creating** | `demo_order_001` already exists. Delete it, or change `_id` to `demo_order_002` |
| Conflict on a **normal** save | The page was stale. Refresh the document and save again |
| Mango warning "No matching index found" | Not an error: the query still runs. Use it to explain why indexes matter |
| Mango sort error | Remove the `"sort"` part, or create the index under **Manage Indexes** |
| View shows rows but no counts | Tick **Reduce** in **Options** and run again |
| Fauxton will not load | CouchDB is not running. Start the CouchDB service and refresh |

**Backup:** slides 9–10 show the real outputs of our test.

---

## Likely professor questions

- **Why `_rev`?** It detects that someone changed the document first (optimistic concurrency/MVCC), so no lock is needed.
- **How does an app fix a 409?** Re-read the document, apply the change again, and save with the new `_rev`.
- **MySQL difference?** InnoDB row locks: the second session waits. An order plus its items is a transaction across two tables; in CouchDB, one order is one document, so one update is atomic.
- **Why can Mango not count?** Mango only filters; aggregation uses MapReduce views (or `GROUP BY` in MySQL).
- **Where is the 500-order upload?** One `_bulk_docs` HTTP request with the JSON file (see the commands in Part 2); Fauxton creates one document at a time.
- **What is the MySQL equivalent of the count by status?**
```sql
SELECT status, COUNT(*) AS orders FROM shoptrack_500.orders GROUP BY status;
```
  It returns 125 for each of the four statuses.
