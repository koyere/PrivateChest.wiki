# 🔑 Permissions

This page lists all available permissions in **PrivateChest Free** and explains what each one does.

---

## 👤 Player Permissions

### `privatechest.use`
**Description:**  
Allows the player to use `/lockchest` and `/unlockchest` commands.

**Default:**  
`true` (granted to all players by default)

---

## 🛡️ Protection Bypass

### `privatechest.bypass`
**Description:**  
Allows a player to open and break any locked chest, regardless of ownership.

**Use case:**  
For moderators or staff who need to inspect protected chests.

**Default:**  
`op` (not granted to regular players)

---

## 🛠️ Admin Permissions

### `privatechest.admin`
**Description:**  
Allows access to admin commands like:
- `/privatechest reload`
- `/clearchests`

**Default:**  
`op`

---

## 🔍 Summary Table

| Permission             | Description                         | Default |
|------------------------|-------------------------------------|---------|
| `privatechest.use`     | Use `/lockchest` and `/unlockchest` | true    |
| `privatechest.bypass`  | Open/break any protected chest      | op      |
| `privatechest.admin`   | Use admin commands                  | op      |

---

## ℹ️ How to Assign Permissions

If you're using a permissions plugin (like LuckPerms), you can assign them like this:

```bash
/lp user <player> permission set privatechest.use true
```

Or use your server’s preferred permissions manager.
