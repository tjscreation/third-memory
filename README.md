# 📜 Third Memory (v1.0.0-beta.1) — The Living Keepsake & Memory Chronicle
> **"Every first step is a victory. The small moments you forget are the ones that quietly shaped who you are."**

Third Memory is a private, 100% offline personal chronicle and interactive memory journal. It transforms personal journaling into a living heirloom: organic day-branching timetables, 3D celestial constellation memory orbits, heroic life journeys, Time Vault capsules, and an interactive 3D Life DNA genome—built with **zero AI reliance**, **zero cloud tracking**, and **100% local persistence**.

> **Beta Notice:** Third Memory is currently in public beta. Because all data lives strictly on your device with zero cloud sync, please export regular `.thirdmemory` backups (Protected AES-256-GCM or Quick Backup) to keep your important memories safe.

---

## 🌟 Key Pillars & Philosophy

- **100% Private & Offline**: Zero servers, zero telemetry, zero cloud accounts. All entries, reflections, and Time Vault keepsakes are stored solely on your local device.
- **Organic Day-Branching Timetable**: Multiple moments on the same day fan out into morning, afternoon, and night leaves rather than flat calendar lists.
- **3D Celestial Memory Nexus & Custom Constellations**: Interactive orbital constellation graphs, custom saved graphs, and an organic vertical Life Tree.
- **Interactive 3D Life DNA**: Real-time canvas double-helix genome calculated from your own milestone attributes (*Builder, Creator, Explorer, Tribe, Vitality, Wisdom, Vocation*).
- **Portable AES-256-GCM Backups & Storybook Exports**: Password or 12-word BIP-39 encrypted `.thirdmemory` archives, printable `.docx` / `.doc` memoirs, and custom keepsake PDF certificates.
- **Native Cross-Platform**: Runs as a **Windows Desktop App** (NSIS installer & Portable EXE) and **Android Mobile App** (Capacitor APK).

---

## 🛠️ Technology Stack

| Layer | Technologies | Purpose in Third Memory |
| :--- | :--- | :--- |
| **Core UI Framework** | **React 18**, **TypeScript 5** | Type safety, modular component architecture, and local state management |
| **Build & Tooling** | **Vite 6** | Fast HMR, ES modules, and Rollup production bundling |
| **Styling & Design System** | **Tailwind CSS 3**, **PostCSS**, **Autoprefixer** | Custom heirloom typography, ambient theme engine, and responsive safe-area layout |
| **Desktop Runtime** | **Electron 45.5.0**, **electron-builder 25.1.8** | Native Windows desktop window, safeStorage encryption, and portable/installer packaging |
| **Mobile Runtime** | **Capacitor 8**, **Android SDK / Gradle** | Native Android Keystore encryption, SAF backups, local notifications, and APK distribution |
| **Documents & Keepsakes** | **docx**, **jspdf**, **HTML5 Canvas** | Printable Word memoirs, custom keepsake PDFs, and 3D/4K canvas artwork |
| **Icons & Date Engine** | **Lucide React**, **date-fns**, **canvas-confetti** | Minimalist iconography, chronological formatting, and ceremonial unboxing effects |

---

## 🚀 Architectural Overview & Features

```
lifeline-app/
├── android/                   # Capacitor native Android project & Gradle build
├── build/                     # App icon assets (icon.ico)
├── public/                    # PWA manifests, icons, service worker, and background textures
├── src/
│   ├── assets/                # Local illustration assets
│   ├── components/            # UI Modals, Shell, Navigation, and Core Views
│   │   ├── Studio/            # Chronicle Studio (3D Life DNA, Then vs Now, Fading Inks, Life Book)
│   │   ├── Views/             # Main Views (Timetable, Memory Nexus, Journeys, Stats)
│   │   ├── InteractiveTutorialModal.tsx  # In-situ spotlight quest guide
│   │   ├── MobileBottomNav.tsx           # Native touch-friendly bottom navigation bar
│   │   ├── Navbar.tsx                    # Safe-area responsive navigation & command bar
│   │   ├── TimelineGraphView.tsx         # Memory Nexus 3D canvas constellation engine
│   │   └── WelcomeOnboardingScreen.tsx   # First-launch onboarding & profile setup
│   ├── context/               # Global Timeline Context & State Engine
│   ├── styles/                # Tailwind & custom heirloom typography styles
│   ├── types/                 # TypeScript interfaces for Milestones, Journeys, and DNA
│   └── utils/                 # Storage engine, date formatters, and export generators
├── capacitor.config.json      # Capacitor native runtime configuration
├── electron-main.cjs          # Electron desktop main process entry
└── vite.config.ts             # Vite bundler configuration
```

