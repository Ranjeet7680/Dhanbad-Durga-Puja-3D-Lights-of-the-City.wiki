# 🪔 Dhanbad Durga Puja 3D: Lights of the City
### Master Wiki Documentation • धनबाद दुर्गा पूजा 3D: शहर की रोशनियाँ

[![Live on Vercel](https://img.shields.io/badge/Vercel-Live%20Production%20Deployment-black?style=for-the-badge&logo=vercel&logoColor=white)](https://busy-franklin-delta.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ranjeet7680/Dhanbad-Durga-Puja-3D-Lights-of-the-City)
[![Runtime](https://img.shields.io/badge/Runtime-Three.js%20%2F%20WebGL-049EF4?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![Hindi Voice Engine](https://img.shields.io/badge/Voice%20Engine-Hindi%20(hi--IN)-E64A19?style=for-the-badge&logo=google-translate&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
[![Audio Synthesis](https://img.shields.io/badge/Audio-Procedural%20Dhak%20Synth-FFB300?style=for-the-badge&logo=soundcharts&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

---

### 🌐 **[👉 CLICK HERE TO PLAY LIVE ON VERCEL 👈](https://busy-franklin-delta.vercel.app)**
* **Live Production URL:** `https://busy-franklin-delta.vercel.app`
* **GitHub Repository:** `https://github.com/Ranjeet7680/Dhanbad-Durga-Puja-3D-Lights-of-the-City.git`

---

## 📖 Executive Summary & Core Concept

**Dhanbad Durga Puja 3D: Lights of the City** is an exploration-first 3D festival simulator set in **Dhanbad, Jharkhand** during the vibrant celebrations of Durga Puja. Built from the ground up based on the official design blueprints:
1. *Dhanbad Durga Puja 3D World Map & Mela Design (7 Pages)*
2. *Dhanbad Durga Puja 3D Game Architecture Specification (18 Pages)*

The project recreates the authentic magic of walking through illuminated Indian city streets from **warm dusk (16:30)** through **blue hour (17:30)** to the **peak midnight spectacle (19:30 – 23:00)**. Players wander through illuminated pandals, hear authentic Dhak rhythms synthesized procedurally in real-time, experience live character dialogues voiced aloud in Hindi (`hi-IN`), ride a 24-meter Giant Wheel (Jhula), and restore the symbolic **Five Lights of Dhanbad**.

```mermaid
flowchart TD
    A["🌆 3D Dhanbad World<br/>5 Connected Districts"] --> B["🪔 The Festival Pulse<br/>16:30 Dusk to 23:00 Night Curve"]
    A --> C["🗣️ Hindi Voice Narration<br/>Web Speech API (hi-IN)"]
    A --> D["🥁 Procedural Dhak Synth<br/>Web Audio API 45Hz Bass & Kanshi"]
    A --> E["🎡 Mela Amusements<br/>24m Giant Wheel • Carousel • Ring Toss"]
    A --> F["📜 The Five Lights Questline<br/>Pandal Passport • Memory Lens"]
```

---

## 🗺️ World Topology Overview

The world is structured around a compact, walkable **hub-and-spoke layout**, keeping walking transit between any two major attractions under **3 to 5 minutes**:

```mermaid
flowchart TD
    subgraph North_Sanctum["North (Art & Tradition)"]
        JHARUDIH["🎨 Jharudih Craft Lane<br/>Artisan Courtyard • Madan da's Guild"]
        TUNNEL["✨ Illuminated Light Tunnel<br/>Chandannagar Arch Pavilion"]
        HOUSING["🪔 Housing Colony Pandal<br/>28m Bengali Chala • Sanctum Dais"]
    end

    subgraph Central_Axis["Central Axis"]
        HUB["🌟 CENTRAL FESTIVAL HUB<br/>Welcome Toran • Info Kiosk • Aheli"]
    end

    subgraph South_Market["South & East (Market, Plaza & Fairground)"]
        MELA["🎡 Mega Mela & Fairground<br/>24m Giant Wheel • Carousel • Imran"]
        PURANA["🏮 Purana Bazar & Hirapur<br/>Food Lane • Heritage Walk • Dida"]
    end

    HUB -->|North Road| TUNNEL
    TUNNEL -->|Sanctum Approach| HOUSING
    HUB -->|East Road| MELA
    HUB -->|West Road| JHARUDIH
    HUB -->|South Road| PURANA
```

---

## 📚 Complete Wiki Documentation Index

Explore the dedicated documentation sections:

1. **[World Topology & Districts](World-Topology-&-Districts)**: Spatial blueprints, district coordinates, lighting zones, and Dhanbad landmark adaptations.
2. **[Technical Architecture & Engine](Technical-Architecture-&-Engine)**: Three.js WebGL renderer, ACES Filmic Tone Mapping, calibrated Unreal Bloom, dynamic sky atmosphere, and 3-tier crowd simulation.
3. **[Hindi Voice & Audio Director](Hindi-Voice-&-Audio-Director)**: Web Speech API speech synthesis profiles for all characters, procedural Web Audio API Dhak drum physics, and 3D proximity sound attenuation.
4. **[The Five Lights Questline](The-Five-Lights-Questline)**: 5-chapter narrative story graph, character profiles, dialogue trees, Pandal Passport stamps, and token rewards.
5. **[Mela Attractions & Mini-Games](Mela-Attractions-&-Mini-Games)**: 24m Giant Wheel (Jhula), Carousel, Dhak Rhythm Challenge, Fairground Ring Toss, and the Sacred Pushpanjali Sanctum Ritual.
6. **[Mobile Controls & Touch Guide](Mobile-Controls-&-Touch-Guide)**: Dual-touch mobile scheme (virtual joystick + touch camera drag), dynamic primary action button, responsive HUD scaling, and accessibility features.
7. **[Deployment & Development Guide](Deployment-&-Development)**: Pre-configured Vercel deployment, SPA routing rewrites, cache control, Vite local development, and build optimization.

---

## 🕊️ Cultural Respect & Devotional Integrity

* **Inner Sanctum Reverence:** The *Pratima* tableau and inner temple sanctum are treated with deep cultural respect as sacred focal points. There is zero combat, vandalism, or disrespectful behavior anywhere in the experience.
* **Offline-First & Privacy Preserving:** The entire game runs client-side in the browser. Zero GPS tracking, zero microphone recordings, and zero personal data collection.
