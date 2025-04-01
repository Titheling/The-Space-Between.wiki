# Targeting Commands

Used to handle setting and requesting targeting information.

---

### `ADDTARGET` – Set Target to Sender  
Can optionally take manual target data (name, alias, UUID).

---

### `REMOVETARGET` – Remove Target  
Conditionally removes target if UUID matches.

---

### `REQINGTARGET` – Incoming Target Request  
Used for opening a target request menu. Auto-accepts if already targeting sender.

---

### `REQTARGET` – Send Targeting Request  
**Format:**  
```
REQTARGET,chID,UUID,type
```

---

### `REQUINGTARGETSTATS` / `GIVETARGETSTATS`  
Exchanges stat arrays between HUDs.

---

### `REJECTTARGET` – Reject a Targeting Request
