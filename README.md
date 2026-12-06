# ArtVision Cams — v27 (Final)

Do camera ek hi app me. Install karke phone par app ki tarah chalta hai, internet ke bina bhi.

---

## 🚀 Kaise chalayein (2 tarike)

**A. Seedha browser me**
1. `index.html` ko Chrome / Safari / Edge me kholein
2. **कैमरा शुरू करें** dabayein → Allow

**B. Phone par app jaisa (recommended)**
1. ZIP ko phone me kholein ya kisi server/GitHub Pages par daalein
2. Chrome: menu **⋮ → Add to Home screen** · iPhone Safari: **Share → Add to Home Screen**
3. Home screen se kholein — full screen, offline bhi chalta hai

> Camera ke liye **HTTPS** ya `localhost` chahiye. Sirf `file://` se camera band rehta hai — tab **बिना कैमरा, फ़ोटो अपलोड करें** use karein.

---

## 📷 Do camera — kaunsa kab

| | **वास्तु** — Architecture & Construction | **Recce** — Branding Site Camera |
|---|---|---|
| Kaam | Site ki photo + **disha, degree, GPS, date** photo par chhapta hai | Shop ki **branding space** ki napaai + marking |
| Photo par | Compass zone + degree + GPS + time | Sirf `size \| material` caption + logo |
| Marking | Nahi | ✅ Pen · Line · Arrow · Box · 📍 Note |
| File name | `site_zone_dir_time.jpg` | `Site_96x144in_Acrylic_Area_time.jpg` |
| Report | Vastu report (8 directions) | Store session report (photos + size table) |

**Confusion door:** vastu = "disha batana". recce = "kitna bada board lagega, kahan lagega".

---

## ✨ Recce ka daily flow (jo aapne manga tha)

1. **Welcome** — Category, Site name, Size, Material bharein → **कैमरा शुरू करें**
2. **Photo** → marking modal khulta hai — yahin **per-shot** edit karein:
   - 🏷️ एरिया / शॉट (jaise `Anand_indore_96x144_Acrylic Mascot`)
   - 📏 साइज़ (jaise `96x144 in`)
   - 🧱 मटेरियल (jaise `Acrylic`, `FLF_Standee`)
   - 🎯 शॉट प्रकार (दृश्य / दीवार / सामग्री / समस्या / रेफ़रेंस)
3. **सेव** — photo save + auto filename
4. **Next photo** — pichhli photo ka size/material/area **apne aap bhar jata hai** (ek hi shop me repeat kaam tez)
5. **End session** = is store ki report → **naya store** (site khali, purani photos apne folder me safe)
   - Coverage adhura ho to pehle "शॉट्स बाकी हैं" reminder aata hai

**Ek store me jitne bhi size/material** — har photo apni value rakhti hai. Sab ek hi store session me.

---

## 🔤 Font

Poora app **Montserrat** (UI) + **Playfair Display** (headings) + **Noto Sans Devanagari** (Hindi) me hai. Teeno fonts app ke andar embedded hain — internet ki zaroorat nahi.
Reports (HTML/PDF) me bhi wahi fonts jaate hain.

---

## 📱 Device / OS / browser — kya-kya test hua

| | Status |
|---|---|
| **Screen** | 320px (chhota phone) se 1440px (desktop) — har size par Start button screen par dikhta hai |
| **Landscape** | Phone landscape me bhi viewfinder bada + controls reachable |
| **iOS Safari** | Photo save → "Open" hookar long-press → Save to Photos (Safari `<a download>` support nahi karta) |
| **Android Chrome** | Seedha download + install prompt |
| **Desktop** | Mouse hover, keyboard shortcuts, bada canvas |
| **Input zoom** | Mobile par inputs 16px — iOS focus par zoom nahi hota |
| **Notch / home bar** | `safe-area-inset` se content kabhi kat-ta nahi |
| **Kamzor phone** | `prefers-reduced-motion` / slow device par animation band |
| **Bina camera** | Upload se bhi poora flow chalta hai |

---

## 🧹 v27 me kya saaf kiya

- **Welcome screen chhota** — Category/Site/Size/Material ek screen me, Start button hamesha upar (chhote phone par neeche pin)
- **Start button fixed** — 320px phone par bhi 1 tap door
- **Marking modal** — chhote screen par photo area 150px+, footer/save sticky
- **iOS photo save fix** — blob download ki jagah share/save sheet
- **iOS hover fix** — tap ke baad button "chipka" nahi rehta
- **Dead files hataye** — purana `vastu/` build, design mockups
- Font glyph fix (v26 se) — `• − → ₹ ° ×` sab Montserrat me

---

## 📁 Files

| File | Kaam |
|---|---|
| `index.html` | Poora app (ek hi file — offline chalta hai) |
| `sw.js` | Offline cache (v27) |
| `manifest.json` | Install / icon / shortcuts |
| `icon-*.png`, `icon.svg` | App icons |
| `logo-primary-white.png` | Photo par watermark logo |

---

## ⚙️ Settings jo kaam ke hain

| Setting | Matlab |
|---|---|
| 🔋 Power-save | Marking ke waqt camera band → phone thanda, battery bachti hai |
| ⬇️ Auto-download | Save hote hi photo download |
| 🏷️ Logo on photo | Photo par ArtVision logo |
| 🗂️ ZIP by type | Bulk download folder-structure ke saath |
| ⚡ Quick shot | Bina marking seedha save (fast recce) |

---

*ArtVision — by recce • measurement • dimension*
