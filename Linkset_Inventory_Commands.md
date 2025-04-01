# Linkset – Inventory Commands

### `10010` – Fetch Inventory Info by Type  
Grabs character inventory grouped by type.

```lsl
if(num==10010){
    string URL = formatHTTP("segment=inv&part=lookup",
        "&id="+llLinksetDataRead("pc_chId")+
        "&offset="+llLinksetDataRead("invOffset")+
        "&type="+msg
    );
    addHTTP(URL);
}
```

---

### `300001` – Adjust Inventory (Remove Count)  
Removes oddments if not in demo.

```lsl
if(num==300001){
    if(!conflictDemo){
        list data = llCSV2List(msg);
        string oddment = llList2String(data,0);
        integer count = llList2Integer(data,1);
        ...
    }
}
```
