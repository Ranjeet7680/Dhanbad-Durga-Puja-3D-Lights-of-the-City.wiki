# ⚙️ Technical Architecture & Engine
### Dhanbad Durga Puja 3D: Lights of the City

The simulator implements a high-performance, modular engine architecture running on top of **Three.js (WebGL)** with **Unreal Engine 5 aesthetic post-processing**, procedural asset generation, and client-side runtime services.

---

## 🏗️ Technical Architecture Diagram

```mermaid
flowchart TD
    subgraph UI_Layer["UI & Presentation Layer"]
        HUD["HUD Director (Minimap, Chapter, Stats)"]
        DIALOGUE["DialogueBox (Typewriter, Choice Trees)"]
        PASSPORT["PassportModal (5 District Stamps, Memories)"]
        PHOTO["PhotoMode (Rule-of-Thirds, Shutter Flash)"]
    end

    subgraph Core_Services["Core Gameplay & Audio Services"]
        QUEST["QuestManager (The Five Lights Story Graph)"]
        VOICE["HindiVoiceDirector (Web Speech API hi-IN)"]
        AUDIO["AudioDirector (Procedural Dhak & Kanshi Synth)"]
        CLOCK["FestivalClock (16:30 - 23:00 Lighting Timeline)"]
        SAVE["SaveManager (LocalStorage Checksums)"]
        INPUT["InputManager (WASD, Dual Touch, Pointer Drag)"]
    end

    subgraph Simulation_World["World & Simulation Runtime"]
        ENGINE["Three.js WebGL Engine (ACES Tonemapping)"]
        BLOOM["UnrealBloomPass (Strength 0.72, Radius 0.40, Thresh 0.86)"]
        CROWD["CrowdDirector (3-Tier Avoidance & Density)"]
        RIDES["RideSystem (Giant Wheel, Carousel State Machines)"]
        MINI["MiniGameEngine (Dhak Rhythm, Ring Toss, Pushpanjali)"]
    end

    UI_Layer --> Core_Services
    Core_Services --> Simulation_World
```

---

## 🖥️ Rendering Pipeline & Post-Processing

The rendering engine ([Engine.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/core/Engine.js)) is optimized for maximum aesthetic fidelity while maintaining a solid 60 FPS across both desktop and mobile hardware:

### 1. Color Management & Tone Mapping
* **Tone Mapping:** `THREE.ACESFilmicToneMapping` (matches Unreal Engine 5 filmic response curves).
* **Exposure:** Calibrated to `1.05` to preserve rich shadow detail in twilight while avoiding specular burnout.
* **Shadow System:** `THREE.PCFShadowMap` with a 2048×2048 directional cascade map, bias `-0.0005`, and soft shadow contact hardening.
* **Atmospheric Fog:** `THREE.FogExp2` dynamically shifting from twilight amber (`#3B251D`) to midnight navy (`#0A101E`) at density `0.0075`.

### 2. Unreal Engine 5 Style Bloom Pass
Implemented via `UnrealBloomPass` with calibrated thresholds to ensure only actual lights, neon, and flames bloom, without washing out geometric textures:
* **Strength:** `0.72` (carefully tuned to prevent blinding glare).
* **Radius:** `0.40` (soft, natural atmospheric light bleed).
* **Threshold:** `0.86` (selective emissive activation).

---

## 🪔 The Festival Pulse (Dynamic Lighting Timeline)

Managed by [FestivalClock.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/core/FestivalClock.js), time progresses smoothly from dusk to late night along four distinct environmental phases:

```mermaid
timeline
    title The Festival Pulse Lighting Curve
    16:30 - 17:30 : Dusk Preparation : Warm Amber Sunlight (0xFFA726) • Long Cast Shadows • Gentle Crowd
    17:30 - 19:00 : Blue Hour Reveal : Deep Indigo Sky (0x151C30) • First Fairy Light Activation • Chasing LED matrix
    19:00 - 21:30 : Peak Spectacle : High-Contrast Night • Maximum Emissive Glow • Dense Festival Crowd & Dhak Reverberation
    21:30 - 23:00 : Night Panorama : Midnight Horizon (0x0A101E) • Cool Moon Directional Light • Volumetric Searchlights
```

### Mathematical Lighting Transition Formula:
$$\text{nightFactor} = \max\left(0, \min\left(1, \frac{t - 17.0}{2.5}\right)\right)$$

* When $\text{nightFactor} \to 1$:
  - Directional Sun smoothly fades and shifts to cool lunar light (`#8BA6E8` at intensity `0.55`).
  - Emissive fairy light materials scale: $I_{\text{emissive}} = 0.45 + \text{nightFactor} \times 0.65$.
  - Street light intensity scales: $I_{\text{point}} = I_{\text{base}} \times (0.75 + \text{nightFactor} \times 0.35)$.

---

## 👥 3-Tier Crowd Simulation

The festival crowd ([CrowdDirector.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/world/CrowdDirector.js)) maintains authentic bustling festival density without dropping frame rates:

1. **Tier 1 (Hero NPCs):** 5 authored story characters (Aheli, Madan da, Imran, Rupa, Dida) with idle animations, look-at player head tracking, and interaction volumes.
2. **Tier 2 (Nearby Crowd):** 40 to 80 animated agents with RVO (Reciprocal Velocity Obstacle) local avoidance, distinct kurta/saree palettes, and wandering waypoints.
3. **Tier 3 (Far Spectators):** 100 to 250 instanced mesh agents positioned around stalls and pandal perimeters with low-cost cyclic swaying.

---

## 💾 Save System & State Machine

Persistence is handled by [SaveManager.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/core/SaveManager.js) using versioned LocalStorage keys:
* **Tokens Balance:** Earned from exploration and mini-games.
* **Pandal Passport Stamps:** Boolean registry for 5 districts (`hub`, `housing_pandal`, `mega_mela`, `artisan_lane`, `heritage_lane`).
* **The Five Lights:** Progression state for `welcome`, `craft`, `courage`, `community`, and `home`.
* **Memory Cards:** Array of captured photos with timestamps and district metadata.
