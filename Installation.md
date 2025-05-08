# 📥 Installation Guide

This guide will help you install or update **PrivateChest Free** on your Minecraft server.

---

## ✅ Supported Versions

- Minecraft **1.16 to 1.21.5**
- Compatible with **Spigot**, **Paper**, **Purpur**, **Pufferfish**, and other Bukkit forks

---

## 🧾 Requirements

- **Java 17 or higher**
- Bukkit-compatible server
- Proper file permissions to read/write in `/plugins/`

---

## 📦 Installation Steps

1. Download the latest version of the plugin:
   - [SpigotMC](https://www.spigotmc.org/resources/privatechest.124359/)
   - [Modrinth](https://modrinth.com/plugin/privatechestfree)
   - [Polymart](https://polymart.org/product/7633/privatechest)

2. Place the `.jar` file into your server’s `/plugins/` folder.

3. Restart the server (or use `/reload` if enabled).

4. A folder named `/PrivateChest/` will be created with the following files:
   - `config.yml`
   - `messages.yml`
   - `data.yml` (stores locked chests)

5. You’re ready! Players can now lock chests using `/lockchest`.

---

## 🔄 Updating the Plugin

1. **Stop the server.**
2. Replace the old `.jar` file with the new version.
3. Start the server again.
4. The plugin will automatically migrate old data if needed.

> 🔔 Always back up your server before updating!

---

## ❓ How to Check If It Works

- Place a chest in-game.
- Run `/lockchest`
- The chest should now be protected and require your password to access.

---

## ⚠️ Notes

- The plugin does **not** require any database (flatfile-based).
- Make sure the server has permissions to write in the `plugins/PrivateChest/` folder.
