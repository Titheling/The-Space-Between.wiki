# Character Commands

Used to query or manipulate HUD state, conditions, and character stats.

---

### `SOS` – Modify SOS  
**Format:** `SOS,amount,type`  
Types: `0 = Piercing`, `1 = Mental`, `2 = Physical`

---

### `GET` – Retrieve HUD/LSD Data  
**Format:**  
```
GET,item::item::item::
```

**Returns:**  
```
GIVE,item=value::item=value
```

---

### `GETKITH` / `GETTRAIT` – Deprecated variants of GET

---

### `ADJCOND` – Modify Conditions  
Used to apply or remove a status effect (like "Intangible").

Conflict Format:
```
ADJCOND,COND#,Rounds,isNew
```

Non-Conflict Format:
```
ADJCOND,COND#,Time,DataList
```

> See full condition list in master document.

---

### `BLIGHT`, `SECRETS`, `IDLESEC`  
Add/remove effects or secrets. Each uses simple data string input.

