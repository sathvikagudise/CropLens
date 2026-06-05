# 🎨 VISUAL GUIDE - Glassmorphism PyQt Application

---

## 📺 Application Interface Layout

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                    🌾 SMART SOIL-BASED CROP RECOMMENDER 🌾                   ║
║                          ( PyQt5 UI)                            ║
║                                                                              ║
║  ┌────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                        │  ║
║  │               ┌─────────────────────────────────────┐                 │  ║
║  │               │  🌾 TITLE TEXT (28px, White)      │                 │  ║
║  │               │  Smart Soil-Based Recommendation  │                 │  ║
║  │               └─────────────────────────────────────┘                 │  ║
║  │                                                                        │  ║
║  │  ╔═══════════════════════════════════════════════════════════════╗  │  ║
║  │  ║  📸 UPLOAD IMAGE CARD (Glass Card)                           ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  [Image Preview Area - 120px height]                        ║  │  ║
║  │  ║  ┌──────────────────────────────────────────────────────┐  ║  │  ║
║  │  ║  │  📁 No image selected                                │  ║  │  ║
║  │  ║  │  Click upload to add                                 │  ║  │  ║
║  │  ║  └──────────────────────────────────────────────────────┘  ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  [🔵 Button: 📁 Upload Soil Image]                         ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ╚═══════════════════════════════════════════════════════════════╝  │  ║
║  │                                                                        │  ║
║  │  ╔═══════════════════════════════════════════════════════════════╗  │  ║
║  │  ║  🧬 DETECTED SOIL TYPE (Glass Card)                          ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║              Black Soil    (20px, Cyan Color)               ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ╚═══════════════════════════════════════════════════════════════╝  │  ║
║  │                                                                        │  ║
║  │  ╔═══════════════════════════════════════════════════════════════╗  │  ║
║  │  ║  🗺️ SELECT REGION (Glass Card)                              ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  [ Dropdown ▼ ]                                             ║  │  ║
║  │  ║  ├─ Select Region...                                        ║  │  ║
║  │  ║  ├─ Gujarat                                                 ║  │  ║
║  │  ║  ├─ Maharashtra                                             ║  │  ║
║  │  ║  ├─ Karnataka                                               ║  │  ║
║  │  ║  ├─ Telangana                                               ║  │  ║
║  │  ║  ├─ Andhra Pradesh                                          ║  │  ║
║  │  ║  ├─ Rajasthan                                               ║  │  ║
║  │  ║  ├─ Madhya Pradesh                                          ║  │  ║
║  │  ║  └─ Others                                                  ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  (Initially Disabled - Enables after CNN detection)         ║  │  ║
║  │  ╚═══════════════════════════════════════════════════════════════╝  │  ║
║  │                                                                        │  ║
║  │  ╔═══════════════════════════════════════════════════════════════╗  │  ║
║  │  ║  🧪 SOIL METRICS (Glass Card - Table)                        ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  ┌──────────────────┬──────────┬──────────────────────────┐ ║  │  ║
║  │  ║  │  Parameter       │  Value   │      Status             │ ║  │  ║
║  │  ║  ├──────────────────┼──────────┼──────────────────────────┤ ║  │  ║
║  │  ║  │  N (Nitrogen)    │  55.6    │  Medium 🟡              │ ║  │  ║
║  │  ║  │  P (Phosphorus)  │  34.5    │  Medium 🟡              │ ║  │  ║
║  │  ║  │  K (Potassium)   │  71.0    │  High   🟡              │ ║  │  ║
║  │  ║  │  pH              │  7.2     │  Normal 🟢              │ ║  │  ║
║  │  ║  │  Temperature     │  32.0    │  Normal 🟢              │ ║  │  ║
║  │  ║  │  Humidity        │  56.6    │  Medium 🟡              │ ║  │  ║
║  │  ║  │  Rainfall        │  102.9   │  Medium 🟡              │ ║  │  ║
║  │  ║  └──────────────────┴──────────┴──────────────────────────┘ ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  Row Colors:                                                ║  │  ║
║  │  ║  - Red Text  (#ff6b6b): Low values                          ║  │  ║
║  │  ║  - Yellow Text (#ffd93d): High values                       ║  │  ║
║  │  ║  - Green Text (#6bcf7f): Normal/Medium values               ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ╚═══════════════════════════════════════════════════════════════╝  │  ║
║  │                                                                        │  ║
║  │  ╔═══════════════════════════════════════════════════════════════╗  │  ║
║  │  ║  🌾 RECOMMENDED CROP (Glass Card)                            ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║                   Cotton    (24px, Light Cyan)              ║  │  ║
║  │  ║                                                               ║  │  ║
║  │  ║  (or other recommended crops based on metrics)               ║  │  ║
║  │  ╚═══════════════════════════════════════════════════════════════╝  │  ║
║  │                                                                        │  ║
║  │  ┌──────────────────────────────────────────────────────────────┐  │  ║
║  │  │  [🎯 Predict] [🔄 Clear] [❌ Exit]                          │  │  ║
║  │  │                                                              │  │  ║
║  │  │  Glassmorphic buttons with hover effects                   │  │  ║
║  │  └──────────────────────────────────────────────────────────────┘  │  ║
║  │                                                                        │  ║
║  └────────────────────────────────────────────────────────────────────────┘  ║
║                                                                              ║
║                        [Dark Blue Gradient Background]                      ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## 🎨 Color Palette Reference

### Background Colors
```
┌─────────────────────────────────────┐
│ MAIN WINDOW BACKGROUND              │
│ Gradient: #0f3460 → #16213e         │
│ (Dark blue to darker blue)          │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ GLASS PANEL BACKGROUND              │
│ rgba(255, 255, 255, 0.15)           │
│ (15% opaque white)                  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ GLASS CARD BACKGROUND               │
│ rgba(255, 255, 255, 0.12)           │
│ (12% opaque white)                  │
└─────────────────────────────────────┘
```

### Text Colors
```
┌──────────────────────────────────────────┐
│ Headers & Labels: White                  │
│ Example: "🌾 Smart Crop Recommender"    │
│ Font Size: 28px, Semi-bold               │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Soil Type Display: Cyan (#4ecdc4)       │
│ Font Size: 20px, Bold                    │
│ Example: "Black Soil"                    │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Crop Output: Light Cyan (#95e1d3)       │
│ Font Size: 24px, Bold                    │
│ Example: "Cotton"                        │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Table Values: White                      │
│ Font Size: 11px                          │
│ Example: "55.6"                          │
└──────────────────────────────────────────┘
```

### Status Badge Colors
```
┌─────────────────────────────────────┐
│ LOW VALUE                           │
│ Color: #ff6b6b (Red)                │
│ Example: "Low"                      │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ HIGH VALUE                          │
│ Color: #ffd93d (Yellow)             │
│ Example: "High"                     │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ NORMAL/MEDIUM VALUE                 │
│ Color: #6bcf7f (Green)              │
│ Example: "Normal", "Medium"         │
└─────────────────────────────────────┘
```

---

## 🔘 Button States

### Default State
```
┌──────────────────────────────────┐
│  🎯 Predict Crop                │
│  Background: rgba(255, 255, 255, 0.15)
│  Border: 1px solid rgba(255, 255, 255, 0.25)
│  Border Radius: 12px
│  Cursor: Pointer
└──────────────────────────────────┘
```

### Hover State
```
┌──────────────────────────────────┐
│  🎯 Predict Crop                │
│  Background: rgba(255, 255, 255, 0.25)  ← Increased opacity
│  Border: 1px solid rgba(255, 255, 255, 0.25)
│  Border Radius: 12px
│  Cursor: Pointer
└──────────────────────────────────┘
```

### Pressed State
```
┌──────────────────────────────────┐
│  🎯 Predict Crop                │
│  Background: rgba(255, 255, 255, 0.35)  ← Further increased
│  Border: 1px solid rgba(255, 255, 255, 0.25)
│  Border Radius: 12px
│  Cursor: Pointer
└──────────────────────────────────┘
```

### Disabled State
```
┌──────────────────────────────────┐
│  🌐 Select Region (Disabled)    │
│  Background: Grayed out
│  Text: Faded
│  Cursor: Not allowed
└──────────────────────────────────┘
```

---

## 📊 Metrics Table Structure

```
╔═══════════════════════════════════════════════════════════════════╗
║                    🧪 SOIL METRICS                               ║
╠═══════════════════════════════════════════╦═════════╦═════════════╣
║ Parameter                                 ║ Value   ║ Status      ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ N (Nitrogen)                              ║ 55.6    ║ Medium 🟡  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ P (Phosphorus)                            ║ 34.5    ║ Medium 🟡  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ K (Potassium)                             ║ 71.0    ║ High   🟡  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ pH                                        ║ 7.2     ║ Normal 🟢  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ Temperature (°C)                          ║ 32.0    ║ Normal 🟢  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ Humidity (%)                              ║ 56.6    ║ Medium 🟡  ║
╠═══════════════════════════════════════════╬═════════╬═════════════╣
║ Rainfall (mm)                             ║ 102.9   ║ Medium 🟡  ║
╚═══════════════════════════════════════════╩═════════╩═════════════╝

Column Widths:
- Parameter: 200px
- Value: 100px  
- Status: 150px

Row Height: Auto (content-based)
Table Max Height: 200px with scrollbar if needed

Row Background Colors:
- Even Rows: rgba(255, 255, 255, 0.1)
- Odd Rows: rgba(255, 255, 255, 0.15)

Grid Lines: rgba(255, 255, 255, 0.2)
Header Background: rgba(255, 255, 255, 0.2)
```

---

## 🎯 Dropdown Menu Display

```
┌────────────────────────────────────────┐
│ [ Select Region ▼ ]                    │
└────────────────────────────────────────┘
        │
        └─→ Expanded
            ┌────────────────────────────────────────┐
            │ Select Region...  (initial/placeholder)│
            │ ─────────────────────────────────────  │
            │ Gujarat           (highlighted on hover)│
            │ Maharashtra       (with dark bg)       │
            │ Karnataka                              │
            │ Telangana                              │
            │ Andhra Pradesh                         │
            │ Rajasthan                              │
            │ Madhya Pradesh                         │
            │ Others                                 │
            └────────────────────────────────────────┘

Dropdown Styling:
- Background: rgba(255, 255, 255, 0.15)
- Text: White
- Border: rgba(255, 255, 255, 0.25)
- Border Radius: 8px
- Min Height: 35px

Menu Styling (when expanded):
- Background: #16213e (Dark blue)
- Text: White
- Hover Background: rgba(78, 205, 196, 0.5) (Cyan tint)
- Selection: Highlighted row
```

---

## 🖼️ Image Preview Area

```
Before Upload:
┌──────────────────────────────────────┐
│                                      │
│        📁 No image selected          │
│        Click upload to add.          │
│                                      │
│    (120px height, dashed border)     │
│                                      │
└──────────────────────────────────────┘

After Upload:
┌──────────────────────────────────────┐
│                                      │
│         [Soil Image]                 │
│      (Scaled to 120px height)       │
│      (Smooth transformation)        │
│                                      │
└──────────────────────────────────────┘

Styling:
- Border: 2px dashed rgba(255, 255, 255, 0.3)
- Border Radius: 10px
- Background: rgba(0, 0, 0, 0.3)
- Alignment: Center
```

---

## 🎭 Typography Hierarchy

```
LEVEL 1: Main Header
┌────────────────────────────────────────────────────────┐
│ 🌾 Smart Soil-Based Crop Recommendation              │
│ Font: 28px, Semi-bold, White, with shadow             │
│ Shadow: 2px 2px 4px rgba(0, 0, 0, 0.5)              │
└────────────────────────────────────────────────────────┘

LEVEL 2: Section Titles
┌────────────────────────────────────────┐
│ 📸 Upload Soil Image                  │
│ 🧬 Detected Soil Type                 │
│ 🗺️ Select Region                      │
│ 🧪 Soil Metrics                       │
│ 🌾 Recommended Crop                   │
│ Font: 14px, Bold, White               │
└────────────────────────────────────────┘

LEVEL 3: Output Data
┌────────────────────────────────────────┐
│ Soil Type: "Black Soil"               │
│ Font: 20px, Bold, Cyan (#4ecdc4)     │
└────────────────────────────────────────┘

┌────────────────────────────────────────┐
│ Crop: "Cotton"                        │
│ Font: 24px, Bold, Light Cyan (#95e1d3)│
└────────────────────────────────────────┘

LEVEL 4: Table & Details
┌────────────────────────────────────────┐
│ Parameter values, status text         │
│ Font: 11px, White (table)             │
│ Font: 12px, Bold, White (buttons)     │
└────────────────────────────────────────┘
```

---

## 🔄 User Flow Visualization

```
START
  │
  ├─→ [Upload Image Dialog]
  │        │
  │        ├─→ [Select PNG/JPG/JPEG/BMP]
  │        │        │
  │        ├─→ [Image Preview]
  │        │        │
  │        └─→ [CNN Processing]
  │                 │
  │   ┌─────────────┘
  │   │
  ├─→ [Soil Type Display]
  │   │
  │   └─→ [Enable Region Dropdown] ✓
  │
  ├─→ [Region Selection]
  │   │
  │   ├─→ Gujarat?
  │   │   ├─ YES: Fetch from Excel
  │   │   └─ NO: Use baseline metrics
  │   │
  │   └─→ [Metrics Auto-Population]
  │       │
  │       └─→ [Table Display with Status]
  │
  ├─→ [Enable Predict Button] ✓
  │
  ├─→ [Predict Crop]
  │   │
  │   ├─→ Gujarat?
  │   │   ├─ YES: Direct Dataset Lookup
  │   │   └─ NO: CatBoost ML Prediction
  │   │
  │   └─→ [Crop Display] (No Confidence)
  │
  ├─→ [Success Message]
  │
  ├─→ [Clear / Repeat / Exit]
  │
END
```

---

## 📱 Responsive Elements

### Window Sizing
- **Default**: 1200×800 pixels
- **Min Size**: 1200×800 (fixed)
- **Scalability**: Panel centered, auto-scales

### Component Sizing
```
Main Panel:      1000×700 (centered)
Glass Cards:     Full width of panel
Upload Preview:  120px height
Metrics Table:   200px max height with scroll
Buttons:         Flex layout, equal width
```

---

## ✨ Visual Effects Summary

| Effect | Where | Description |
|--------|-------|-------------|
| Gradient Background | Main Window | Blue gradient transition |
| Glassmorphism | Main Panel | Transparent + blur effect |
| Semi-Transparency | All Glass Elements | Layered opacity |
| Box Shadow | Text Headers | Subtle shadow for depth |
| Border Radius | All Elements | Smooth rounded corners |
| Hover Effects | Buttons | Opacity increase on hover |
| Color Coding | Status Badges | Red/Yellow/Green for status |
| Alternating Rows | Table | Different opacity for rows |
| Smooth Transitions | All Interactive | Smooth state changes |

---

**Visual Design Complete** ✅  
**All components styled and ready** ✅  
**Professional appearance achieved** ✅
