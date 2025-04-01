# Command ID Prefixes

These are special filters that define **how** a command is routed or restricted.

---

### `CHID` – Character ID
Only read by the target character.

**Format:**  
```
CHID,Sender Name,Sender ID,command,data
```

---

### `RELAY` – Parse To Link Message *(Deprecated)*  
Turns any call into a Link Message.

**Format:**  
```
LINK#,data
```

---

### `MET` – Restrict Distance  
Restricts command based on proximity.

**Format:**  
```
#MET,Sender Name,Sender ID,command,data
```

---

### `GLOBAL` – Global Broadcast  
Sends to all in audible range.

**Format:**  
```
GLOBAL,Sender Name,Sender ID,command,data
```

---

### `FUNGUS` – Fungus Tag Broadcast  
Sends to HUDs with the "Fungus" tag.

**Format:**  
```
FUNGUS,Sender Name,Sender ID,command,data
```