### 1. 📅 Living Life Time Table (`src/components/Views/TimetableView.tsx`)
- Shared-day branching tree structure that clusters morning, afternoon, and evening milestones.
- Starred memory pinning, significance badges (*"First Time Ever"*, *"Major Breakthrough"*), and emotional mood chips.
- Integrated bottom filter bar with instant tag, mood, and date range query matching.

### 2. 🌌 Memory Nexus & Celestial Constellations (`src/components/Views/TimelineView.tsx`)
- **Dual Perspectives**: Seamlessly toggle between the **3D Orbit Constellation** and the botanical **Life Tree**.
- Multi-touch pinch-to-zoom, orbital clustering modes, and real-time celestial node filters.

### 3. 🧬 Interactive 3D Life DNA (`src/components/Studio/LifeDNAView.tsx`)
- Drag-to-rotate in 3D perspective space with variable speed toggles (`0.5x`, `1x`, `2x`).
- Interactive strand inspection: highlights specific base pairs across 7 human traits without external AI.
- Multi-tab identity blueprint: *Interactive Genome*, *Strand Blueprint*, and *Era Comparison*.

### 4. 🧭 Heroic Life Journeys (`src/components/Views/JourneysView.tsx`)
- Connect isolated moments into ongoing quests (e.g., *"Founding My Studio"*, *"Marathon Training"*).
- Stepping-stone roadmaps with status tracking (`Active`, `Completed`, `Paused`).

### 5. 🎯 In-Situ Game-Style Guided Spotlight (`src/components/InteractiveTutorialModal.tsx`)
- Screen-dimming SVG cutout spotlights with animated gold radar halos (`animate-ping`).
- Directional bouncing arrows pointing directly at active buttons.
- End-of-guide choice: *Clear Demo Data & Start Blank* vs *Keep Sample Data to Explore*.

### 6. 🪞 Chronicle Studio (`src/components/Studio/`)
- **Then vs Now**: Compare two distinct life eras side-by-side to recognize quiet personal growth.
- **Fading Inks**: Resurface forgotten emotional memories based on psychological recall logic.
- **The Life Book**: Compile memories into printable chapter books.
- **Time Capsule Vault**: Seal letters to your future self with ceremonial wax-melting animations.

---

## ⚡ Quickstart & Local Development

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher

### 1. Clone & Install
```bash
git clone https://github.com/thejassudhir/life-line.git
cd life-line
npm install
```

### 2. Run Local Development Server
```bash
npm run dev
```
Open your browser at `http://localhost:5173`.

### 3. Run TypeScript Type Check
```bash
npx tsc --noEmit
```

### 4. Build Production Web Bundle
```bash
npm run build
```
Compiled production files are output to `dist/`.

---

## 🖥️ Building Desktop App (Windows)

LifeLine uses **Electron** with **electron-builder** to package native Windows binaries:

```bash
# Run desktop app in development
npm run electron:dev

# Build Windows NSIS Installer & Portable Executable
npm run electron:build
```
Outputs in `release/`:
- `LifeLine Setup 1.0.0.exe` (Full NSIS Windows Installer)
- `LifeLine-v1.0.0-Windows-Portable.exe` (Standalone Portable Executable, zero install needed)

---

## 📱 Building Mobile App (Android)

LifeLine uses **Capacitor** to compile native Android applications:

```bash
# 1. Compile web assets
npm run build

# 2. Sync web build into Android project
npx cap sync android

# 3. Open project in Android Studio (optional)
npx cap open android

# 4. Build debug APK directly via Gradle
cd android
./gradlew assembleDebug
```
The output APK is generated at:
`android/app/build/outputs/apk/debug/app-debug.apk`

---

## 🎨 Theme Palette System
LifeLine includes 10 custom ambient themes designed for focus and calm:
- **Light Modes**: *Warm Parchment*, *Florentine Gold*, *Rose Quartz*, *Peony Bloom*, *Kyoto Bamboo*
- **Dark Modes**: *Imperial Onyx*, *Nordic Aurora*, *Crimson Void*, *Midnight Library*, *Starlit Study*

---

## 🔒 Privacy & Local Security
- **No Telemetry**: No third-party analytics (no Google Analytics, no Mixpanel, no Sentry).
- **Offline First**: All data is stored in browser `localStorage` and indexed offline caches.
- **Backup & Portability**: 1-click JSON backup export/import in the user profile menu.

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
