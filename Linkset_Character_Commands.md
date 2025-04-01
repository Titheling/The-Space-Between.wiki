# Linkset – Character Commands

### `3000` – Select Character for Download  
Triggers `runPlChars()` to request character list.

```lsl
if(num==3000){
    runPlChars();
}
```

---

### `10000` – Fetching Character  
Starts character data download.

```lsl
if(num==10000){
    llMessageLinked(LINK_THIS, 0, "1", "");
    runDownload(llCSV2List(msg));
}
```

---

### `10001` – Register to In-World Server  
Registers a character with the in-world database.

```lsl
if(num==10001){
    relay(4,",REGISTER,"+llLinksetDataRead("pc_alias")+","+llLinksetDataRead("pc_dicemode"));
}
```

---

### `10002` – Scripts Finished Reading Fetch  
Confirms child scripts have processed character data.

```lsl
if(num==10002){
    if(scriptsComplete == 5){
        scriptsComplete = 0;
        say("Character Loaded...");
        llMessageLinked(LINK_THIS, 81000, "", "");
        llMessageLinked(LINK_THIS, 81100, "", "");
    } else {
        ++scriptsComplete;
    }
}
```
