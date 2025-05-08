# 💬 Commands

Below is a full list of available commands in **PrivateChest Free**, along with usage and descriptions.

---

## 🔐 Player Commands

### `/lockchest`
**Description:**  
Locks the chest you are looking at with a personal password.

**Usage:**  
```bash
/lockchest
```

## How it works:

When you execute the command, a GUI or prompt will ask you to enter a password.

This chest is now protected and can only be accessed using your password.

```bash
/unlockchest
```
Description:
Unlocks a previously locked chest.

Usage:
```bash
/unlockchest
```
How it works:

When you run this command and look at a locked chest, you’ll be prompted for the correct password.

## ⚙️ Admin & Utility Commands
```bash
/privatechest reload
```
Description:
Reloads the plugin’s configuration and message files.

Usage:
```bash
/clearchests
```
Description:
Removes orphaned chest data from data.yml (for example, when chests no longer exist in the world).

Usage:
```bash
/clearchests
```
⚠️ Use with caution — only run this if you're sure players no longer need access to those chests.

## ℹ️ Command Access
Players must have the appropriate permissions (see Permissions page).

Admin commands require privatechest.admin permission.

## 📌 Notes
All commands can be run from the console (except /lockchest and /unlockchest, which require a player).