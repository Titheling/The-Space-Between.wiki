
# Linkset Command Reference

Used in: **TSB HUD**  
Some overlap with other projects due to common logic and systems.

_Last Updated:_ **Feb 16, 2025**  
_Scripts Reviewed:_ `main copy.lsl`, `main.lsl`, `communications.lsl`

---

This is less an include and more a list of linkset data numbers and their associated Actions
Used in TSB HUD, though due to familiarity likely has overlaps with other projects

Last Updated:
- Feb '16 2025

Scripts Reviewed:
- main copy.lsl
- main.lsl
- communications.lsl

# 500 - Clear Target
Used In:
- communications.lsl

Functions:
-   Sets active target to NULL_KEY

    Recieving:
    if(num==500){ // Clear Target
        setTarget("-","NULL",NULL_KEY,2);
    }

# 3000 - Select Character for Download
Used In: 
- main.lsl

Functions:
-   Runs runPlChars(); to recieve player characters from server

    Recieving:
    if(num==3000){ // Select Character for Download
        runPlChars();
    }

# 10000 - Fetching Character
Used In: 
- main.lsl

Functions:
-   Sends LSM #1 (Currently unlisted)
-   Runs runDownload() to begin character download, uses msg

    Recieving:
    if(num==10000){ // Fetching Character
        llMessageLinked(LINK_THIS,0,"1","");
        runDownload(llCSV2List(msg));
    }

# 10001 - Register to In-World Server
Used In:
- communications.lsl

Functions:
-   Compiles a message to send to InWorld Server after Character Download

    Recieving:
    if(num==10001){ // Register to In-World Server
        // REGISTER, CH Name, dicemode -- Will need other things added laster, such as IC/OOC, LFRP, Etc...
        //send("dicemode needs updated post-LSD");
        relay(4,",REGISTER,"+llLinksetDataRead("pc_alias")+","+llLinksetDataRead("pc_dicemode"));
    }
...
(continued with all the remaining entries)
