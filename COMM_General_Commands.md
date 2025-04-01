# General Commands

These are base-level commands used for routing or triggering HUD logic.

---

### `LINK` – Create Link Message  
Creates a `llMessageLinked` using a specific link number.

**Format:**  
```
LINK,LINK#,data
```

**Examples:**
- `LINK,50005` → Push recipient 10m away
- `LINK,30003,3` → Set FP to 3

---

### `CONFLICT` – Send to Conflict Server  
Targets a specific conflict group.

**Format:**  
```
0,CONT,Sender ID,CONFLICT,data
```
