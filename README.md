<p align="center">
  <img src="docs/season.png" width="700" alt="Genesis-Sanctuary"/>
</p>

<h1 align="center">🦕 Genesis Sanctuary — Prehistoric & Mythic Park Builder</h1>

<p align="center">
  <strong>Build the Park · Breed Creatures · Run the Arena · Android &amp; Windows</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity%206-000000?style=for-the-badge&logo=unity&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/Windows-0078D7?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status--In%20Development%200.2.0-FF6D00?style=for-the-badge"/>
</p>

---

## 📖 Overview

**Genesis Sanctuary** (by Park Egg) is a 3D park-building game: hatch and breed prehistoric and mythic animals, build enclosures, serve guests and grow the park. Playable in Vietnamese and English.

### 🎯 What It Does

1. 🏗️ **Build** enclosures, paths, buildings and decorations on your own land
2. 🥚 **Hatch and breed** animals, edit genes with DNA
3. 👥 **Serve** guests and earn income, including while offline
4. ⚔️ **Fight** in the arena
5. 📜 **Follow** quests, seasonal events and a story-driven tutorial
6. 🌙 **Watch** day and night change the park

---

## 🏗️ System Architecture

```
┌──────────────────┐    ┌──────────────────────┐    ┌──────────────────┐
│  Core            │    │  Game                │    │  Presentation    │
│  Simulation      │◀───│  Bootstrap, Save     │◀───│  3D views, UI    │
│  Systems, Data   │    │  Store, Updates      │    │  Camera, Audio   │
│  Formulas        │    │  Definitions         │    │  Animals, Arena  │
└──────────────────┘    └──────────────────────┘    └──────────────────┘
        ▲
        │  balance spreadsheet → CSV import → validation
```

---

## 📸 Screenshots

### Park buildings
<p align="center">
  <img src="docs/buildings.png" width="700" alt="Park buildings"/>
</p>

### Animal enclosure
<p align="center">
  <img src="docs/enclosure.png" width="700" alt="Animal enclosure"/>
</p>

### Weekly quests
<p align="center">
  <img src="docs/quests.png" width="700" alt="Weekly quests"/>
</p>

---

## ✨ Key Features

### 🎮 Gameplay
| Feature | Description |
|---------|-------------|
| **Breeding & Lab** | Hatchery, breeding and gene systems |
| **Guests** | Visitor behaviour, needs and small requests |
| **Economy** | Multiple currencies, production and timers |
| **Quests** | Main story, daily, weekly, seasonal and achievements |
| **Conservation** | Conservation fund and enclosure upgrades |

### ⚙️ Engineering
| Feature | Description |
|---------|-------------|
| **Layered assemblies** | Core, Game, Presentation and Editor are separate asmdefs |
| **Automated tests** | 500+ test cases |
| **Addressables** | Art split into downloadable bundles |
| **Safe saves** | Signed saves, backup before each update |
| **Editor tooling** | Scripted art setup, data validation and builds |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Engine** | Unity 6 (URP) |
| **Language** | C# (about 55,000 lines) |
| **Content** | Addressables, Git LFS |
| **Platforms** | Android, Windows |

---

## 📂 Project Structure

```
Assets/_Project/Scripts/
├── Core/           # Simulation and game rules
├── Game/           # Bootstrap, save, store, updates
├── Presentation/   # 3D views, UI, camera, audio
└── Editor/         # Build and content tools
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> The game is in development; features and visuals may change.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>
