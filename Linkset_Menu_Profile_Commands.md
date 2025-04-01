# Linkset – Menu & Profile Commands

### `14002` – Menu Responses  
Used to process LSL Library menu output.

```lsl
if(num==14002){
    getMenuData();
}
```

---

### `ALLPROF` – Profile List  
Calls `runChProfs()` to display profiles.

---

### `DOWNLOAD` – Download Character  
Handles HUD-side logic before triggering `10000`.

---

### `SAVESETT` – Save Settings  
Stores HUD layout + resolution via HTTP call.

---

### `PROFILE` – Profile Commands  
Subcommands:
- CREATE
- NEW
- DELETE
- CONFIRMDELETE
- fallback = fetch

---

### `MENUSEND` – Relay Menu Result  
Forwards menu result string to server/NPCs.

---

### `REMOVETARGET` – Clear Target  
Sets target to NULL_KEY.
