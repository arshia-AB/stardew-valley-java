# 🌾 StardewValley

A multiplayer farming-simulation game inspired by **Stardew Valley**, built with [libGDX](https://libgdx.com/) as a term project for the Advanced Programming course (Computer Engineering Department, Sharif University of Technology).

The project started from the [gdx-liftoff](https://github.com/libgdx/gdx-liftoff) template and evolved through three phases: a terminal-based core game, a full graphical single-player experience, and finally a **real-time online multiplayer** game built on a Client-Server architecture.

<p align="center">
  <img src="3.gif" alt="Gameplay Preview" width="700"/>
</p>

---

## 📖 About the Project

Players manage their own farm: planting and harvesting crops, raising animals, fishing, cooking, and crafting. They can socialize with other players (friendship, gifts, marriage), trade items, complete quests together, and play it all **online, at the same time**, from different machines.

| Phase | Description |
|---|---|
| **Phase 1** | Core game logic as a terminal (CLI) application — farming, animal husbandry, cooking, shops, user accounts |
| **Phase 2** | Full graphical rewrite using libGDX — visuals for seasons/weather, animated movement, a fishing mini-game, crafting/cooking UIs, NPCs, and social interactions |
| **Phase 3** | Real-time online multiplayer via a Client-Server architecture — lobbies, a live map, chat, trading, group quests, and a live scoreboard |

---

## ✨ Features

### 🧑‍🌾 Core Gameplay
- Full account system (sign-up, login, security question, password recovery)
- Farming: planting, watering, and harvesting, affected by season and weather
- Animal husbandry: feeding, petting, and collecting produce
- Fishing mini-game with different fish movement patterns and "perfect catch" bonuses
- Crafting and cooking with unlockable recipes and processing machines
- Inventory, Skills, and Journal systems
- Day/night cycle, seasons, and weather visual effects (rain, snow, lightning)

### 🎮 Graphics & UI
- Full menu flow (login/sign-up, main menu, profile, in-game menu) built with libGDX
- Tile-based world map with character movement and animation
- NPCs with dialogue and individual quests
- Social interactions: friendship, gifting, and marriage

### 🌐 Online Multiplayer
- Client-Server architecture using Java Threads for concurrent, real-time gameplay
- Lobby system (public/private, password-protected, up to 4 players)
- Real-time map showing other players, NPCs, and world state live
- Pop-up emote/reactions displayed above player characters
- Public and private in-game chat
- Live player-to-player trading
- Group quests with shared progress tracking
- Live scoreboard with real-time ranking
- Disconnect/reconnect handling
- In-game voting to kick a player or force-terminate the session

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Java (JDK 23 (the source level in [build.gradle](build.gradle))) |
| Game framework | [libGDX](https://libgdx.com/) |
| Desktop backend | LWJGL3 |
| Build tool | Gradle (wrapper included, no separate installation needed) |
| Networking | Java Sockets (TCP) — Client-Server architecture |
| Concurrency | Java Threads |
| Data persistence | SQLite |

---

## 📂 Project Structure

The project follows the standard [gdx-liftoff](https://github.com/libgdx/gdx-liftoff) module layout:

- **`core`** — the main module, containing the game logic shared by all platforms (game rules, entities, and the client/server/networking code).
- **`lwjgl3`** — the desktop platform launcher, built on LWJGL3.

---

## 🚀 Getting Started

### Prerequisites
- JDK 21 or newer
- No need to install Gradle separately — the Gradle wrapper (`gradlew` / `gradlew.bat`) is included in the repository.

### Clone the repository
This is a fork of a [Sharif team project](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-55). To work with this copy, use the following commands.

```bash
git clone https://github.com/arshia-AB/stardew-valley-java.git
cd stardew-valley-java
```

### Running the game
Start the desktop client with:
```bash
sh gradlew lwjgl3:run
```
On Windows, use `gradlew.bat lwjgl3:run` from Command Prompt. The first build needs network access for dependencies.

This launches the game window. Since this is a networked multiplayer game, hosting or joining a session (starting/connecting to the server) is done from within the game's own menus once it's running, rather than through a separate Gradle task.

### Useful Gradle tasks
| Task | Description |
|---|---|
| `build` | Builds sources and archives of every project |
| `clean` | Removes `build` folders (compiled classes and archives) |
| `lwjgl3:jar` | Builds a runnable jar, found at `lwjgl3/build/libs` |
| `lwjgl3:run` | Starts the desktop client |
| `test` | Runs unit tests (if any) |
| `idea` / `eclipse` | Generates IntelliJ / Eclipse project files |
| `cleanIdea` / `cleanEclipse` | Removes IntelliJ / Eclipse project data |

Useful flags: `--continue` (don't stop on errors), `--daemon` (use the Gradle daemon), `--offline` (use cached dependencies), `--refresh-dependencies` (force dependency validation).

Most non-project-specific tasks can be scoped to a single module with a `name:` prefix — for example, `core:clean` cleans only the `core` module.

---

## 🎹 Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move (up / left / down / right) |
| `C` | Use tool / place item |
| `X` | Interact / perform action |
| `E` or `Esc` | Open menu |
| `F` | Open Journal |
| `M` | Open map |
| `T` | Switch toolbar |
| `Tab` | Open dialogue box |
| `Scroll Wheel` | Change selected item |
| `0`–`9`, `-`, `=` | Inventory shortcuts |
| `B` | Open crafting menu |
| Left click | Same as `C` |
| Right click | Same as `X` |

---

## 📄 License

This project was developed for educational purposes as part of a university course assignment.
