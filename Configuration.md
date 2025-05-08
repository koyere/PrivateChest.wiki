# ⚙️ Configuration (config.yml)

This page explains each option in the `config.yml` file of **PrivateChest Free**.

You can find the file at:

plugins/PrivateChest/config.yml

---

## 🔧 Configuration Options

```yaml
password-length: 4
lock-double-chests: true
notify-on-access: true
prevent-break: true
prevent-access-without-unlock: true
```

## 🔐 password-length

Type: Integer
Default: 4

Description: Minimum length required for passwords when locking chests.

## 📦 lock-double-chests

Type: Boolean
Default: true

Description: Enables support for locking double chests as a single protected unit.

## 🔔 notify-on-access

Type: Boolean
Default: true

Description: Sends a message to the player when someone tries to open their locked chest.

## 🛡️ prevent-break

Type: Boolean
Default: true

Description: Prevents players (without privatechest.bypass) from breaking protected chests.

## 🚫 prevent-access-without-unlock

Type: Boolean
Default: true

Description: Prevents opening the chest without using /unlockchest.

## 💾 Reloading the Config
To apply changes made to this file, run the following command in-game or from console:
```yaml
/privatechest reload
```

⚠️ Note: If you set invalid values, the plugin may revert to defaults or show errors.

## 🛠️ Advanced Setup
For advanced setups or plugin integration (e.g., protection plugins, claim systems), use the privatechest.bypass permission for trusted staff.