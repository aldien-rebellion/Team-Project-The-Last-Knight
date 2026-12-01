
# Team Project The Last Knight
game project
# ⚔️ The Last Knight

> **"When an empire falls, one blade remains."**  
> เกมแอ็กชัน 2D Metroidvania / Dark Fantasy Side-Scroller ที่พัฒนาด้วย **Unity 6 (URP 2D)** รับบทเป็นอัศวินแห่งอาณาจักร **โบอา (Boa)** (*Arthur Reuven*) ผู้ยืนหยัดฟันฝ่าฝูงมอนสเตอร์ รวบรวมผนึกรูนปีศาจทั้ง 4 ชิ้น และปิดผนึกประตูมิติ Red Gate เพื่อกอบกู้อาณาจักรที่ล่มสลาย

---

## 📋 สารบัญ

- [ภาพรวมเกม (Overview)](#-ภาพรวมเกม-overview)
- [เนื้อเรื่องย่อ (Story)](#-เนื้อเรื่องย่อ-story)
- [การควบคุม (Controls)](#-การควบคุม-controls)
- [ระบบการต่อสู้ สกิล และสูตรคำนวณ (Combat, Skills & Formulas)](#-ระบบการต่อสู้-สกิล-และสูตรคำนวณ-combat-skills--formulas)
- [แผนที่ การเชื่อมต่อ และบอสประจำด่าน (World Map & Bosses)](#-แผนที่-การเชื่อมต่อ-และบอสประจำด่าน-world-map--bosses)
- [ไอเทม ร้านค้า และระบบดรอป (Items, Shop & Loot)](#-ไอเทม-ร้านค้า-และระบบดรอป-items-shop--loot)
- [ระดับความยาก ระบบเซฟ และ UI (Difficulty, Save & UI)](#-ระดับความยาก-ระบบเซฟ-และ-ui-difficulty-save--ui)
- [เทคโนโลยีและโครงสร้างโปรเจกต์ (Tech Stack & Project Structure)](#-เทคโนโลยีและโครงสร้างโปรเจกต์-tech-stack--project-structure)
- [การทดสอบและการเผยแพร่ (Testing & Build)](#-การทดสอบและการเผยแพร่-testing--build)

---

## 🎮 ภาพรวมเกม (Overview)

- **ชื่อโปรเจกต์:** The Last Knight (`Team-Project-The-Last-Knight`)
- **แนวเกม (Genre):** Action / 2D Metroidvania / Action RPG / Dark Fantasy / Platformer
- **โหมดการเล่น:** Singleplayer (Standalone Windows x64)
- **เอนจิน:** Unity 6 (`6000.x`) — Universal Render Pipeline (URP 2D)
- **Repository:** [aldien-rebellion/Team-Project-The-Last-Knight](https://github.com/aldien-rebellion/Team-Project-The-Last-Knight)

---

## 📖 เนื้อเรื่องย่อ (Story)

เกมถ่ายทอดเรื่องราวของอัศวินผู้รอดชีวิตแห่งอาณาจักร **โบอา (Boa)** ผ่านระบบ Visual Novel Cutscene ทั้งหมด **7 ฉาก** (พร้อมระบบ `SKIP` / `LOG` / `HIDE` และเอฟเฟกต์เปลี่ยนฉาก `Fast Box Blur`):

- **ช่วงต้นเกม (ฉากที่ 1–5):** ย้อนอดีตตั้งแต่ *"วันแรกใต้ธงแห่งโบอา"* ณ ลานฝึกปราสาทโบอา คำสัตย์ปฏิญาณที่จะปกป้องอาณาจักร จนถึงวันที่อาณาจักรถูกกลืนกินด้วยรอยแยกมิติและเหลือเพียงผู้รอดชีวิตคนสุดท้ายเข้าสู่ใจกลางเมือง (`CityCenter`)
- **การเดินทาง (Gameplay Progression):** ผู้เล่นต้องออกเดินทางข้ามดินแดนต่าง ๆ ปราบบอสประจำพื้นที่ และรวบรวม **Demon Runes ทั้ง 4 ชิ้น** เพื่อปลดผนึกประตูทางเข้าปราสาทปีศาจ (`DemonCastleEntrance`)
- **ฉากจบ (ฉากที่ 6–7 & Credits):** หลังโค่นบอสใหญ่ `Volcanox` ในปราสาทปีศาจ ผู้เล่นจะเข้าปะทะและกด `[F]` ทำลายประตูมิติ **Red Gate** (พร้อมคัตซีนฟันท่า `warrior_skill4` ปิดรอยแยก) เข้าสู่บทสรุป *"รุ่งอรุณของอาณาจักร"* ที่โบอาเริ่มฟื้นฟู และข้อความ End Credits:
  > *"An oath endures. Boa's story continues. Thank you for playing."*

---

## 🕹️ การควบคุม (Controls)

| ปุ่ม / อินพุต | คำสั่ง (Action) | รายละเอียดเพิ่มเติม |
| :---: | :--- | :--- |
| `A` / `D` | เคลื่อนที่ซ้าย / ขวา | ความเร็วเดินคงที่ไม่ขึ้นกับค่า AGI |
| **คลิกขวาค้าง** | วิ่ง (Sprint) | ใช้อนิเมชั่น `run` ความเร็วเพิ่มขึ้นตามค่า AGI (ใช้ Stamina ต่อเนื่อง) |
| `Space` | กระโดด / Double Jump | ปลดล็อก **Double Jump** เมื่ออัป `AGI >= 250` (ใช้ `15` Stamina) |
| `A`/`D` + `S` | เดินทะลุแพลตฟอร์มลงด้านล่าง | ใช้ลงจาก One-Way Platform (`PlatformEffector2D`) และบันได |
| **คลิกซ้าย** | โจมตีปกติ / **Parry** | Duration `0.4s`, Cooldown `0.5s`, ใช้ `15` Stamina; กดฟันตรงวง Parry เพื่อสวนกลับ |
| `Shift` | Dash | พุ่งทะลุตัวมอนสเตอร์ได้ พร้อม Invincibility Frames (i-Frames), ใช้ `20` Stamina |
| `E` | Skill 1: **Carnage Burst** | โจมตีรอบตัว 360° พร้อมผลักศัตรู (`2x ATK`), Cooldown `5s`, ใช้ `25` Stamina |
| `R` | Skill 2: **Buff** | เพิ่ม `ATK +22%` นาน `15s`, Cooldown `30s` |
| `T` | Skill 3: **Excalibur** | ปล่อยลำแสงศักดิ์สิทธิ์ระยะไกล (`8x ATK`) + Stun ศัตรู `2s`, Cooldown `50s`, ใช้ `50` Stamina |
| `Q` | ดื่มไอเทม Quick Slot 1 | อนิเมชั่นดื่ม `2.5s` (เลื่อนคิวจากช่อง `1–5` อัตโนมัติเมื่อของหมด) |
| `F` | โต้ตอบ (Interact) | เข้า Portal, เซฟ/ฮีลที่รูปปั้น Medusa, เปิดร้านค้า, เปิดหีบสมบัติ, ทำลาย Red Gate |
| `B` | Character Status & Inventory | เปิด/ปิดหน้าต่างสเตตัสและกระเป๋า 24 ช่อง (หยุดเวลาเกมชั่วคราว) |
| `Esc` | Pause Menu / ปิดหน้าต่าง | เปิดเมนูหยุดเกม (Resume / Settings / Main Menu) |
| `Ctrl` + **Scroll** | ซูมกล้อง (Camera Zoom) | ซูมเข้า-ออกได้ `0.5x – 2.0x` |
| `F3` + `G` | Admin Mode *(Dev/Debug)* | หน้าต่างเครื่องมือทดสอบสำหรับผู้พัฒนา (พร้อมปุ่มทดสอบ `F1`, `F2`, `F3`) |

---

## ⚔️ ระบบการต่อสู้ สกิล และสูตรคำนวณ (Combat, Skills & Formulas)

### 1. ระบบสกิลและการขัดจังหวะ (Skills & Animation Cancel)
- **Parry System (`ParryReceiver`):** เมื่อศัตรูตั้งท่าโจมตี จะแสดงวงกลมหดตัว (`0.6s`, ช่วง Perfect `0.2s` สุดท้าย) หากโจมตีทันจังหวะจะยกเลิกท่าศัตรู ทำให้ศัตรูติดสถานะ **Stagger `1.5s`** และผู้เล่นโจมตีติด Critical **200%**
- **Excalibur Hyper Armor (`ExcaliburVFXController`):** ขณะร่าย Excalibur ผู้เล่นไม่มี i-Frames (รับดาเมจปกติ) และไม่ถูกขัดจากการตีทั่วไป จะถูกยกเลิกท่าเฉพาะเมื่อโดน **Stun** เท่านั้น (พร้อมทำลาย VFX 5-phase/3-phase ทั้งหมดทันที)
- **Animation Cancel:** ท่า Skill 1, Buff, Excalibur, Drink, Dash และ Hurt สามารถถูกแคนเซิลได้ตามเงื่อนไข (หากแคนเซิลระหว่างร่าย Buff/Excalibur/Drink ผลลัพธ์ของท่านั้นจะไม่ทำงาน)

### 2. ค่าสถานะตัวละคร (Player Status & Level Scaling)
ผู้เล่นได้รับ **10 Status Points ต่อ 1 เลเวล** โดยค่าสถานะใน `PlayerStats` และ `CharacterStatsSO` มีผลดังนี้:

- **STR:** เพิ่มพลังโจมตีพื้นฐาน (`ATK = baseAttack + STR * attackPerSTR`)
- **VIT:** เพิ่ม `MaxHP` และ `MaxStamina`
- **AGI:** เพิ่มความเร็วโจมตี (ซิงค์ 1:1 กับความเร็วอนิเมชั่น), เพิ่มความเร็ววิ่ง (`SprintSpeed`), และปลดล็อก **Double Jump** เมื่อ `AGI >= 250`
- **DEX:** เพิ่มอัตรา Critical แบบสมการเส้นตรง **เพดานที่ `200 DEX = 100% Crit Rate`** (ไม่สามารถอัปเกิน 200 ได้)
  - ดาเมจคริจาก DEX = **150%** (สกิลสามารถติดคริได้)
  - ดาเมจคริจาก Parry = **200%**
- **DEF:** คำนวณจากเลเวล (`baseDEF + Level * defPerLevel`, ค่ามาตรฐาน `1 × Level`) ลดทอนดาเมจที่ได้รับ (รับดาเมจขั้นต่ำ 1)
- **Stamina & HP Regeneration:**
  - Stamina ฟื้นฟู **10%/วินาที** (เพิ่มเป็น **20%/วินาที** ในรัศมีรูปปั้น Medusa 4 เมตร) พร้อมระบบแจ้งเตือนขอบแดงสั่นบน HUD เมื่อ Stamina ไม่พอ
  - HP ฟื้นฟูอัตโนมัติ **2% MaxHP/วินาที** ในโหมด Easy/Normal (และ **1% MaxHP/วินาที** ในโหมด Hard) เมื่อยืนหรือเดินและไม่โดนโจมตีติดต่อกัน `5 วินาที` (Medusa Aura ฟื้นฟู HP ได้สูงสุด **70% MaxHP**)

### 3. สูตร EXP ต่อเลเวล (Level 1–100)
กำหนดค่าใน `PlayerStatsTemplate.asset` (`baseExpNeeded = 100`, `expGrowthMultiplier = 1.1025057`):

$$\text{EXP Needed}(L) = \text{Round}\left(100 \times 1.1025057^{L - 1}\right)$$

- **Lv.1 $\rightarrow$ Lv.2:** `100 EXP`
- **Lv.50 $\rightarrow$ Lv.51:** `11,931 EXP`
- **Lv.100:** `1,569,289 EXP` (EXP สะสมรวมทั้งหมด `15,907,761 EXP`)

---

## 🗺️ แผนที่ การเชื่อมต่อ และบอสประจำด่าน (World Map & Bosses)

### ผังการเชื่อมต่อ 6 ฉากหลัก (Portal Topology)

```mermaid
graph LR
    Church["⛪ Church<br/>(โบสถ์)"] <-->|Portal| CityCenter["🏙️ CityCenter<br/>(จุดเริ่มต้น / เมือง)"]
    CityCenter <-->|Portal| OutdoorMarket["🏪 OutdoorMarket<br/>(ตลาดกลางแจ้ง)"]
    OutdoorMarket <-->|Portal| SuburbToForest["🌲 SuburbToForest<br/>(ชานเมืองสู่ป่า)"]
    SuburbToForest <-->|Portal| DemonCastleEntrance["🚪 DemonCastleEntrance<br/>(ประตูผนึก 4 รูน)"]
    DemonCastleEntrance <-->|Demon Gate| DemonCastle["🏰 DemonCastle<br/>(ปราสาทปีศาจ & Red Gate)"]
```

- **ระบบม่านพลังบอสแบบด้านเดียว (One-Sided Boss Barriers):** ในฉาก `CityCenter`, `OutdoorMarket` และ `SuburbToForest` จะมีบาเรียขวางเฉพาะด้านหน้า (ฝั่งไปด่านถัดไป) เพื่อบังคับให้ปราบบอสก่อน แต่ผู้เล่นสามารถ **ถอยกลับทาง Portal เดิมได้ตลอดเวลา** หากสู้ไม่ไหว (ส่วน `Church` และ `DemonCastle` ไม่มีบาเรีย)

### รายชื่อบอสประจำฉากและภารกิจรวบรวม 4 Demon Runes

| ฉาก (Scene) | ช่วงเลเวลศัตรู | บอสประจำฉาก (Area Boss) | Lv / MaxHP *(Scene)* | รางวัลสำคัญ / รูน |
| :--- | :---: | :--- | :---: | :--- |
| **CityCenter** | Lv 3–20 | **MechaStoneGolem** | Lv 20 / 1,500 HP | เปิดทางไป `OutdoorMarket` *(Medusa Statue มอบ **Demon Hand Rune**)* |
| **Church** | Lv 16–40 | **MoonstoneKeeper** | Lv 40 / 3,000 HP | ดรอป **Church Key** (ไขหีบชั้น 2 รับ **Pentagram Rune**) + **Moonstone Shard** |
| **OutdoorMarket** | Lv 40–60 | **DemonBoss** | Lv 60 / 4,500 HP | เปิดทางไป `SuburbToForest` *(Shadow Market ขาย **Trident Rune** 150G)* |
| **SuburbToForest** | Lv 60–80 | **Fox** | Lv 80 / 6,000 HP | ดรอป **Evil Eye Rune** + เปิดทางไป `DemonCastleEntrance` |
| **DemonCastle** | Lv 82–100 | **Volcanox** | Lv 100 / 900 HP *(Custom Override)* | ปลดทางเข้าห้อง **Red Gate** เพื่อเข้าสู่ฉากจบ |

*(หมายเหตุ: มอนสเตอร์ทั่วไปมีเวลา Respawn `30 วินาที` และ `ShadowDemonDragon` Lv 96 ใน DemonCastle ถูกปรับเป็นมอนสเตอร์ระดับทั่วไป)*

---

## 🎒 ไอเทม ร้านค้า และระบบดรอป (Items, Shop & Loot)

### 1. ระบบกระเป๋าและ Quick Slots (`InventoryManager` & `QuickItemManager`)
- **กระเป๋าหลัก 24 ช่อง (`4 × 6`):** รองรับ **Minecraft-style Drag & Drop** (คลิกซ้ายหยิบ/วาง/รวม Stack, คลิกขวาแบ่งครึ่ง/วางทีละ 1, `Shift + คลิกซ้าย` ย้ายด่วน) พร้อม Tooltip เมื่อชี้เมาส์
- **Quick Slots 5 ช่อง (Priority Queue):** ช่องที่ 1 ผูกกับปุ่ม `[Q]` เมื่อใช้งานจนหมด ช่องที่ 2–5 จะเลื่อนขึ้นมาแทนที่อัตโนมัติ (เริ่มต้นผู้เล่นมี Healing Potion 3 ขวด)

### 2. ยา Potion ทั้ง 8 ชนิด (Cat Fantasy 32x32 Potion Pack)
| ชื่อไอเทม | ผลการใช้งาน (บัฟนาน 30 วินาที ยกเว้น Healing) | ราคาซื้อ |
| :--- | :--- | :---: |
| **Healing Potion** | ฟื้นฟูเลือดทันที `30% Max HP + 50 HP` | 50 G |
| **Potion of Swiftness** | ความเร็วโจมตีและความเร็วเคลื่อนที่ (เดิน/วิ่ง) `+25%` | 75 G |
| **Potion of Endurance** | ลดการใช้ Stamina ทุกอย่างลง `25%` | 75 G |
| **Potion of Purity** | ต้านทาน Stun และสถานะผิดปกติ 100% + ล้าง Stun ทันที | 80 G |
| **Potion of Regeneration** | ฟื้นฟูเลือดต่อเนื่อง `5% Max HP / วินาที` | — |
| **Potion of Might** | เพิ่มพลังโจมตี (`ATK`) `+25%` | 75 G |
| **Potion of Fortitude** | เพิ่ม `Max HP` และ `DEF` `+25%` | — |
| **Potion of the Undying** | เลือดเหลือ 1 ทันที, ฮีลไม่ได้, แต่ **เป็นอมตะ 100%** | — |

### 3. ร้านค้าตลาดมืด (`ShopUI`) & พ่อค้าสุ่ม (`RandomMerchantOffer`)
- **ร้านค้าหลัก:** สามารถ **คลิกขวาที่ไอเทมในกระเป๋าเพื่อขายคืนได้ในราคา 75%** ของราคาซื้อ และคลิกซ้ายเพื่อจัดเรียงไอเทม (ไอเทมที่ขายหมดจะเลื่อนลงด้านล่าง)
- **สินค้าสุ่มจากพ่อค้า (`RandomMerchantOffer.cs`):** สุ่มแบบ Uniform Random ($P = 1/7 \approx 14.29\%$ ต่อชิ้น) จากพูลไอเทม 7 รายการ:
  - **Permanent Stat Scrolls (+5 ถาวร):** `Fire Scroll` (+5 STR), `Earth Scroll` (+5 VIT), `Light Scroll` (+5 DEX), `Thunder Scroll` (+5 AGI)
  - **EXP Spellbooks:** `Earth Spellbook` (+241 EXP), `Advanced Spellbook` (+639 EXP), `Ice Spellbook` (+1,695 EXP)
  - **สูตรราคาซื้อสุ่ม:** $\text{Price}(k+1) = \lfloor(\text{Price}(k) \times 11 + 9) / 10\rfloor$ โดยเริ่มต้น $\text{Price}(0) = 200\text{ Gold}$

### 4. ระบบดรอปไอเทมจากมอนสเตอร์ (`EnemyLootDrop`)
- **มอนสเตอร์ทั่วไป:** สุ่มดรอป **3 ครั้ง ครั้งละ 33%** (ราคาขายไอเทมดรอป = **30% ของ Gold ขั้นต่ำ** ที่มอนสเตอร์ชนิดนั้นดรอป โดยอิงจากตัวที่เลเวลต่ำสุดใน Scene)
- **บอส:** ดรอปแน่นอน **1 ชิ้น** (ราคาขาย = **ค่า Gold สูงสุด** ที่บอสตัวนั้นดรอปได้)

---

## ⚙️ ระดับความยาก ระบบเซฟ และ UI (Difficulty, Save & UI)

- **ระดับความยาก 3 โหมด (`GameDifficultyManager`):**
  - **Easy:** ศัตรูตี `100%` / ผู้เล่นตี `100%` — แสดง Helper UI ครบทั้งหมด
  - **Normal:** ศัตรูตี `130%` / ผู้เล่นตี `70%` — ซ่อนป้ายเลเวลศัตรู
  - **Hard:** ศัตรูตี `160%` / ผู้เล่นตี `40%` — ลดอัตรา Regen เหลือ `50%`, ซ่อนหลอดเลือดศัตรู, เลเวล และวง Parry
- **ระบบเซฟแบบ Atomic JSON (`SaveSystem`):** เขียนข้อมูลลงไฟล์ `.tmp` ก่อนสลับไฟล์จริงเพื่อป้องกันเซฟเสียเมื่อกดบันทึกที่ **Medusa Statue** (พร้อมหน้าต่าง `YOU DIED` สำหรับ Respawn ที่จุดเซฟล่าสุด)
- **HUD & UI:**
  - Compact Mini HUD มุมซ้ายบน (LVL, HP, STA, Gold) ด้วย UI Toolkit (`PlayerHUD.uxml` / `.uss`)
  - `SkillCooldownHUD` แสดงคูลดาวน์แบบนาฬิกาหมุน และ `PlayerBuffHUD` สไตล์ Minecraft แสดงไอคอนพร้อมเวลานับถอยหลัง
  - `CharacterStatusUI` (กด `B`) พร้อม **Side Status Allocation Drawer** (`[+1]`, `[+10]`, กรอกตัวเลขเอง, `[MAX]`)
  - `MainMenu.unity` (`MainMenuController`) รองรับ Play (เลือกความยาก), Continue (ตรวจจับไฟล์เซฟอัตโนมัติ), Settings (Master / Music / SFX Volume) และ Exit

---

## 🛠️ เทคโนโลยีและโครงสร้างโปรเจกต์ (Tech Stack & Project Structure)

- **Engine & Packages:** Unity 6 (`URP 2D`), Unity Input System, Unity Test Framework (NUnit), Custom HLSL Shaders (`URP_ExcaliburBeam.shader`, `FastBoxBlur.shader`)
- **Verification Tooling:** Unity MCP Integration, Custom HTML Verification Dashboard (`test-dashboard/`), Playwright Interactive Tests (`tests/milestone-verification.spec.js`)

```text
Team-Project-The-Last-Knight/
├── Assets/
│   ├── Animations/        # Animation Clips & Controllers (Player, RedGate, Monsters)
│   ├── Editor/            # เครื่องมือ Editor (ExcaliburVFXBuilder, PlanSceneSetup, DemonCastle tools ฯลฯ)
│   ├── Materials/         # Materials สำหรับ URP 2D & Particle VFX
│   ├── Plans/             # เอกสารแผนงานและ Deadline (project-deadline-plan.md)
│   ├── Prefabs/           # Prefabs ของ Player, Enemies, RedGate, VFX (Phase1Aura, ExcaliburBeam ฯลฯ)
│   ├── Resources/         # ScriptableObjects (Items/Definitions, CharacterStatus, Shop assets)
│   ├── Scenes/            # MainMenu.unity, SampleScene.unity และ Maps/ (6 ฉากหลัก)
│   ├── Scripts/           # C# Source Code (AI, Audio, Combat, Core, Environment, Inventory, Physics, Player, Stats, UI, VFX)
│   ├── Settings/          # PlayerStatsTemplate.asset และการตั้งค่า URP
│   ├── Shaders/           # URP_ExcaliburBeam.shader, FastBoxBlur.shader
│   ├── sprites/           # Sprite Sheets (Player, 12+ Monster packs, Environment, UI)
│   ├── Test/Editor/       # ชุดทดสอบ EditMode Automated NUnit Tests
│   └── UI/HUD/            # PlayerHUD.uxml & PlayerHUD.uss
├── test-dashboard/        # Dashboard สรุปผลการทดสอบและหลักฐาน Playwright
├── tests/                 # สคริปต์ทดสอบ Playwright E2E
├── PLAN.md                # แผนการพัฒนาฉบับ AI-Optimized (Milestones M0–M6)
├── PLAN_HUMAN.md          # แผนการพัฒนาฉบับภาษาไทยสำหรับทีมงาน
├── AGENTS.md / GEMINI.md  # กติกาการทำงานร่วมกับ AI Agent (รวมถึง Unity MCP check)
└── Builds/Windows/        # โฟลเดอร์ Build สำหรับ Standalone Windows (The-Last-Knight-Windows-Itch.zip)
```

---

## 🧪 การทดสอบและการเผยแพร่ (Testing & Build)

- **Automated Testing:**
  - ชุดทดสอบ **Unity EditMode NUnit** ครอบคลุมแอนิเมชั่น, Combat/Parry/Stamina, Economy/Shop/Potions, Bosses/Runes/VN, Audio/Save, Difficulty Modes, Item Authoring และ Loot Drop (รันผ่าน `117/117` ถึง `144/144` tests ในชุด Milestone verification)
  - ชุดทดสอบ **Playwright Interactive Verification** บน `test-dashboard/index.html` ผ่านครบ `5/5 Scenarios`
- **Build & Release:**
  - บิลด์เกมสำหรับ **Windows Standalone (x64)** เป็นไฟล์ `The-Last-Knight-Windows-Itch.zip` สำหรับเผยแพร่บนแพลตฟอร์ม **itch.io**
- **หมายเหตุสถานะโปรเจกต์ตามแผนพัฒนา:**
  - ระบบหลักในเกม (M0–M5, Visual Novel Ending, Shop, Potions, Loot Drops, Windows Build) ถูกพัฒนาและรวมเข้าสาขา `main` แล้ว
  - งานส่วน **M4.1A (Audio Sourcing & `CREDITS.md`)** ถูกสงวนไว้สำหรับการจัดหาไฟล์เสียง SFX/BGM จริงเพิ่มเติม (โดยระบบ `AudioManager.cs` รองรับ Null-safe fallback และเสียงจากแพ็ก `Shadow_Demon_Dragon` ไว้แล้ว)
 
Build & Release (Game Build):
🎮 ดาวน์โหลดตัวเกม (Windows Standalone x64): https://aldien-rebellion.itch.io/the-last-knight (The-Last-Knight-Windows-Itch.zip)
หมายเหตุสถานะโปรเจกต์ตามแผนพัฒนา:
ระบบหลักในเกม (M0–M5, Visual Novel Ending, Shop, Potions, Loot Drops, Windows Build) ถูกพัฒนาและรวมเข้าสาขา main แล้ว
งานส่วน M4.1A (Audio Sourcing & CREDITS.md) ถูกสงวนไว้สำหรับการจัดหาไฟล์เสียง SFX/BGM จริงเพิ่มเติม (โดยระบบ AudioManager.cs รองรับ Null-safe fallback และเสียงจากแพ็ก Shadow_Demon_Dragon ไว้แล้ว)
