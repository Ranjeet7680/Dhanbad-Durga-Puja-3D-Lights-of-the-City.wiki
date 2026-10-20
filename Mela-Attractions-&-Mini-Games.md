# 🎡 Mela Attractions & Mini-Games
### Dhanbad Durga Puja 3D: Lights of the City

The Mega Mela fairground and sanctum courtyards feature fully interactive cultural mini-games and ride simulations built to mirror real Indian fairgrounds.

---

## 🎡 24-Meter Giant Wheel (Jhula)

Managed by [RideSystem.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/gameplay/RideSystem.js), the Giant Wheel is an authentic mechanical simulation of the towering iron ferris wheels seen at Dhanbad Durga Puja melas:

```mermaid
stateDiagram-v2
    [*] --> Idle: Player Approaching
    Idle --> Boarding: Press [E] / Tap Interact at Imran's Station
    Boarding --> Ascending: Player Seated in Gondola #1
    Ascending --> PanoramicOrbit: Reaching 24m Peak Altitude
    PanoramicOrbit --> Descending: 360° Aerial City View
    Descending --> Disembarking: Gondola Levels at Platform
    Disembarking --> Idle: +200 Tokens Awarded
```

### Engineering & Visual Details:
* **Tower Height:** 24.0 meters above the fairground ground plane.
* **Passenger Gondolas:** 12 self-leveling wooden-cage gondolas counter-rotated via inverse trigonometric Euler transforms:
  $$\theta_{\text{gondola}} = -\theta_{\text{wheel}}$$
  Ensuring passengers remain upright at all times throughout the rotation.
* **Neon Rim Lighting:** 48 dynamic point-light nodes cycling through magenta, cyan, and gold along the dual perimeter steel rings.
* **Cinematic Orbit Camera:** While riding, the camera smoothly pulls back to a wide 35-meter cinematic angle, providing a breathtaking view of the illuminated city, pandal spires, and sky searchlights.

---

## 🎠 Fairground Carousel

* **Structure:** 10-meter diameter rotating wooden canopy adorned with festive marigold borders and 24 perimeter warm Edison bulbs.
* **Animated Mounts:** 8 stylized wooden horses bobbing vertically on brass poles along a sinusoidal vertical offset:
  $$y(t) = y_0 + \sin(2.5t + \phi_i) \times 0.28\text{m}$$
* **Interaction:** Players can step onto the rotating deck to enjoy the lively carnival atmosphere.

---

## 🥁 Dhak Rhythm Challenge

Located on the elevated wooden stage in the Mega Mela `(61, 0, -1)`:
* **Core Mechanic:** A rhythm timing challenge where traditional Dhak drum patterns scroll horizontally across the screen.
* **Controls:** Players hit keys or tap buttons on beat:
  - **Left Strike `[A]`:** Bass *Dha* beat.
  - **Right Strike `[D]`:** Rim *Tak* beat.
  - **Bell Strike `[Space]`:** Brass *Kanshi* chime.
* **Scoring:** Precision timing yields *"Perfect (उत्कृष्ट)"*, *"Good (अच्छा)"*, or *"Miss"*. Achieving an 8x combo unlocks the **Master Drummer of Dhanbad** badge and bonus tokens.

---

## 🎯 Fairground Ring Toss

Located at the game stall booth in the Mega Mela `(61, 0, 11)`:
* **Core Mechanic:** Physics-based toss where players aim and toss bamboo rings at prize pedestals holding decorative miniature Durga idols, Brass Diyas, and Bengal tiger toys.
* **Trajectory Control:** Drag to aim direction and hold to build throw velocity power.
* **Rewards:** Successfully ringing a pedestal awards the item as a collectible souvenir in the player's Pandal Passport.

---

## 🌺 Sacred Pushpanjali Sanctum Ritual

Located inside the Housing Colony Pandal sanctum `(0, 0, -71)`:
* **Cultural Context:** Pushpanjali is the sacred offering of flowers accompanied by Sanskrit mantras during Ashtami and Navami morning rituals.
* **Interaction:**
  1. The player approaches the elevated floral altar dais.
  2. Offers fresh golden lotus flowers (*Padma*) into the holy brass thali.
  3. Rings the sanctum bell, triggering reverberant brass chimes and ascending dhoonuchi incense smoke particles.
  4. The inner sanctum glows with warm divine illumination as blessings are bestowed.
