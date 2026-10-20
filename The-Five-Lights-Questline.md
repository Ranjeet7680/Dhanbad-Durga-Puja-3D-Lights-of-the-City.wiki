# 📜 The Five Lights Questline
### Dhanbad Durga Puja 3D: Lights of the City

The narrative journey is structured as a non-violent, culturally rich 5-chapter adventure called **The Five Lights of Dhanbad** (*धनबाद के पांच दिव्य दीप*). Managed by [QuestManager.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/gameplay/QuestManager.js), players help community members, explore iconic districts, and restore symbolic festive lights.

---

## 🌟 The Five Lights Chapter Progression

```mermaid
graph TD
    Ch1["🌟 Chapter 1: The Welcome Light<br/>(स्वागत दीप)"] -->|Passport Acquired| Ch2["🎨 Chapter 2: The Craft Light<br/>(शिल्प दीप)"]
    Ch2 -->|3 Golden Lotuses Recovered| Ch3["🎡 Chapter 3: The Courage Light<br/>(साहस दीप)"]
    Ch3 -->|Giant Wheel Ride Completed| Ch4["🤝 Chapter 4: The Community Light<br/>(सामुदायिक दीप)"]
    Ch4 -->|Pushpanjali Offered & Rupa Helped| Ch5["🏠 Chapter 5: The Home Light<br/>(गृह दीप)"]
    Ch5 -->|Dida's Stories Heard| GrandFinale["🌸 Festival Grand Finale<br/>All 5 Lights Restored • Master of Dhanbad Title"]
```

---

## 📖 Chapter Details & Objectives

### Chapter 1: The Welcome Light *(स्वागत दीप)*
* **District:** Central Festival Hub `(0, 0, 0)`
* **NPC:** **Aheli** *(Documentation Volunteer)*
* **Objective:** Speak with Aheli near the Central Hub Information Kiosk. Learn about Dhanbad’s festival traditions and receive your official **Pandal Passport** to begin your pilgrimage.
* **Reward:** +100 Festival Tokens, Central Hub Passport Stamp unlocked.
* **Voice Line (Hindi):** *"नमस्ते! धनबाद दुर्गा पूजा में आपका स्वागत है। यह लीजिए आपका पंडाल पासपोर्ट। शहर के पांचों दीपों को प्रज्ज्वलित करें!"*

### Chapter 2: The Craft Light *(शिल्प दीप)*
* **District:** Jharudih Craft Lane `(-40, 0, 0)`
* **NPC:** **Madan da** *(Master Artisan)*
* **Objective:** Travel west along Artisan Road to the Jharudih bamboo shed. Madan da needs help locating **3 misplaced Golden Lotus craft bundles** scattered around the artisan courtyard to complete the idol's *Daaker Saaj* adornment.
* **Reward:** +150 Festival Tokens, Jharudih Craft Lane Stamp unlocked.
* **Voice Line (Hindi):** *"बाबू, कारीगरी में थोड़ी मदद चाहिए। आंगन में रखी तीन सुनहरी कमलों की गड्डियां ढूंढ दीजिए।"*

### Chapter 3: The Courage Light *(साहस दीप)*
* **District:** Mega Mela & Fairground `(45, 0, 0)`
* **NPC:** **Imran** *(Fairground Ride Operator)*
* **Objective:** Head east to the carnival grounds and meet Imran at the foot of the **24-Meter Giant Wheel (Jhula)**. Board the gondola, ascend above the fairground, and take in the panoramic 360-degree aerial view of illuminated Dhanbad.
* **Reward:** +200 Festival Tokens, Mega Mela Stamp unlocked.
* **Voice Line (Hindi):** *"हिम्मत कीजिए! ऊपर से पूरा धनबाद शहर रोशनी के समंदर जैसा दिखता है!"*

### Chapter 4: The Community Light *(सामुदायिक दीप)*
* **District:** Housing Colony Pandal `(0, 0, -62)`
* **NPC:** **Rupa** *(Cultural Performer)*
* **Objective:** Walk through the Chandannagar Light Tunnel to the Housing Colony Pandal. Enter the sacred sanctum, participate in the **Pushpanjali Ritual** at the Pratima altar, and offer sacred flowers with devotional reverence.
* **Reward:** +250 Festival Tokens, Housing Colony Pandal Stamp unlocked.
* **Voice Line (Hindi):** *"मां के चरणों में पुष्पांजलि अर्पित करें और धनबाद के लिए सुख-शांति की प्रार्थना करें।"*

### Chapter 5: The Home Light *(गृह दीप)*
* **District:** Purana Bazar & Hirapur Heritage Lane `(0, 0, 32)`
* **NPC:** **Dida** *(Elderly Storyteller)*
* **Objective:** Visit the historic south lane of Purana Bazar. Sit with Dida near the steaming Kulhad Chai stall and listen to her heartwarming stories of community unity during Durga Puja through the decades.
* **Reward:** +300 Festival Tokens, Heritage Lane Stamp unlocked, Grand Festival Golden Garland.
* **Voice Line (Hindi):** *"दुर्गा पूजा सिर्फ एक त्यौहार नहीं है बाबू, यह हमारे धनबाद के लोगों के दिलों का मिलन है।"*

---

## 🪔 The Pandal Passport System

Managed by [PassportModal.js](file:///c:/Users/Victus/Documents/antigravity/busy-franklin/src/ui/PassportModal.js), the Pandal Passport serves as the player's commemorative diary:
* **5 District Stamps:** Each district visited stamps the passport with an authentic ink-stamped emblem.
* **5 Restored Lights:** Glowing golden lamps tracking questline completion.
* **Memory Lens Gallery:** Photos taken in Photo Mode are automatically cataloged in the passport with district and timestamp tags.
