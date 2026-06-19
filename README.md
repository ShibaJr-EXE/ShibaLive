# ShibaLive

A premium, lightweight Fabric mod designed for Minecraft **26.1.2** (running on Java 25) that allows players with the streamer role to toggle their `[LIVE]` status in-game.

---

## 🚀 Features

*   **In-Game Toggle**: Toggle your live status on/off instantly with a simple chat command: `/live`.
*   **TAB List Integration**: Prepends a stylish red `[LIVE]` tag before your name in the TAB list.
*   **Chat & Nametag Integration**: Automatically displays the `[LIVE]` tag before your name in chat messages and above your head in the nametag.
*   **LuckPerms API Integration**: When LuckPerms is installed, it injects a transient prefix (`§c§l[LIVE] §r`), aligning perfectly with existing prefixes and group rules.
*   **Vanilla Mixin Fallbacks**: Works out of the box even without LuckPerms by using native Mixins into player displayName and listName methods.
*   **Persistence**: Automatically saves the live status of players in `config/shibalive.json` so states survive server restarts.

---

## 🛠 Commands & Permissions

### Commands
*   `/live` - Toggles live status.
    *   *Messages on toggle:*
        *   🔴 `Du bist jetzt LIVE!` (Now Live)
        *   ⚪ `Du bist nicht mehr LIVE!` (No longer Live)

### Permissions
*   `shibalive.live` - Grants permission to use the `/live` command.
    *   *Default Fallback:* Operators with command level 2 (GAMEMASTERS) or higher.

---

## 📥 Installation

1. Make sure you are using Minecraft **26.1.2** with **Fabric Loader**.
2. Drop `ShibaLive-1.0.0.jar` into the `mods` folder of your Fabric server.
3. Configure roles and permissions (e.g. using LuckPerms) to grant `shibalive.live` to streamers.
4. Restart your server.

---

## ⚙ Build & Development Environment
*   **Minecraft Version**: `26.1.2`
*   **Java Version**: `JDK 25`
*   **Gradle Build System**: `9.6.0`
*   **Loom Plugin**: `1.15.5`
