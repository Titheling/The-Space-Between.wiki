# The Space Between – Linkset Command Wiki

Welcome to the official reference for Linkset-based communication used in **The Space Between (TSB) HUD** and related projects.

**This page is a work in progress. Formatting may be inconsistent or information may be incomplete. I'm figuring it out.**

This wiki documents:
- Numeric commands (sent using `llMessageLinked`)
- String-based commands (received via `command == "..."`)
- Expected input/output behavior
- Script integration patterns
- Legacy and deprecated codes (temporary - marked accordingly)

> 🛠️ **Note:** All content here is publicly viewable. Avoid including sensitive data, passwords, or owner-specific logic.

---

## 📚 Index

- [Linkset Commands](./Linkset-Index) – Numeric codes (e.g., `if(num == 10000)`) used with LINK command to active Linkset Messages
- [COMM Commands](./COMM-Index) – String-based commands (e.g., `if(command == "DOWNLOAD")`) utilized with the Communications Script
- [Adding New Commands](./Adding-New-Commands) – Formatting guidelines for contributors
- [Legacy & Deprecated](./Legacy-and-Deprecated) – Old or superseded logic

---

## ✍️ Contributing

All team members are encouraged to help maintain this wiki. Please follow the formatting standards and note any changes in the `Last Updated` section of each page.

If you're unsure how to categorize a command, reach out to Vanguard or check the `Linkset-Commands` page for examples.
