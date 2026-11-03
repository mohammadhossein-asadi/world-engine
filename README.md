# World Engine (جهان موتور)

<div align="center">

![World Engine Logo](public/logo.png)

**Procedural World Generation Engine for Games & Simulations**

[![Next.js](https://img.shields.io/badge/Next.js-16.3-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-Latest-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[🇬🇧 English](#-world-engine-جهان-موتور) • [🇮🇷 فارسی](README.fa.md) • [📖 Documentation](#-documentation) • [🚀 Quick Start](#-quick-start) • [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Overview

**World Engine** is a **procedural world generation engine** designed for **games, simulations, and interactive experiences**. It generates **infinite, deterministic worlds** with **terrain, biomes, rivers, cities, roads, dungeons, and lore** — all from a single seed. Built with **Next.js 16**, **React 19**, **Prisma**, and **TypeScript** — featuring a **visual editor**, **API access**, and **export formats** for game engines (Unity, Godot, Unreal, Bevy).

### 🎯 Why World Engine?

| Problem | World Engine Solution |
|---------|----------------------|
| Hand-crafting worlds is slow | **Procedural generation** — infinite worlds from seed |
| No persistent world state | **Database-backed** — Prisma + PostgreSQL, versioned |
| Hard to integrate with engines | **Multi-format export** — JSON, glTF, heightmaps, tilesets |
| No visual editing | **Web-based editor** — real-time preview, layer toggles |
| No Persian game dev tools | **Persian-first** — RTL editor, Persian lore, RTL UI |

---

## ✨ Features

### 🌍 **Procedural Generation Pipeline**
| Stage | Algorithm | Output |
|-------|-----------|--------|
| **Base Noise** | Simplex/Perlin/OpenSimplex2S | Heightmap (float32) |
| **Tectonics** | Plate simulation, fault lines | Continents, mountains, trenches |
| **Erosion** | Hydraulic / Thermal / Wind | Realistic valleys, deltas, alluvial fans |
| **Biomes** | Whittaker / Holdridge + custom | Temperature, precipitation, vegetation |
| **Hydrology** | Flow accumulation, watershed | Rivers, lakes, wetlands, aquifers |
| **Climate** | Köppen-Geiger + microclimate | Temperature, precipitation, seasons |
| **Settlements** | Poisson disc, central place theory | Cities, towns, villages, outposts |
| **Roads** | Minimum spanning tree, A* | Highways, roads, paths, bridges |
| **POIs** | Poisson disc + biome rules | Dungeons, ruins, resources, landmarks |
| **Lore** | Markov chains + templates | Names, histories, factions, legends |

### 🎮 **Visual Editor (Web-Based)**
- **Real-time preview** — 2D map + 3D globe (Three.js/Cesium)
- **Layer toggles** — Height, biome, temperature, precipitation, population
- **Brush tools** — Raise/lower, paint biome, place city, carve river
- **Seed explorer** — Browse seed space, bookmark favorites
- **Parameter sliders** — All generation parameters exposed
- **Undo/Redo** — Full history, branch exploration
- **Export panel** — One-click to all formats

### 📦 **Export Formats**
| Format | Use Case |
|--------|----------|
| **JSON** | Custom engine integration, metadata |
| **Heightmap** | PNG/EXR (16/32-bit), raw float32 |
| **Normal Map** | Tangent space normals for shading |
| **Splat Map** | Biome/texture weights (RGBA channels) |
| **glTF/GLB** | 3D terrain mesh + materials (Draco) |
| **Tile Set** | XYZ/WMTS tiles for web maps |
| **Unity** | TerrainData + splatmap + trees |
| **Godot** | HeightMapShape3D + MultiMesh |
| **Unreal** | Landscape + LandscapeLayerInfo |
| **Bevy** | Terrain mesh + bevy_ecs resources |

### 🔧 **API & Integration**
```typescript
// TypeScript SDK
import { WorldEngine } from 'world-engine';

const world = new WorldEngine({ seed: 42, size: 4096 });
const heightmap = await world.generateHeightmap();
const biomes = await world.generateBiomes();
const rivers = await world.generateRivers();

exportToUnity(world, './Assets/World');
exportToGodot(world, './world.tres');
```

### 🗄️ **Persistence & Versioning**
- **Prisma + PostgreSQL** — All generated data stored
- **Seed versioning** — Git-like history for worlds
- **Branching** — Fork worlds, merge changes
- **Collaboration** — Multi-user editing, conflict resolution
- **Templates** — Save parameter sets as reusable templates

### 🌍 **Persian Support**
| Feature | Implementation |
|---------|----------------|
| **RTL Editor** | Tailwind RTL for all panels |
| **Persian Names** | Generated city/region names in Persian |
| **Persian Lore** | Markov chains trained on Persian literature |
| **Jalali Calendar** | In-world calendar system |
| **Persian Numerals** | ۱۲۳ in UI, export metadata |
| **RTL Export** | JSON with RTL string markers |

---

## 🏗️ Architecture

### Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | Next.js 16 (App Router) |
| **Runtime** | React 19 |
| **Language** | TypeScript 5 (Strict) |
| **Styling** | Tailwind CSS v4 |
| **Database** | PostgreSQL + Prisma ORM |
| **Generation** | Web Workers + WASM (noise, erosion) |
| **3D Preview** | React Three Fiber + Three.js |
| **Export** | Custom serializers per format |
| **Deployment** | Vercel + PostgreSQL + WASM CDN |

### Project Structure

```
world-engine/
├── packages/
│   ├── core/                   # Generation algorithms (WASM)
│   │   ├── src/
│   │   │   ├── noise/          # Simplex, Perlin, OpenSimplex
│   │   │   ├── tectonics/      # Plate simulation
│   │   │   ├── erosion/        # Hydraulic, thermal
│   │   │   ├── biomes/         # Classification
│   │   │   ├── hydrology/      # Rivers, lakes
│   │   │   ├── settlements/    # Cities, roads
│   │   │   ├── lore/           # Name/history generation
│   │   │   └── export/         # Format serializers
│   │   └── package.json
│   ├── editor/                 # Web editor (Next.js)
│   │   ├── app/
│   │   ├── components/
│   │   │   ├── MapView.tsx
│   │   │   ├── GlobeView.tsx
│   │   │   ├── LayerPanel.tsx
│   │   │   ├── ParameterPanel.tsx
│   │   │   └── ExportPanel.tsx
│   │   └── hooks/
│   ├── sdk/                    # TypeScript SDK
│   │   ├── src/
│   │   │   ├── WorldEngine.ts
│   │   │   ├── generators/
│   │   │   └── exporters/
│   │   └── package.json
│   └── cli/                    # CLI tool
│       ├── src/
│       └── package.json
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── turbo.json
├── package.json
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 20+
- **PostgreSQL** 15+
- **Rust** (for WASM compilation, optional)

### Installation

```bash
git clone https://github.com/mohammadhossein-asadi/world-engine.git
cd world-engine
npm install

# Build WASM modules (requires Rust)
npm run build:wasm

# Start editor
npm run dev
```

### Basic Usage (SDK)

```bash
npm install world-engine-sdk

# TypeScript
import { WorldEngine } from 'world-engine-sdk';

const world = new WorldEngine({ 
  seed: 12345, 
  size: 2048,
  config: { seaLevel: 0.4, mountainHeight: 0.8 }
});

const heightmap = await world.generateHeightmap();
const biomeMap = await world.generateBiomes();

// Export for Unity
await world.exportToUnity('./Assets/World');
```

### CLI Usage

```bash
# Install CLI
npm install -g world-engine-cli

# Generate world
worldgen generate --seed 42 --size 4096 --output ./world

# Export formats
worldgen export ./world --format unity,godot,json,heightmap

# Interactive seed explorer
worldgen explore
```

---

## 🛠️ Development

```bash
# Install dependencies
npm install

# Build WASM (requires Rust toolchain)
npm run build:wasm

# Start editor
npm run dev

# Run tests
npm test

# Lint
npm run lint
```

### WASM Development

```bash
cd packages/core
# Install wasm-pack
cargo install wasm-pack

# Build
wasm-pack build --target web --out-dir ../../public/wasm
```

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | Generation pipeline, data flow |
| [Algorithms](docs/ALGORITHMS.md) | Noise, erosion, tectonics details |
| [Editor](docs/EDITOR.md) | Web editor usage |
| [SDK](docs/SDK.md) | TypeScript SDK API |
| [Export Formats](docs/EXPORTS.md) | Unity, Godot, Unreal, Bevy |
| [WASM](docs/WASM.md) | Rust → WASM compilation |
| [Persian](docs/PERSIAN.md) | RTL, names, lore |

---

## 🚀 Deployment

### Editor (Vercel)

```bash
vercel --prod
# Add DATABASE_URL
# Configure WASM static files
```

### SDK (npm)

```bash
cd packages/sdk
npm publish
```

### CLI (npm)

```bash
cd packages/cli
npm publish
```

---

## 🔒 Security

- **No user code execution** — Generation is deterministic, sandboxed
- **WASM sandbox** — Memory-safe, no host access
- **Database** — Prisma prevents SQL injection
- **Rate limiting** — On API endpoints

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

### Algorithm Contributions

1. Implement in `packages/core/src/`
2. Add tests in `packages/core/tests/`
3. Benchmark against reference
4. Document in `docs/ALGORITHMS.md`
5. Export via SDK

---

## 📋 Roadmap

- [x] Core noise (Simplex, Perlin, OpenSimplex)
- [x] Tectonic plate simulation
- [x] Hydraulic erosion
- [x] Biome classification
- [x] River generation
- [x] Settlement placement
- [x] Road networks
- [x] JSON/heightmap export
- [ ] Unity/Godot/Unreal export
- [ ] Web editor with brush tools
- [ ] Persian name/lore generation
- [ ] Multiplayer world sharing
- [ ] Real-time collaborative editing
- [ ] AI-assisted world design

---

## 📄 License

**MIT License** — See [LICENSE](LICENSE)

---

## 🙏 Acknowledgments

- **Amit Patel (Red Blob Games)** — Procedural generation articles
- **Sebastian Lague** — Procedural generation tutorials
- **Inigo Quilez** — Noise functions
- **Joris van der Hoeven** — Fast noise algorithms
- **Vazirmatn Font** — Persian typography

---

## 📞 Support & Community

- **Issues**: [GitHub Issues](https://github.com/mohammadhossein-asadi/world-engine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/mohammadhossein-asadi/world-engine/discussions)

---

<div align="center">

**Built with ❤️ for world-builders who dream in algorithms**

```bash
$ worldgen generate --seed 42 --size 8192
Generating heightmap... ████████████ 100%
Simulating tectonics... ████████████ 100%
Eroding terrain... ████████████ 100%
Classifying biomes... ████████████ 100%
Carving rivers... ████████████ 100%
Placing settlements... ████████████ 100%
Generating lore... ████████████ 100%
✅ World generated in 2.3s
$ worldgen export --format unity,godot,json
```

[🇬🇧 English](README.md) • [🇮🇷 فارسی](README.fa.md) • [⭐ Star us on GitHub](https://github.com/mohammadhossein-asadi/world-engine)

</div>