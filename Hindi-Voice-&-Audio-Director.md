# 🗣️ Hindi Voice & Audio Director
### Dhanbad Durga Puja 3D: Lights of the City

Audio and voice are fundamental pillars of the Dhanbad festival experience. The game utilizes **zero external audio files**—every drum beat, temple gong, and spoken Hindi dialogue line is generated client-side using native browser APIs.

---

## 🎙️ Native Hindi Voice Narration (`hi-IN`)

Voice narration is driven by [HindiVoiceDirector.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/core/HindiVoiceDirector.js) using the browser's native **Web Speech API** (`window.speechSynthesis`).

### Character Voice Profiles

Each authored character has a customized phonetic profile with tuned pitch and speech rates to reflect their age, role, and cultural personality:

| Character | Role & Location | Pitch | Rate | Voice Personality | Signature Line |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Aheli** | Festival Volunteer *(Central Hub)* | `1.15` | `0.95` | Warm, welcoming, enthusiastic young coordinator | *"नमस्ते! धनबाद दुर्गा पूजा में आपका स्वागत है। यह लीजिए आपका पंडाल पासपोर्ट।"* |
| **Madan da** | Master Artisan *(Jharudih Craft Lane)* | `0.88` | `0.88` | Deep, seasoned, earthy master craftsman | *"बाबू, इस बार की प्रतिमा में हमने पारंपरिक डाकेर साज का काम किया है।"* |
| **Imran** | Fairground Operator *(Mega Mela)* | `1.05` | `1.02` | Energetic, lively carnival ride operator | *"आइए, आइए! धनबाद का सबसे ऊंचा झूला आपका इंतजार कर रहा है!"* |
| **Rupa** | Cultural Performer *(Housing Colony Pandal)* | `1.10` | `0.92` | Devotional, melodious, reverent singer | *"शारदीय नवरात्र की पावन बेला में मां दुर्गा आप सभी के जीवन में सुख-समृद्धि लाएं।"* |
| **Dida** | Elderly Storyteller *(Purana Bazar)* | `0.92` | `0.84` | Gentle, nostalgic, grandmotherly warmth | *"हमारे जमाने में जब कोयला खदानों के सायरन बजते थे, तब हम सब एक साथ निकलते थे।"* |

### Loudspeaker Public Announcements (PA System)
In addition to character dialogues, the Voice Director features an automated fairground loudspeaker broadcast system running on a periodic 65-second cycle:
* Lost child safety announcements (*"मेला क्षेत्र में किसी को कोई परेशानी हो तो कृपया पुलिस सहायता केंद्र से संपर्क करें"*).
* Puja schedule broadcasts for evening Aarti and Pushpanjali.
* Festive greetings (*"शुभ शारदीया! धनबाद जिला प्रशासन एवं पूजा समिति की ओर से हार्दिक शुभकामनाएं"*).

---

## 🥁 Procedural Web Audio API Dhak & Kanshi Synth

Authentic Bengali percussion is synthesized dynamically in real-time by [AudioDirector.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/core/AudioDirector.js) using the **Web Audio API**:

```mermaid
flowchart LR
    subgraph Dhak_Engine["Procedural Dhak Drum Synthesizer"]
        BASS["Dha (Bass Strike)<br/>45Hz Sine Oscillator<br/>Fast exponential pitch drop"]
        RIM["Tak (Rim Strike)<br/>White Noise Buffer<br/>1.2kHz Bandpass Filter"]
        KANSHI["Kanshi (Brass Bell)<br/>FM Chime Synthesis<br/>Carrier 1850Hz + Modulator 620Hz"]
    end

    subgraph Master_Bus["Master Audio Bus"]
        GAIN["3D Proximity Attenuation Gain"]
        DEST["AudioDestinationNode (Speakers/Headphones)"]
    end

    BASS --> GAIN
    RIM --> GAIN
    KANSHI --> GAIN
    GAIN --> DEST
```

### 1. Dha (Deep Bass Resonant Strike)
* **Oscillator:** Sine wave starting at 95 Hz and exponentially dropping to 45 Hz within 180ms.
* **Resonance:** A parallel low-frequency gain pulse providing the characteristic chest-thumping punch of the large wooden Dhak drum shell.

### 2. Tak / Tin (Rim & Wood Strike)
* **Noise Generator:** Generated pseudo-random white noise buffer passed through a high-Q bandpass filter centered at 1,200 Hz with a steep 35ms exponential decay envelope, recreating the crisp snap of the cane stick (*kaathi*) striking the wooden rim.

### 3. Kanshi (Brass Bell Gong)
* **FM Synthesis:** Frequency-modulated oscillator pair with a carrier at 1,850 Hz and modulator at 620 Hz, accompanied by a metallic high-pass filter at 3,200 Hz, replicating the shimmering brass timbre of the traditional accompaniment bell.

### 4. Authentic 8-Step Rhythm Loop
The procedural rhythm plays at an energetic **140 BPM** tempo:
1. Step 1: `Dha` (Bass) + `Kanshi` (Chime)
2. Step 2: `Tak` (Rim)
3. Step 3: `Tak` (Rim)
4. Step 4: `Tak` (Rim) + `Kanshi` (Chime)
5. Step 5: `Dha` (Bass)
6. Step 6: `Tak` (Rim) + `Kanshi` (Chime)
7. Step 7: `Dha` (Bass)
8. Step 8: `Flourish` (Double Roll) + `Kanshi` (Chime)

---

## 🔊 3D Positional Audio Attenuation

Sound sources (the pandal sanctum, mela rides, and dhak stage) attenuate naturally based on player distance:
$$\text{Gain}(d) = \max\left(0.05, 1.0 - \frac{d - d_{\text{near}}}{d_{\text{far}} - d_{\text{near}}}\right)$$
* Within **15 meters**, full volume reverberates around the player.
* Beyond **70 meters**, the percussion fades into a gentle atmospheric rhythm echoing across the distant city streets.
