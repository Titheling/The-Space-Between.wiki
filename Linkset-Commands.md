# Linkset Command Reference

This page lists all known numeric commands used in TSB HUD scripts via `llMessageLinked`.

Each command entry includes:
- Command ID
- Description of function
- Receiving pattern
- Sample code
- Notes or warnings

---

## 🔢 Commands

### `500` – Clear Target  
**Used In:** `communications.lsl`  
**Function:** Clears the currently set target, resetting to `NULL_KEY`.

```lsl
if(num == 500){ // Clear Target
    setTarget("-", "NULL", NULL_KEY, 2);
}
```

---

### `10000` – Fetching Character  
**Used In:** `main.lsl`  
**Function:** Initiates a download of the currently selected character.

```lsl
if(num == 10000){
    llMessageLinked(LINK_THIS, 0, "1", "");
    runDownload(llCSV2List(msg));
}
```

---

(Include additional entries as needed, following the [standard format](./Adding-New-Commands))
