# Server Commands

These trigger server or HUD feedback behaviors.

---

### `PING` – Ping/Pong Test  
Mostly deprecated.

---

### `MENU` – Create Interaction Menu  
**Format:**  
```
MENU,msg||timer||button1||CMD,data||...
```

---

### `SPEAK` – Send HUD Message  
**Format:**  
```
SPEAK,alert,message
```

**Alerts:**
- 100–103: Chat as character
- 0–3: Owner messages

---

### Other Server Commands  
(Deferred: `FUNGUS`, `APPLYDREAM`, `CMDROLL`, `RELOAD`, `SET`, `INV`)
