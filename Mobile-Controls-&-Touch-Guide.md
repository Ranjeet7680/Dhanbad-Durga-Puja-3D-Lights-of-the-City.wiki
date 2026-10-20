# 📱 Mobile Controls & Touch Guide
### Dhanbad Durga Puja 3D: Lights of the City

The simulator features a tailored **dual-touch mobile layout** designed specifically for smartphones and tablets (iOS Safari, Android Chrome, and WebGL-capable mobile browsers).

---

## 🎮 Mobile Touch Layout Blueprint

```
+-------------------------------------------------------------+
| [🪔 Dhanbad 3D] [📍 District]   [🎯 Objective]   [18:30] [🌐][🗣️][📖][📸][🔊][⚙️] |
| (Minimap 90px)                                              |
|                                                             |
|                                                             |
|                    (3D World Viewport)                      |
|                                                             |
|                                                             |
|                                                             |
|   (Virtual Joystick)                         [🪔 INTERACT]   |
|   [ 🕹️ Analog Pad ]                          [🏃 Sprint] [⏫ Jump] |
+-------------------------------------------------------------+
```

---

## 🕹️ Touch Control Systems

### 1. Virtual Analog Joystick (Left Thumb)
* **Location:** Lower-left corner (`bottom: 24px, left: 24px`).
* **Ergonomics:** 124px semi-transparent radial base with a 50px gold-gradient thumb knob.
* **Analog Precision:** Supports full 360-degree analog vector input normalized to $[-1.0, 1.0]$. The avatar smoothly blends between walking and running based on thumb displacement.

### 2. Touch Camera Orbit Drag (Right Thumb)
* **Mechanic:** Swiping or dragging anywhere across the screen (outside interactive UI buttons) rotates the camera view:
  - **Horizontal Drag:** Smooth camera yaw rotation ($\Delta X \times 0.007$).
  - **Vertical Drag:** Clamped camera pitch angle ($\Delta Y \times 0.007$, clamped between $-0.2$ and $+1.2$ radians).
* **Multi-Touch Support:** The input system tracks individual touch identifiers (`touch.identifier`), allowing seamless simultaneous walking with the left thumb while panning the camera with the right thumb.

### 3. Dynamic Saffron Action Button (`🪔 बातचीत / [E]`)
* **Location:** Lower-right corner (`bottom: 24px, right: 24px`).
* **Design:** 76px diameter golden saffron lotus button with high-contrast text and icon.
* **Proximity Glow:** When the player enters the interaction radius of an NPC, fairground ride, or stall, the button pulses with an animated cyan glow and displays the action name (*"बातचीत"*, *"झूला"*, *"ढाक"*, *"पुष्पांजलि"*).

### 4. Sprint & Jump Sub-Row
* **Sprint Toggle (`🏃`):** Tapping activates sprint mode, providing a 1.7x locomotion speed boost across the expansive fairground.
* **Jump (`⏫`):** Triggers vertical hop physics for clearing curbs and steps.

---

## 📐 Responsive Mobile Layout Breakpoints

On screens with widths under **900px** or devices with coarse pointer input:
1. **Keyboard Hint Box Removed:** The desktop keyboard shortcut box (`WASD / Shift / Mouse`) is hidden automatically to prevent screen clutter.
2. **Minimap Repositioned:** The festival radar is repositioned to the upper-left (`90px × 90px`), ensuring full clearance for thumb joystick movement.
3. **Top Action Buttons Condensed:** Action button text labels are hidden, converting the top navigation bar into sleek 40px glassmorphic icon pills (`🌐`, `🗣️`, `📖`, `📸`, `🔊`, `⚙️`).
4. **Slide-Up Bottom Sheets:** Dialogue cards and modal dialogs transform into mobile bottom sheets with large 48px touch targets for easy one-handed navigation.
