# How to Add New Commands

This page explains how to format new command entries to match wiki standards.

---

## 🔢 Numeric Linkset Commands

Use this template when documenting a `num ==` style command:

```markdown
## `<ID>` – `<Command Name>`  
**Used In:** `filename.lsl`, `another_script.lsl`  
**Category:** (e.g., Character, Inventory, System, etc.)

---

### 🔧 Function  
Short explanation of what this command does.

---

### 📥 Receiving Example

```lsl
if(num == <ID>){ // <Command Name>
    // script logic here
}
```

---

### 📝 Notes
- Any warnings, expected order of execution, etc.

---

### 🧪 Example Use Case

```lsl
llMessageLinked(LINK_THIS, <ID>, "msg", "key");
```
```

---

## 💬 String/Chat Commands

```markdown
## `<COMMAND_NAME>` – `<Command Purpose>`  
**Used In:** `filename.lsl`  
**Function:** Brief summary.

---

### 📥 Receiving Example

```lsl
if(command == "<COMMAND_NAME>"){
    // script logic
}
```

---

### 📝 Notes
- Conditions for this command to run, required data, etc.
