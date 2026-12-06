# Emoji Universe: Maze & RPG Studio

**A retro arcade and RPG studio combining procedural maze exploration, 3D hero creation, and tactical turn-based combat.**

![License: GNU AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)
![Built with React & Vite](https://img.shields.io/badge/React%20%7C%20Vite-626262?style=flat&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Usage Examples](#-usage-examples)
- [Architecture Overview](#-architecture-overview)
- [Project Structure](#-project-structure)
- [Core Game Systems](#-core-game-systems)
- [Contributing Guidelines](#-contributing-guidelines)
- [FAQ & Troubleshooting](#-faq--troubleshooting)
- [Roadmap](#-roadmap)
- [Support & Community](#-support--community)

---

## 🎮 Project Overview

**Emoji Universe** is an innovative web-based game that merges arcade-style maze exploration with deep RPG mechanics. Built with modern web technologies (React 19, Vite, TypeScript, Three.js), it delivers a playable retro experience with contemporary graphics and game design.

### Core Concept

Players navigate through procedurally-generated emoji-themed mazes while managing customizable hero avatars. Each playthrough combines:
- **Procedural maze generation** with varying biomes and difficulty tiers
- **3D hero customization** with parallax effects and character progression
- **Turn-based combat** against bosses and enemies with elemental spells
- **Roguelike mechanics** including perks, bounty contracts, and synergy systems
- **Persistent progression** with achievements, rankings, and cosmetic unlocks

The game integrates the **Google Generative AI** API for server-side operations and uses **Tailwind CSS** for responsive UI styling.

### Design Philosophy

- **Retro aesthetics** with modern web technologies
- **Accessibility-first** responsive design
- **Player agency** through customization and strategic choices
- **Infinite replayability** via procedural generation and roguelike mechanics

---

## ✨ Key Features

### 🏗️ Hero Avatar Studio
- **3D Parallax Card Rendering**: Create custom heroes with emoji combinations, roles (Knight, Mage, Cyber-Ninja, Chef, Astronaut), and customizable appearances
- **Role-Based Progression**: Each role has unique base stats (HP, Attack, Defense) and special abilities
- **Cosmetic Unlocks**: Purchase skins from shop catalog and equip familiars (Owl, Wolf, Fairy, Dragonling)
- **Royal Ranking System**: Track hero progression through 20+ rank tiers

### 🌈 Procedural Maze Exploration
- **8 Biomes**: Cyber Neon, Medieval Citadel, Sunken Atlantis, Solar Supernova, Emerald Forest, Cryo Frost, Quantum Void, Retro Synth
- **6 Difficulty Tiers**: Blitz (7×7) through Ultra (21×21) with scaling challenges
- **Dynamic Hazards**: Sector anomalies, weather effects, and environmental modifiers
- **Collectibles**: Stars, chests, bounty items with reward mechanisms
- **3D Viewport**: First-person maze navigation with Three.js rendering

### ⚔️ Turn-Based Battle System
- **Arena Combat**: One-on-one and multi-enemy encounters on procedurally-placed terrain
- **Elemental Spells**: Cosmic, Neon, Ocean, Forest, Gold elements with unique effects
- **Shield Mechanics**: Active defense with cooldown systems
- **Elite Enemies**: Affixed enemies (Armored, Vampiric, Blazing) with special abilities
- **Combat Terrain**: Walls, obstacles affecting tactical positioning

### 🎲 Roguelike Mechanics
- **Perk System**: Unlock passive bonuses during runs (health boosts, damage multipliers, etc.)
- **Bounty Contracts**: Progressive quests with scaling rewards
- **Tarot Card Events**: Random encounters providing strategic choices
- **Gear Forging**: Craft relics and equipment through recipes
- **Glyph Synergies**: Combine glyphs for stacking bonus multipliers

### 📊 Progression & Persistence
- **LocalStorage Save System**: Persist coins, hero roster, achievements, and run history
- **Achievement Catalog**: Track milestones and unlock rewards
- **Run Statistics**: Monitor playtime, enemies defeated, coins earned
- **Guild Orders**: Special challenges with unique rewards
- **Multiverse Profiles**: Track cross-run statistics and leaderboards

---

## 🚀 Quick Start

### Try It Live (AI Studio)

The project is designed to run in **Google AI Studio** with Gemini API integration:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/svend4/gameco.git
   cd gameco
   ```

2. **Install dependencies**:
   ```bash
   bun install
   # or npm install / yarn install
   ```

3. **Set up environment** (if running standalone):
   ```bash
   cp .env.example .env.local
   # Add your GOOGLE_GENAI_API_KEY if needed for server-side operations
   ```

4. **Start development server**:
   ```bash
   bun run dev
   # Runs on http://localhost:3000
   ```

5. **Build for production**:
   ```bash
   bun run build
   # Output in ./dist
   ```

---

## 📦 Installation

### Prerequisites

- **Node.js** 18.0 or higher (or **Bun** runtime)
- **npm**, **yarn**, or **bun** package manager
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Step-by-Step Installation

```bash
# 1. Clone the repository
git clone https://github.com/svend4/gameco.git
cd gameco

# 2. Install dependencies
bun install
# Alternative: npm install or yarn install

# 3. Create environment file (optional for standalone)
cat > .env.local << EOF
# Google Generative AI API Key (for server-side features)
# VITE_GENAI_API_KEY=your_api_key_here
EOF

# 4. Run development server
bun run dev
# Server listens on http://localhost:3000

# 5. Access in browser
# Open http://localhost:3000 in your web browser
```

### Available Scripts

```bash
bun run dev      # Start development server with Vite
bun run build    # Build production bundle
bun run preview  # Preview production build locally
bun run clean    # Remove dist and build artifacts
bun run lint     # Type-check with TypeScript
```

### Docker Deployment (Optional)

For containerized deployment:

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json bun.lock ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "run", "preview"]
```

---

## 🎯 Usage Examples

### Starting a Game Session

1. **Title Screen**: Press "New Game" to begin
2. **Hero Selection**: Choose from your roster or create a new avatar
3. **Difficulty Selection**: Pick a difficulty tier (Blitz through Ultra)
4. **Maze Exploration**: Navigate using arrow keys/WASD
   - Collect stars for points
   - Open chests for rewards
   - Defeat enemies for coins

### Creating a Custom Hero

```typescript
// From the Avatar Studio modal:
const heroAvatar: HeroAvatar = {
  id: 'hero-1',
  name: 'Cyber Knight',
  role: 'Knight',
  baseEmoji: '⚔️',
  accessoryEmoji: '🛡️',
  flagEmoji: '🏴‍☠️',
  backgroundStyle: 'Neon',
  level: 1,
  experience: 0,
  skills: [],
  familiar: 'owl',
};
```

### Navigating the Maze

```typescript
// Player movement in maze
const moveResult = isWalkableTile(maze, newPosition);
if (moveResult.walkable) {
  updatePlayerPosition(newPosition);
  checkForCollectibles(newPosition);
  stepEnemies(); // Advance enemy AI
}
```

### Battle Example

```typescript
// Initiate turn-based combat
const battleState = {
  playerHp: calculateHeroStats(hero).hp,
  playerAtk: calculateHeroStats(hero).atk,
  enemyHp: enemy.hp,
  terrain: generateBattleTerrain(),
  turn: 'player', // Player acts first
};

// Apply elemental spell bonus
const damageMultiplier = evaluateTerrainCombatBuff(
  terrain,
  spellElement,
  targetPosition
);
```

### Unlocking Roguelike Perks

```typescript
// During exploration, randomly offer perks
const perk = ROGUELIKE_PERKS_POOL[Math.floor(Math.random() * ROGUELIKE_PERKS_POOL.length)];

if (player.acceptPerk(perk)) {
  player.stats.hp *= (1 + perk.hpBonusPercent);
  player.perksActive.push(perk);
}
```

---

## 🏗️ Architecture Overview

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19, JSX/TSX | Component-based UI |
| **Build Tool** | Vite 8.3 | Fast dev server & production bundling |
| **Styling** | Tailwind CSS 4.3, Motion | Responsive design & animations |
| **3D Graphics** | Three.js 0.186 | Maze viewport & hero parallax |
| **Language** | TypeScript 7.0 | Type-safe game logic |
| **State Management** | React Hooks | Local component state |
| **Persistence** | LocalStorage API | Save game data |
| **AI Integration** | Google GenAI SDK 2.4 | Server-side operations |
| **Icons** | Lucide React | UI icons |
| **Package Manager** | Bun / npm | Dependency management |

### Application Flow

```
┌─────────────────────────────────────────────────┐
│          App.tsx (Main Game Loop)                │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────────┐  ┌──────────────┐             │
│  │ Title Screen │→ │Hero Selection│             │
│  └──────────────┘  └──────────────┘             │
│                           ↓                      │
│  ┌────────────────────────────────────────┐     │
│  │  Maze3DViewport                        │     │
│  │  - Procedural maze generation          │     │
│  │  - First-person player movement        │     │
│  │  - Enemy AI step function              │     │
│  │  - Three.js rendering                  │     │
│  └────────────────────────────────────────┘     │
│           ↓                           ↓          │
│  ┌─────────────────┐  ┌──────────────────────┐  │
│  │ Collectible Check│  │ Enemy Encounter      │  │
│  └─────────────────┘  └──────────────────────┘  │
│           ↓                           ↓          │
│  ┌─────────────────┐  ┌──────────────────────┐  │
│  │ ArenaBattleModal│  │ Terminal Game State  │  │
│  │ (Turn-based)    │  │ (Victory/Defeat)     │  │
│  └─────────────────┘  └──────────────────────┘  │
│           ↓                                      │
│  ┌────────────────────────────────────────┐     │
│  │  Run Summary & Rewards                  │     │
│  │  - Update hero stats                    │     │
│  │  - Persist to localStorage              │     │
│  │  - Unlock achievements                  │     │
│  └────────────────────────────────────────┘     │
│                                                  │
└─────────────────────────────────────────────────┘
```

### Component Hierarchy

```
App
├── Title Screen UI
├── EmojiAvatarCard (Hero display)
├── AvatarStudioModal (Hero creation)
├── Maze3DViewport
│   ├── Three.js Scene
│   ├── First-person camera
│   └── Procedural maze mesh
├── CartographerMinimap (Top-down view)
├── ArenaBattleModal (Combat UI)
├── SynergyCodexModal (Glyph system)
├── LiminalStargateTransitModal (Transit rewards)
└── GitHubOmniMergeModal (Integration)
```

---

## 📂 Project Structure

```
gameco/
├── src/
│   ├── App.tsx                           # Main game loop & state management
│   ├── main.tsx                          # React entry point
│   ├── index.css                         # Global styles
│   │
│   ├── game/
│   │   ├── rules.ts                      # Core game logic (3,231 lines)
│   │   │   ├── Difficulty configurations
│   │   │   ├── Biome definitions (8 biomes)
│   │   │   ├── Hero avatar system
│   │   │   ├── Familiar companions
│   │   │   ├── Royal ranking system
│   │   │   ├── Elemental spells
│   │   │   ├── Glyph synergy engine
│   │   │   ├── Roguelike perks pool
│   │   │   ├── Bounty contract system
│   │   │   ├── Maze generation algorithm
│   │   │   ├── Enemy AI (CHASER, PATROLLER, GUARDIAN)
│   │   │   ├── Pathfinding (A* implementation)
│   │   │   ├── Tarot card events
│   │   │   ├── Achievement definitions
│   │   │   └── Transaction handlers (upgrades, purchases)
│   │   ├── rules.test.ts                 # Unit tests for core logic
│   │   └── sound.ts                      # Audio/SFX system
│   │
│   └── components/
│       ├── EmojiAvatarCard.tsx           # Hero display card with 3D parallax
│       ├── AvatarStudioModal.tsx         # Hero creation interface
│       ├── Maze3DViewport.tsx            # First-person maze exploration
│       ├── CartographerMinimap.tsx       # Top-down minimap view
│       ├── ArenaBattleModal.tsx          # Turn-based combat UI
│       ├── SynergyCodexModal.tsx         # Glyph system interface
│       ├── LiminalStargateTransitModal.tsx # Transit/reward screen
│       └── GitHubOmniMergeModal.tsx      # GitHub integration modal
│
├── public/                               # Static assets
├── index.html                            # HTML entry point
├── package.json                          # Dependencies & scripts
├── tsconfig.json                         # TypeScript configuration
├── vite.config.ts                        # Vite build configuration
├── metadata.json                         # Project metadata
├── LICENSE                               # GNU AGPL v3
└── README.md                             # This file
```

---

## 🎲 Core Game Systems

### Difficulty System

| Tier | Grid | Stars | Enemies | Use Case |
|------|------|-------|---------|----------|
| **Blitz** | 7×7 | 3 | 1 | Casual/Tutorial |
| **Easy** | 9×9 | 4 | 2 | Standard session |
| **Medium** | 13×13 | 6 | 3 | Challenge run |
| **Hard** | 17×17 | 9 | 4 | Expert players |
| **Mega** | 19×19 | 12 | 5 | Speedrun focus |
| **Ultra** | 21×21 | 16 | 7 | Maximum difficulty |

### Biome System

Each biome features unique visual theme, music, environmental effects:

- **Cyber Neon**: Futuristic/retro-wave aesthetic
- **Medieval Citadel**: Classic fantasy castle
- **Sunken Atlantis**: Underwater ruins
- **Solar Supernova**: Space/cosmic theme
- **Emerald Forest**: Nature/organic setting
- **Cryo Frost**: Ice/arctic environment
- **Quantum Void**: Abstract/dimensional realm
- **Retro Synth**: 80s arcade style

### Role System

| Role | Base HP | Base Atk | Base Def | Special Ability |
|------|---------|---------|---------|-----------------|
| **Knight** | 120 | 15 | 20 | Shield mastery |
| **Mage** | 80 | 25 | 10 | Elemental casting |
| **Cyber-Ninja** | 100 | 20 | 12 | Critical strikes |
| **Chef** | 110 | 18 | 15 | Healing cuisine |
| **Astronaut** | 95 | 22 | 11 | Gravitational tech |

### Enemy AI Types

```typescript
export type EnemyPolicy = 'CHASER' | 'PATROLLER' | 'GUARDIAN';

// CHASER: Actively pursues player using A* pathfinding
// PATROLLER: Follows predefined waypoint routes
// GUARDIAN: Remains stationary, attacks when threatened
```

### Synergy Engine

Glyphs combine to create cascading bonuses:

```typescript
interface GlyphSynergy {
  triggerGlyphs: string[]; // Glyph combination
  bonusLabel: string;
  bonusPercent: number;
  activationDesc: string;
}
```

---

## 🤝 Contributing Guidelines

### Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/gameco.git
   cd gameco
   ```
3. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Install dependencies**:
   ```bash
   bun install
   ```

### Development Workflow

1. **Make changes** to relevant files
2. **Test locally**:
   ```bash
   bun run dev
   # Manually test gameplay
   bun run lint  # Type-check
   ```
3. **Write/update tests** if modifying game logic:
   ```bash
   bun test  # Run test suite
   ```
4. **Commit with descriptive messages**:
   ```bash
   git commit -m "feat(maze): add new biome procedural generator"
   git commit -m "fix(combat): resolve enemy pathfinding bug"
   git commit -m "docs: update README with API reference"
   ```

### Code Style & Standards

- **TypeScript**: Use strict mode, avoid `any` type
- **React**: Functional components with hooks, no class components
- **Naming**: camelCase for variables/functions, PascalCase for components/types
- **Comments**: Add comments for complex game logic, especially in `rules.ts`
- **Testing**: Unit test game logic functions in `rules.test.ts`

### Pull Request Process

1. **Rebase** your branch on latest `main`:
   ```bash
   git rebase origin/main
   ```
2. **Push** your changes:
   ```bash
   git push origin feature/your-feature-name
   ```
3. **Create PR** with:
   - Clear title describing change
   - Description of what/why/how
   - Link to related issues
   - Screenshots if UI changes
4. **Request review** from maintainers
5. **Address feedback** and update PR

### Contribution Areas

#### High Priority
- **Bug fixes**: Combat mechanics, maze generation, save system
- **Performance**: Optimize Three.js rendering, reduce bundle size
- **Accessibility**: Screen reader support, keyboard navigation
- **Documentation**: API docs, gameplay guides, code comments

#### Medium Priority
- **New features**: Additional biomes, enemy types, roguelike perks
- **Game balance**: Difficulty tuning, stat rebalancing
- **Polish**: Animations, visual effects, sound design
- **Testing**: Expand test coverage for game logic

#### Nice-to-Have
- **Translations**: Localize UI beyond Russian
- **Social features**: Leaderboards, replay sharing
- **Analytics**: Track player progression metrics
- **Mod support**: Plugin system for community content

### Code Review Standards

Reviewers check for:
- ✅ Correct game logic and no breaking changes
- ✅ TypeScript types are correct and complete
- ✅ No console errors or warnings
- ✅ Performance impact acceptable
- ✅ Tests pass and coverage maintained
- ✅ Documentation updated

---

## ❓ FAQ & Troubleshooting

### Gameplay Questions

**Q: What's the goal of the game?**
A: Navigate procedural mazes collecting stars, defeat enemies, and progress through difficulty tiers. Unlock achievements, cosmetics, and progress your hero through ranks.

**Q: How do roguelike perks work?**
A: During a run, randomly-offered perks provide passive bonuses (health %, damage %, etc.). Stacking compatible perks creates synergies for exponential power growth.

**Q: What's the difference between roles?**
A: Each role (Knight, Mage, Cyber-Ninja, Chef, Astronaut) has unique base stats and abilities. Choose based on playstyle: tanking, damage, healing, etc.

**Q: How does the synergy/glyph system work?**
A: Equip glyphs on your hero. Matching glyph combinations trigger synergies granting bonus multipliers to damage, defense, etc.

**Q: Can I save mid-run?**
A: Yes, the game auto-saves to browser localStorage after each level and encounter. Continue progress by refreshing or closing the browser.

### Technical Issues

**Q: "localhost:3000 refused connection"**
A: Ensure dev server is running:
```bash
bun run dev
```
Port 3000 is not blocked by firewall. Try alternative: `vite --port=3001`.

**Q: "npm: command not found"**
A: Use `bun` instead (included with project):
```bash
bun install
bun run dev
```

**Q: TypeScript compilation errors**
A: Run type checker and fix issues:
```bash
bun run lint
# Fix errors in reported files
```

**Q: Three.js rendering black/not loading**
A: Browser WebGL support issue. Try:
1. Update browser to latest version
2. Disable browser extensions
3. Test in private/incognito mode
4. Fall back to Chrome/Firefox

**Q: Save data disappeared**
A: LocalStorage cleared. Check:
1. Browser privacy settings (not blocking localStorage)
2. Incognito mode (data deleted after close)
3. Browser's "Clear browsing data" (didn't delete localStorage)

**Q: Performance stuttering during maze exploration**
A: Reduce load:
1. Close other browser tabs
2. Disable Chrome extensions
3. Lower difficulty tier (fewer enemies)
4. Enable hardware acceleration in browser settings

### Building & Deployment

**Q: How do I build for production?**
A: Run:
```bash
bun run build
# Creates optimized ./dist folder
```

**Q: How do I deploy to hosting (Vercel, Netlify, etc.)?**
A: 
1. Push code to GitHub
2. Connect repo to hosting platform
3. Set build command: `bun run build`
4. Set publish directory: `dist`
5. Deploy

**Q: Can I run this on Node.js backend?**
A: The game is frontend-only but integrates Google GenAI API. For backend:
```bash
npm install express
# See vite.config.ts for backend integration pattern
```

---

## 🗺️ Roadmap

### Phase 1: Core Mechanics (Current)
- ✅ Procedural maze generation
- ✅ 3D first-person exploration
- ✅ Turn-based combat system
- ✅ Hero avatar customization
- ✅ Save/load progression
- ✅ Achievement system

### Phase 2: Expanded Content (Upcoming)
- 🔄 Additional biomes (3-4 new themes)
- 🔄 New enemy types and boss encounters
- 🔄 Expanded skill tree system
- 🔄 Cooperative multiplayer (local)
- 🔄 Daily/weekly challenges

### Phase 3: Polish & Features
- 📋 Localization (English, Spanish, German, French)
- 📋 Mobile touch controls optimization
- 📋 Sound/music system expansion
- 📋 Customizable UI themes
- 📋 Accessibility features (colorblind modes, screen reader)

### Phase 4: Community & Extensions
- 🎯 Workshop/mod support
- 🎯 Player-created content sharing
- 🎯 Leaderboards and rankings
- 🎯 Streaming/replay features
- 🎯 Cross-platform sync

### Known Limitations

- **Single-player only** (currently)
- **Browser-based saves** (no cloud sync)
- **Russian UI text** (English localization in progress)
- **Desktop-focused** (mobile UI needs optimization)
- **Limited sound** (SFX only, no music)

---

## 🆘 Support & Community

### Getting Help

- **GitHub Issues**: Report bugs and request features
  - Use clear titles: `[BUG] Combat damage calculation incorrect`
  - Include: OS, browser, steps to reproduce
  
- **GitHub Discussions**: Ask questions and discuss
  - Game strategy and tactics
  - Feature ideas and suggestions
  - Technical questions about code

### Contributing to Docs

Found an error or want to improve documentation?

1. Create GitHub issue describing improvement
2. Submit pull request with updated files
3. Use clear, concise language
4. Include code examples where helpful

### License & Attribution

**GNU Affero General Public License v3 (AGPL-3.0)**

This project is free and open-source software. You may:
- ✅ Use, modify, distribute
- ✅ Create derivative works
- ⚠️ **Must** release source code if deployed as a service
- ⚠️ **Must** include license header in distributions

See [LICENSE](./LICENSE) file for complete terms.

**Attribution**: Developed by [svend4](https://github.com/svend4) with contributions from the open-source community.

### Contact & Links

- **GitHub**: https://github.com/svend4/gameco
- **Author**: Stefan Engel (stefan.engel.de@gmail.com)
- **Issues**: https://github.com/svend4/gameco/issues
- **Discussions**: https://github.com/svend4/gameco/discussions

---

## 📚 Additional Resources

### Learning Resources

- **Procedural Generation**: Check `generateMaze()` in `src/game/rules.ts`
- **React Patterns**: Study component structure in `src/components/`
- **Three.js**: Review `Maze3DViewport.tsx` for 3D rendering
- **Game Design**: See difficulty configs and balance systems in `rules.ts`

### External Documentation

- [React 19 Docs](https://react.dev)
- [Vite Guide](https://vitejs.dev/guide/)
- [Three.js Manual](https://threejs.org/manual/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Google GenAI SDK](https://github.com/google/generative-ai-js)

---

## 🎓 Summary

**Emoji Universe: Maze & RPG Studio** is a showcase of modern web game development combining:

- **Procedural generation** for infinite content variety
- **TypeScript + React** for type-safe, maintainable code
- **Three.js** for compelling 3D visuals
- **Game design depth** with multiple interconnected systems
- **Open-source collaboration** with AGPL licensing

Whether you're a player seeking challenging maze exploration, a developer learning game architecture, or a contributor adding features, there's room for everyone. Start by cloning the repo, running the dev server, and diving into the Emoji Universe!

---

**Last Updated**: December 2024  
**Repository**: https://github.com/svend4/gameco  
**License**: GNU Affero General Public License v3
