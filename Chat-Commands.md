# String-Based Commands

These commands are usually received via a variable like `command` or parsed from a linked message string.

Each entry includes:
- Command name
- Description
- Usage pattern
- Receiving function
- Notes

---

## 💬 Commands

### `DOWNLOAD` – Download Character  
**Used In:** `main.lsl`  
**Function:** Begins download of a selected character. Checks for conflict status, then proceeds.

```lsl
if(command == "DOWNLOAD"){
    if((integer)llLinksetDataRead("inConflict")){
        say("Unable to swap characters while In-Conflict", 1);
    } else {
        // initiate download
    }
}
```

---

### `SAVESETT` – Save HUD Settings  
**Used In:** `main.lsl`  
**Function:** Writes HUD position and resolution data to the server.

```lsl
if(command == "SAVESETT"){
    vector pos = llGetLocalPos();
    // builds HTTP call
}
```

---

More commands are available in the full command list. For new additions, see: [Adding New Commands](./Adding-New-Commands)
