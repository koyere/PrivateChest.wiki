# 💬 Custom Messages (messages.yml)

This page explains how to customize all plugin messages through the `messages.yml` file.

You can find this file at:

plugins/PrivateChest/messages.yml

---

## 📝 How It Works

- Messages are fully editable.
- You can use **color codes** using `&` (e.g. `&a`, `&c`, `&6`).
- Supports placeholders like `%player%`, `%chest_location%` if specified.

---

## 🧾 Example File

```yaml
prefix: "&7[&6PrivateChest&7] "
chest-locked: "&aYour chest has been locked successfully!"
chest-unlocked: "&aChest unlocked!"
wrong-password: "&cIncorrect password."
already-locked: "&eThis chest is already locked."
not-your-chest: "&cYou don't own this chest!"
chest-cleared: "&aRemoved %count% orphaned entries."
reload-complete: "&aPrivateChest config reloaded!"
```

## 🟩 Message Keys

Key | Description
-- | --
prefix | Shown before every message
chest-locked | When a player successfully locks a chest
chest-unlocked | When the correct password is entered
wrong-password | When the entered password is incorrect
already-locked | When trying to lock an already protected chest
not-your-chest | When another player tries to open the chest
chest-cleared | Result of /clearchests
reload-complete | Result of /privatechest reload

## 🎨 Color Codes
You can use Minecraft color codes with &:

* &a = Green
* &c = Red
* &e = Yellow
* &7 = Gray
* &6 = Gold

Example:

```yaml
chest-locked: "&aYour chest has been &lprotected!"
```

## 🔁 Reload After Editing

To apply your message changes, run:
```yaml
/privatechest reload
```
💡 Tip: Use clear, friendly messages to help players understand what’s happening.
