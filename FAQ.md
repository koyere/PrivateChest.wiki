# ❓ Frequently Asked Questions (FAQ)

This page answers common questions about using and troubleshooting **PrivateChest Free**.

---

## 🔐 How do I lock a chest?

Use the command:
```bash
/lockchest
```
Then follow the prompt to set a password. The chest will be protected and only accessible with that password.

## 🔓 How do I unlock a chest?
Use:

```bash
/unlockchest
```
Then enter your password when prompted. You must be looking directly at the chest you want to unlock.

## 🧱 Can I lock double chests?
Yes!
If lock-double-chests: true is set in config.yml, the plugin will protect both parts of a double chest together.

## 👤 Can staff access protected chests?
Only if they have the privatechest.bypass permission. This allows them to open or break any locked chest.

## 🔧 How do I edit the plugin messages?
Edit the messages.yml file inside the plugin folder. Then run:

```bash
/privatechest reload
```
To apply the changes.

## 🧼 What does /clearchests do?
This command scans the saved chest data and removes entries for chests that no longer exist in the world. Use it to clean up old data.

## 🔁 How do I update the plugin?

* Download the new .jar file.
* Stop the server.
* Replace the old .jar in /plugins/.
* Start the server again.

Your data and config will be preserved unless major changes are introduced.

## ❌ Why can't I break my own locked chest?
If prevent-break: true is enabled in config.yml, chests can't be broken — even by their owner — until they are unlocked. Use /unlockchest first.

## 📦 Where is chest data stored?
In the file:

```bash
plugins/PrivateChest/data.yml
```
This file contains all locked chest data, indexed by location and owner.

## 🌍 Can I use this plugin with claims or regions?
Yes, but PrivateChest operates independently. It doesn't integrate with WorldGuard, Lands, or GriefPrevention directly. Use bypass permission for trusted users if needed.